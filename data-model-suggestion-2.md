# Data Model Suggestion 2: Event-Sourced / Audit-First

> Project: Video Production & Publishing · Created: 2026-05-20

## Philosophy

This model treats every editing action, publishing event, and collaboration interaction as an immutable event appended to an event store. The current state of any timeline, project, or asset is derived by replaying its event stream. This is the pattern used by collaborative editors (Google Docs via OT, Figma via CRDTs), version control systems (Git), and financial ledgers where a complete, tamper-proof history of changes is a first-class requirement.

For a video production platform, event sourcing provides native undo/redo (replay events up to a point), unlimited version history (any past state can be reconstructed), real-time collaboration (events from multiple users merge into a single stream), and AI-powered analytics on editing patterns (how do editors actually work?). The read side uses materialized views (CQRS) optimized for timeline rendering, asset browsing, and publishing dashboards.

The write path is simple (append an event), but the read path requires materialized projections that must be kept in sync. This trades write simplicity and auditability for read-path complexity.

**Best for:** Teams requiring full audit trails, real-time collaborative editing, unlimited undo/redo, and analytics on editing behavior.

**Trade-offs:**
- PRO: Complete, immutable audit trail of every change ever made
- PRO: Native undo/redo by replaying events to any point in time
- PRO: Real-time collaboration via event streams (compatible with CRDTs)
- PRO: AI analytics on editing patterns (what do editors spend time on?)
- PRO: Temporal queries ("what did the timeline look like last Tuesday?")
- CON: Read-path complexity requires materialized views that must stay in sync
- CON: Event schema evolution requires careful versioning
- CON: Higher storage requirements (every change persisted, not just current state)
- CON: Debugging requires understanding event replay, not just inspecting rows
- CON: Eventual consistency between event store and read models

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO/IEC 14496-12 (ISOBMFF) | Asset metadata captured in `AssetIngested` events |
| RFC 8216 (HLS) / ISO/IEC 23009-1 (DASH) | Streaming protocol choices recorded in `RenditionCreated` events |
| W3C WebVTT | Caption format tracked in `CaptionGenerated` events |
| Schema.org VideoObject | Publishing metadata in `VideoPublished` events maps to VideoObject properties |
| OCSF (Open Cybersecurity Schema Framework) | Event structure influenced by OCSF event categorization patterns |
| tus Protocol | Upload progress tracked via `UploadChunkReceived` events |
| WCAG 2.2 SC 1.2.2 | Caption compliance verified in `CaptionReviewed` events |
| OAuth 2.0 (RFC 6749) | Platform auth events tracked in `PlatformConnected` / `TokenRefreshed` events |

---

## Event Store (Write Side)

```sql
-- The single source of truth: an append-only event log
CREATE TABLE events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,         -- aggregate root ID (project, timeline, asset)
    stream_type     VARCHAR(50) NOT NULL,  -- project, timeline, asset, organization
    event_type      VARCHAR(100) NOT NULL,  -- see event catalog below
    event_version   INTEGER NOT NULL,       -- schema version of this event type
    sequence_num    BIGINT NOT NULL,        -- ordering within the stream
    correlation_id  UUID,                   -- links related events across streams
    causation_id    UUID,                   -- the event that caused this event
    actor_id        UUID NOT NULL,          -- user or system that produced the event
    actor_type      VARCHAR(20) NOT NULL DEFAULT 'user',  -- user, system, ai_agent
    payload         JSONB NOT NULL,         -- event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',  -- { "ip": "...", "user_agent": "...", "session_id": "..." }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(stream_id, sequence_num)
);

-- Primary query patterns
CREATE INDEX idx_events_stream ON events(stream_id, sequence_num);
CREATE INDEX idx_events_type ON events(event_type, created_at);
CREATE INDEX idx_events_correlation ON events(correlation_id);
CREATE INDEX idx_events_created ON events(created_at);
CREATE INDEX idx_events_actor ON events(actor_id, created_at);

-- Partition by month for large-scale deployments
-- CREATE TABLE events_2026_05 PARTITION OF events FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
```

### Event Catalog

```sql
-- Example event types and their payload structures:

-- ============ Organization Events ============
-- OrgCreated:        { "name": "...", "slug": "...", "plan_tier": "pro" }
-- MemberInvited:     { "email": "...", "role": "editor", "invited_by": "uuid" }
-- MemberAccepted:    { "user_id": "uuid" }
-- MemberRemoved:     { "user_id": "uuid", "reason": "..." }
-- PlanChanged:       { "from": "pro", "to": "business" }

-- ============ Asset Events ============
-- AssetIngested:     { "filename": "interview.mp4", "mime_type": "video/mp4", "file_size_bytes": 524288000,
--                      "duration_ms": 3600000, "width": 1920, "height": 1080, "codec": "h264",
--                      "frame_rate": 29.97, "storage_path": "s3://..." }
-- AssetTagged:       { "tags": ["interview", "ceo"], "source": "ai_auto_tag", "confidence": 0.92 }
-- RenditionCreated:  { "rendition_type": "hls", "width": 1280, "height": 720, "codec": "h264",
--                      "bitrate_kbps": 2500, "storage_path": "s3://...", "streaming_protocol": "hls" }
-- AssetDeleted:      { "reason": "user_requested", "soft": true }

-- ============ Upload Events ============
-- UploadInitiated:   { "filename": "raw_footage.mov", "file_size_bytes": 2147483648, "tus_id": "..." }
-- UploadProgress:    { "bytes_uploaded": 536870912 }
-- UploadCompleted:   { "asset_id": "uuid", "checksum_sha256": "..." }
-- UploadFailed:      { "error": "connection_timeout", "bytes_uploaded": 536870912 }

-- ============ Timeline Events ============
-- TimelineCreated:   { "name": "Main Timeline", "frame_rate": 30.0, "width": 1920, "height": 1080 }
-- TrackAdded:        { "track_id": "uuid", "track_type": "video", "track_index": 0, "name": "V1" }
-- TrackRemoved:      { "track_id": "uuid" }
-- TrackReordered:    { "track_id": "uuid", "from_index": 2, "to_index": 0 }
-- TrackMuted:        { "track_id": "uuid", "muted": true }
-- TrackLocked:       { "track_id": "uuid", "locked": true }

-- ============ Clip Events ============
-- ClipAdded:         { "clip_id": "uuid", "track_id": "uuid", "asset_id": "uuid",
--                      "timeline_start_ms": 5000, "timeline_end_ms": 15000,
--                      "source_start_ms": 0, "source_end_ms": 10000 }
-- ClipMoved:         { "clip_id": "uuid", "from_start_ms": 5000, "to_start_ms": 12000 }
-- ClipTrimmed:       { "clip_id": "uuid", "edge": "end", "from_ms": 15000, "to_ms": 12000 }
-- ClipSplit:         { "clip_id": "uuid", "split_at_ms": 8000,
--                      "new_clip_id": "uuid" }
-- ClipDeleted:       { "clip_id": "uuid" }
-- ClipEffectAdded:   { "clip_id": "uuid", "effect_type": "fade_in", "duration_ms": 500,
--                      "parameters": { "curve": "ease_in_out" } }
-- ClipSpeedChanged:  { "clip_id": "uuid", "from_speed": 1.0, "to_speed": 0.5 }
-- TransitionAdded:   { "from_clip_id": "uuid", "to_clip_id": "uuid",
--                      "transition_type": "crossfade", "duration_ms": 500 }

-- ============ Caption Events ============
-- CaptionGenerated:  { "caption_id": "uuid", "language": "en", "format": "webvtt",
--                      "engine": "whisper", "cue_count": 245 }
-- CaptionCueEdited:  { "caption_id": "uuid", "cue_index": 42,
--                      "from_text": "helo world", "to_text": "hello world" }
-- CaptionApproved:   { "caption_id": "uuid", "language": "en" }

-- ============ AI Events ============
-- AIJobQueued:       { "job_id": "uuid", "job_type": "highlight_detection", "parameters": {} }
-- AIJobCompleted:    { "job_id": "uuid", "result": { "highlights": [...] } }
-- AIJobFailed:       { "job_id": "uuid", "error": "model_timeout" }
-- HighlightDetected: { "asset_id": "uuid", "start_ms": 120000, "end_ms": 135000,
--                      "score": 0.87, "label": "Key quote from CEO" }

-- ============ Publishing Events ============
-- PlatformConnected: { "platform": "youtube", "channel_id": "UC...", "display_name": "My Channel" }
-- VideoRendered:     { "rendition_id": "uuid", "aspect_ratio": "9:16", "codec": "h264",
--                      "width": 1080, "height": 1920 }
-- VideoPublished:    { "platform": "youtube", "platform_video_id": "dQw4w9WgXcQ",
--                      "title": "...", "description": "...", "privacy": "public" }
-- VideoUnpublished:  { "platform": "youtube", "platform_video_id": "...", "reason": "..." }
-- AnalyticsFetched:  { "platform_video_id": "...", "views": 15420, "likes": 892 }

-- ============ Collaboration Events ============
-- CommentAdded:      { "comment_id": "uuid", "body": "Great transition here",
--                      "timestamp_ms": 45000, "clip_id": "uuid" }
-- CommentResolved:   { "comment_id": "uuid" }
-- ReviewLinkCreated: { "share_token": "abc123", "expires_at": "2026-06-01T00:00:00Z" }
```

## Read Models (Materialized Views / Projections)

```sql
-- ============================================================
-- These tables are DERIVED from events — never written directly
-- They are rebuilt by replaying event streams
-- ============================================================

CREATE TABLE rm_organizations (
    id              UUID PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL,
    member_count    INTEGER NOT NULL DEFAULT 0,
    storage_used_bytes BIGINT NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE rm_users (
    id              UUID PRIMARY KEY,
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE rm_org_members (
    organization_id UUID NOT NULL REFERENCES rm_organizations(id),
    user_id         UUID NOT NULL REFERENCES rm_users(id),
    role            VARCHAR(50) NOT NULL,
    joined_at       TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (organization_id, user_id)
);

CREATE TABLE rm_projects (
    id              UUID PRIMARY KEY,
    workspace_id    UUID NOT NULL,
    organization_id UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(50) NOT NULL,
    target_platforms TEXT[],
    clip_count      INTEGER NOT NULL DEFAULT 0,
    total_duration_ms BIGINT NOT NULL DEFAULT 0,
    publish_count   INTEGER NOT NULL DEFAULT 0,
    created_by      UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_projects_org ON rm_projects(organization_id);
CREATE INDEX idx_rm_projects_status ON rm_projects(status);

CREATE TABLE rm_assets (
    id              UUID PRIMARY KEY,
    workspace_id    UUID NOT NULL,
    asset_type      VARCHAR(50) NOT NULL,
    filename        VARCHAR(500) NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    duration_ms     BIGINT,
    width           INTEGER,
    height          INTEGER,
    frame_rate      DECIMAL(6,3),
    codec           VARCHAR(50),
    thumbnail_url   TEXT,
    tags            TEXT[],
    rendition_count INTEGER NOT NULL DEFAULT 0,
    is_deleted      BOOLEAN NOT NULL DEFAULT false,
    uploaded_by     UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_assets_workspace ON rm_assets(workspace_id);
CREATE INDEX idx_rm_assets_tags ON rm_assets USING gin(tags);

-- The materialized timeline is the most complex read model.
-- It aggregates all clip/track/transition events into a queryable structure.
CREATE TABLE rm_timelines (
    id              UUID PRIMARY KEY,
    project_id      UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    frame_rate      DECIMAL(6,3) NOT NULL,
    width           INTEGER NOT NULL,
    height          INTEGER NOT NULL,
    duration_ms     BIGINT NOT NULL DEFAULT 0,
    track_count     INTEGER NOT NULL DEFAULT 0,
    clip_count      INTEGER NOT NULL DEFAULT 0,
    last_event_seq  BIGINT NOT NULL DEFAULT 0,  -- for incremental projection
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE rm_tracks (
    id              UUID PRIMARY KEY,
    timeline_id     UUID NOT NULL REFERENCES rm_timelines(id) ON DELETE CASCADE,
    track_type      VARCHAR(20) NOT NULL,
    name            VARCHAR(255),
    track_index     INTEGER NOT NULL,
    is_muted        BOOLEAN NOT NULL DEFAULT false,
    is_locked       BOOLEAN NOT NULL DEFAULT false,
    volume          DECIMAL(4,3) DEFAULT 1.000,
    opacity         DECIMAL(4,3) DEFAULT 1.000
);

CREATE INDEX idx_rm_tracks_timeline ON rm_tracks(timeline_id);

CREATE TABLE rm_clips (
    id              UUID PRIMARY KEY,
    track_id        UUID NOT NULL REFERENCES rm_tracks(id) ON DELETE CASCADE,
    asset_id        UUID,
    clip_type       VARCHAR(50) NOT NULL,
    timeline_start_ms BIGINT NOT NULL,
    timeline_end_ms   BIGINT NOT NULL,
    source_start_ms   BIGINT,
    source_end_ms     BIGINT,
    playback_speed  DECIMAL(5,3) DEFAULT 1.000,
    volume          DECIMAL(4,3) DEFAULT 1.000,
    opacity         DECIMAL(4,3) DEFAULT 1.000,
    effects         JSONB DEFAULT '[]'
);

CREATE INDEX idx_rm_clips_track ON rm_clips(track_id);
CREATE INDEX idx_rm_clips_timeline_pos ON rm_clips(track_id, timeline_start_ms);

CREATE TABLE rm_published_videos (
    id              UUID PRIMARY KEY,
    project_id      UUID NOT NULL,
    platform        VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    platform_video_id VARCHAR(255),
    platform_url    TEXT,
    privacy_status  VARCHAR(50),
    published_at    TIMESTAMPTZ,
    latest_views    BIGINT DEFAULT 0,
    latest_likes    BIGINT DEFAULT 0,
    latest_comments BIGINT DEFAULT 0,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_published_project ON rm_published_videos(project_id);
```

## Snapshot Store (Performance Optimization)

```sql
-- Snapshots avoid replaying full event streams for long-lived aggregates
CREATE TABLE snapshots (
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(50) NOT NULL,
    sequence_num    BIGINT NOT NULL,       -- snapshot taken at this event
    state           JSONB NOT NULL,        -- serialized aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, sequence_num)
);

-- Take snapshots every N events (e.g., every 100 timeline edits)
-- To restore state: load latest snapshot, replay events after snapshot.sequence_num
```

## Event Subscriptions & Projections

```sql
-- Tracks which projections have processed which events
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_sequence   BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Outbox for reliable event publishing to external systems (webhooks, analytics)
CREATE TABLE event_outbox (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id        UUID NOT NULL REFERENCES events(event_id),
    destination     VARCHAR(100) NOT NULL,  -- webhook, analytics, search_index
    status          VARCHAR(50) NOT NULL DEFAULT 'pending',  -- pending, sent, failed
    retry_count     SMALLINT NOT NULL DEFAULT 0,
    last_error      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at    TIMESTAMPTZ
);

CREATE INDEX idx_outbox_status ON event_outbox(status, created_at);
```

## Example Queries

### Reconstruct timeline state at a point in time

```sql
-- "What did the timeline look like last Tuesday at 3pm?"
SELECT event_type, payload, created_at
FROM events
WHERE stream_id = '{{timeline_id}}'
  AND stream_type = 'timeline'
  AND created_at <= '2026-05-13 15:00:00+00'
ORDER BY sequence_num ASC;

-- Application code replays these events to build the timeline state
```

### Undo the last N operations by a user

```sql
-- Find the last 5 events by this user on this timeline
SELECT event_id, event_type, payload
FROM events
WHERE stream_id = '{{timeline_id}}'
  AND actor_id = '{{user_id}}'
ORDER BY sequence_num DESC
LIMIT 5;

-- Application generates compensating events (inverse operations)
-- ClipMoved { from: 12000, to: 5000 } is undone by ClipMoved { from: 5000, to: 12000 }
```

### Editing behavior analytics

```sql
-- How much time do editors spend on each type of operation?
SELECT
    event_type,
    COUNT(*) as operation_count,
    COUNT(DISTINCT actor_id) as unique_editors
FROM events
WHERE stream_type = 'timeline'
  AND created_at >= now() - INTERVAL '30 days'
GROUP BY event_type
ORDER BY operation_count DESC;
```

### Find all changes to a specific clip

```sql
SELECT event_type, payload, actor_id, created_at
FROM events
WHERE stream_id = '{{timeline_id}}'
  AND payload->>'clip_id' = '{{clip_id}}'
ORDER BY sequence_num ASC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store (Write) | 1 | events (append-only, partitionable) |
| Snapshots | 1 | snapshots (performance optimization) |
| Projection Infrastructure | 2 | projection_checkpoints, event_outbox |
| Read Model: Identity | 3 | rm_organizations, rm_users, rm_org_members |
| Read Model: Projects | 1 | rm_projects |
| Read Model: Assets | 1 | rm_assets |
| Read Model: Timeline | 3 | rm_timelines, rm_tracks, rm_clips |
| Read Model: Publishing | 1 | rm_published_videos |
| **Total** | **13** | Plus event catalog (no table, just event types) |

---

## Key Design Decisions

1. **Single `events` table as source of truth** — all state changes across the entire system flow through one append-only table. The `stream_id` + `stream_type` pair groups events by aggregate root (a timeline, a project, an asset). This is simpler than per-aggregate-type event tables and easier to query across streams.

2. **`sequence_num` for ordering within streams** — guarantees deterministic replay order even if multiple events share the same `created_at` timestamp. The `UNIQUE(stream_id, sequence_num)` constraint prevents duplicate events.

3. **`correlation_id` and `causation_id` for event tracing** — when an AI job completion causes highlight markers to be added, the correlation links the entire chain. This enables debugging complex workflows ("why did these highlights appear?").

4. **JSONB `payload` with `event_version`** — event schemas evolve over time. The `event_version` field allows the projection code to handle both old and new event formats during replay. This is the standard event sourcing approach to schema evolution.

5. **Read models prefixed with `rm_`** — clear naming convention distinguishes derived state (expendable, rebuildable) from the event store (sacred, immutable). Any `rm_` table can be dropped and rebuilt by replaying events.

6. **Snapshot store for long-lived timelines** — a timeline with 10,000 editing events would be slow to reconstruct from scratch. Snapshots every 100 events reduce replay time to at most 100 events from the latest snapshot.

7. **Event outbox for reliable external publishing** — when a `VideoPublished` event occurs, the outbox ensures webhooks and analytics pipelines receive it exactly once, even if the external system is temporarily unavailable.

8. **Native undo/redo via compensating events** — rather than mutating state, undo appends an inverse event. This preserves the full history including the undo itself, which is critical for collaborative editing where multiple users may undo concurrently.

9. **Compatible with CRDT-based collaboration** — the event stream can be extended with Yjs or Automerge CRDT operations for real-time collaborative editing. Each user's operations become events in the stream, and CRDTs handle conflict resolution.

10. **Time-travel queries are natural** — reconstructing past state is just "replay events up to timestamp X". No need for temporal tables, slowly-changing dimensions, or bi-temporal columns. The event stream IS the temporal model.
