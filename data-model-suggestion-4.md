# Data Model Suggestion 4: Document-Oriented with Relational Anchors

> Project: Video Production & Publishing · Created: 2026-05-20

## Philosophy

This model stores each timeline as a single rich JSON document, treating the editing state as a document rather than a set of normalized rows. Relational tables are retained only for entities that need cross-project querying (organizations, users, assets, publications) while the editing-specific data (tracks, clips, effects, transitions, captions) lives inside nested JSON documents.

This approach mirrors how video editing applications actually work: they load an entire project file into memory, manipulate it as a document, and save it back. Desktop NLEs like DaVinci Resolve, Premiere Pro, and Final Cut Pro use XML/JSON project files (FCPXML, Premiere Pro XML, DaVinci Resolve project format). The VideoDB API similarly treats timelines as composable document structures. By storing timelines as documents, the data model aligns with how editors think about projects: as self-contained, portable units of work.

The relational anchors provide organization-level queries (list all assets, search published videos, manage users), while the document layer provides fast, single-read access to everything needed to render a timeline editor.

**Best for:** Teams building a browser-based editor where loading the full timeline state in one read is critical for performance, and where timeline portability (export/import project files) is a priority.

**Trade-offs:**
- PRO: Single read loads the entire editing state (no JOINs for timeline rendering)
- PRO: Natural fit for timeline portability (import/export as JSON documents)
- PRO: Schema evolution within documents is additive (new fields, no migrations)
- PRO: Aligns with how NLEs store project data (FCPXML, Resolve project files)
- PRO: Simpler application code for timeline CRUD (read doc, modify, write doc)
- CON: Cross-timeline queries are expensive (e.g., "find all clips using this asset")
- CON: Concurrent editing requires document-level locking or CRDT merging
- CON: Large timelines (1000+ clips) create large JSON documents
- CON: No database-level referential integrity within the document
- CON: Partial updates require read-modify-write cycles

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FCPXML (Final Cut Pro XML) | Timeline document structure influenced by FCPXML's nested asset/clip/sequence model |
| ISO/IEC 14496-12 (ISOBMFF) | Asset technical specs in `assets.technical_metadata` |
| RFC 8216 (HLS) / ISO/IEC 23009-1 (DASH) | Rendition configs within `assets` |
| W3C WebVTT | Caption cues embedded within timeline documents |
| Schema.org VideoObject | Publishing metadata in `publications.platform_metadata` |
| SMPTE Timecode | Timecodes in timeline documents for broadcast interop |
| tus Protocol | Upload tracking in `assets.upload_state` |
| OAuth 2.0 (RFC 6749) | Platform auth in `platform_connections.credentials` |

---

## Relational Anchors (Queryable Entities)

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    auth            JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE memberships (
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'editor',
    permissions     JSONB NOT NULL DEFAULT '[]',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (organization_id, user_id)
);

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',
    config          JSONB NOT NULL DEFAULT '{}',
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_projects_org ON projects(organization_id);
CREATE INDEX idx_projects_status ON projects(status);

CREATE TABLE assets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    asset_type      VARCHAR(50) NOT NULL,
    filename        VARCHAR(500) NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    storage_path    TEXT NOT NULL,
    thumbnail_url   TEXT,
    duration_ms     BIGINT,
    width           INTEGER,
    height          INTEGER,
    technical_metadata JSONB NOT NULL DEFAULT '{}',
    ai_metadata     JSONB NOT NULL DEFAULT '{}',
    renditions      JSONB NOT NULL DEFAULT '[]',
    -- renditions example:
    -- [
    --   { "id": "uuid", "type": "proxy", "width": 640, "height": 360,
    --     "codec": "h264", "bitrate_kbps": 800, "storage_path": "s3://...",
    --     "playback_url": "https://...", "status": "ready" },
    --   { "id": "uuid", "type": "hls", "width": 1920, "height": 1080,
    --     "codec": "h264", "streaming_protocol": "hls",
    --     "storage_path": "s3://...", "playback_url": "https://...", "status": "ready" }
    -- ]
    upload_state    JSONB,
    is_deleted      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assets_org ON assets(organization_id);
CREATE INDEX idx_assets_type ON assets(asset_type);
CREATE INDEX idx_assets_not_deleted ON assets(organization_id) WHERE is_deleted = false;
CREATE INDEX idx_assets_ai_tags ON assets USING gin((ai_metadata->'tags'));
```

## Timeline Documents

```sql
CREATE TABLE timelines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL DEFAULT 'Main Timeline',
    version         INTEGER NOT NULL DEFAULT 1,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID NOT NULL REFERENCES users(id),
    -- The entire timeline editing state as a single document
    document        JSONB NOT NULL DEFAULT '{}',
    -- Denormalized summary fields for listing/searching without parsing document
    summary         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_timelines_project ON timelines(project_id);
```

### Timeline Document Schema

The `document` column contains the full editing state:

```jsonc
{
  "settings": {
    "frame_rate": 30.0,
    "width": 1920,
    "height": 1080,
    "background_color": "#000000",
    "audio_sample_rate": 48000
  },
  "duration_ms": 185000,
  "tracks": [
    {
      "id": "track-uuid-1",
      "type": "video",
      "name": "V1",
      "index": 0,
      "muted": false,
      "locked": false,
      "visible": true,
      "opacity": 1.0,
      "clips": [
        {
          "id": "clip-uuid-1",
          "asset_id": "asset-uuid-1",
          "type": "media",
          "timeline_start_ms": 0,
          "timeline_end_ms": 30000,
          "source_start_ms": 5000,
          "source_end_ms": 35000,
          "properties": {
            "speed": 1.0,
            "volume": 1.0,
            "opacity": 1.0,
            "position": { "x": 0, "y": 0 },
            "scale": { "x": 1.0, "y": 1.0 },
            "rotation": 0
          },
          "effects": [
            {
              "type": "color_correct",
              "order": 0,
              "params": { "brightness": 0.05, "contrast": 1.1, "saturation": 1.0 }
            }
          ],
          "transition_in": null,
          "transition_out": {
            "type": "crossfade",
            "duration_ms": 500
          }
        },
        {
          "id": "clip-uuid-2",
          "asset_id": "asset-uuid-2",
          "type": "media",
          "timeline_start_ms": 29500,
          "timeline_end_ms": 65000,
          "source_start_ms": 0,
          "source_end_ms": 35500,
          "properties": { "speed": 1.0, "volume": 1.0, "opacity": 1.0 },
          "effects": [],
          "transition_in": { "type": "crossfade", "duration_ms": 500 },
          "transition_out": null
        }
      ]
    },
    {
      "id": "track-uuid-2",
      "type": "audio",
      "name": "A1",
      "index": 1,
      "muted": false,
      "locked": false,
      "volume": 0.8,
      "clips": [
        {
          "id": "clip-uuid-3",
          "asset_id": "asset-uuid-3",
          "type": "media",
          "timeline_start_ms": 0,
          "timeline_end_ms": 185000,
          "source_start_ms": 0,
          "source_end_ms": 185000,
          "properties": { "volume": 0.3, "fade_in_ms": 2000, "fade_out_ms": 3000 },
          "effects": []
        }
      ]
    },
    {
      "id": "track-uuid-3",
      "type": "caption",
      "name": "Captions",
      "index": 2,
      "clips": []
    }
  ],
  "captions": [
    {
      "id": "caption-uuid-1",
      "language": "en",
      "format": "webvtt",
      "source": "ai_generated",
      "status": "reviewed",
      "cues": [
        { "index": 0, "start_ms": 1000, "end_ms": 3500,
          "text": "Welcome to today's episode", "speaker": "Host" },
        { "index": 1, "start_ms": 3600, "end_ms": 6200,
          "text": "We have a great show for you", "speaker": "Host" }
      ]
    },
    {
      "id": "caption-uuid-2",
      "language": "es",
      "format": "webvtt",
      "source": "ai_translated",
      "status": "draft",
      "cues": [
        { "index": 0, "start_ms": 1000, "end_ms": 3500,
          "text": "Bienvenidos al episodio de hoy", "speaker": "Host" }
      ]
    }
  ],
  "markers": [
    { "id": "marker-1", "timestamp_ms": 45000, "label": "Key quote", "color": "#FF0000" },
    { "id": "marker-2", "timestamp_ms": 120000, "label": "Section break", "color": "#00FF00" }
  ],
  "ai_results": {
    "highlights": [
      { "start_ms": 42000, "end_ms": 58000, "score": 0.92, "label": "Viral moment" },
      { "start_ms": 118000, "end_ms": 132000, "score": 0.85, "label": "Key insight" }
    ],
    "scenes": [
      { "index": 0, "start_ms": 0, "end_ms": 30000, "tags": ["intro", "talking_head"] },
      { "index": 1, "start_ms": 30000, "end_ms": 90000, "tags": ["interview", "two_shot"] }
    ],
    "filler_words": [
      { "start_ms": 15200, "end_ms": 15600, "word": "um" },
      { "start_ms": 42100, "end_ms": 42400, "word": "uh" }
    ]
  }
}
```

### Summary fields for listing

The `summary` column is updated whenever the document changes, providing queryable metadata without parsing the full document:

```jsonc
{
  "duration_ms": 185000,
  "track_count": 3,
  "clip_count": 3,
  "video_track_count": 1,
  "audio_track_count": 1,
  "caption_languages": ["en", "es"],
  "asset_ids": ["asset-uuid-1", "asset-uuid-2", "asset-uuid-3"],
  "highlight_count": 2,
  "scene_count": 2,
  "last_edited_by": "user-uuid",
  "last_edited_at": "2026-05-20T10:30:00Z"
}
```

## Timeline Version History

```sql
CREATE TABLE timeline_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    timeline_id     UUID NOT NULL REFERENCES timelines(id) ON DELETE CASCADE,
    version         INTEGER NOT NULL,
    document        JSONB NOT NULL,  -- full snapshot of timeline document at this version
    summary         JSONB NOT NULL DEFAULT '{}',
    change_description VARCHAR(500),  -- "Added B-roll to intro section"
    saved_by        UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(timeline_id, version)
);

CREATE INDEX idx_tl_versions_timeline ON timeline_versions(timeline_id);
```

## Publishing, AI Jobs, and Collaboration

```sql
CREATE TABLE platform_connections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    platform        VARCHAR(50) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    credentials     JSONB NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_platform_conn_org ON platform_connections(organization_id);

CREATE TABLE publications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    timeline_id     UUID NOT NULL REFERENCES timelines(id),
    timeline_version INTEGER NOT NULL,  -- which version of the timeline was published
    connection_id   UUID NOT NULL REFERENCES platform_connections(id),
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',
    scheduled_at    TIMESTAMPTZ,
    published_at    TIMESTAMPTZ,
    platform_metadata JSONB NOT NULL DEFAULT '{}',  -- platform-specific fields
    render_config   JSONB NOT NULL DEFAULT '{}',
    platform_response JSONB,
    analytics       JSONB NOT NULL DEFAULT '{}',
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_publications_project ON publications(project_id);
CREATE INDEX idx_publications_status ON publications(status);

CREATE TABLE ai_jobs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    target_type     VARCHAR(50) NOT NULL,  -- asset, timeline
    target_id       UUID NOT NULL,
    job_type        VARCHAR(100) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'queued',
    input           JSONB NOT NULL DEFAULT '{}',
    output          JSONB,
    created_by      UUID NOT NULL REFERENCES users(id),
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_jobs_org ON ai_jobs(organization_id);
CREATE INDEX idx_ai_jobs_status ON ai_jobs(status);
CREATE INDEX idx_ai_jobs_target ON ai_jobs(target_type, target_id);

CREATE TABLE comments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    timeline_id     UUID REFERENCES timelines(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    parent_id       UUID REFERENCES comments(id) ON DELETE CASCADE,
    body            TEXT NOT NULL,
    context         JSONB NOT NULL DEFAULT '{}',
    -- context example:
    -- { "timeline_version": 12, "timestamp_ms": 45000,
    --   "clip_id": "clip-uuid-1", "annotation": { "type": "arrow", "x": 500, "y": 300 } }
    is_resolved     BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comments_project ON comments(project_id);

CREATE TABLE activity_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    user_id         UUID REFERENCES users(id),
    action          VARCHAR(100) NOT NULL,
    resource_type   VARCHAR(50) NOT NULL,
    resource_id     UUID,
    details         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_activity_org ON activity_log(organization_id, created_at);
```

## Example Queries

### Load full timeline for editor (single read)

```sql
-- One query loads everything the editor needs
SELECT
    t.id,
    t.name,
    t.version,
    t.document,
    t.summary
FROM timelines t
WHERE t.id = '{{timeline_id}}'
  AND t.is_active = true;

-- Application code deserializes document into the editor's internal data model
-- No JOINs needed — tracks, clips, effects, captions are all in the document
```

### Save timeline (single write)

```sql
-- Application modifies the document in memory, writes it back
BEGIN;
  -- Save current version to history
  INSERT INTO timeline_versions (timeline_id, version, document, summary, saved_by)
  SELECT id, version, document, summary, '{{user_id}}'
  FROM timelines WHERE id = '{{timeline_id}}';

  -- Update the timeline with new document
  UPDATE timelines
  SET document = '{{new_document_json}}'::jsonb,
      summary = '{{new_summary_json}}'::jsonb,
      version = version + 1,
      updated_at = now()
  WHERE id = '{{timeline_id}}';
COMMIT;
```

### Find all timelines using a specific asset

```sql
-- Uses the denormalized summary.asset_ids array
SELECT t.id, t.name, p.name as project_name
FROM timelines t
JOIN projects p ON t.project_id = p.id
WHERE t.summary->'asset_ids' ? '{{asset_id}}'
  AND t.is_active = true;
```

### Compare two timeline versions

```sql
-- Application code diffs the two JSON documents
SELECT v1.document as before, v2.document as after
FROM timeline_versions v1, timeline_versions v2
WHERE v1.timeline_id = '{{timeline_id}}'
  AND v2.timeline_id = '{{timeline_id}}'
  AND v1.version = 5
  AND v2.version = 6;
```

### Export timeline as portable project file

```sql
-- The document IS the project file — export is nearly free
SELECT
    jsonb_build_object(
        'format', 'video-prod-project',
        'version', '1.0',
        'project', jsonb_build_object('name', p.name, 'description', p.description),
        'timeline', t.document,
        'assets', (
            SELECT jsonb_agg(jsonb_build_object(
                'id', a.id, 'filename', a.filename, 'mime_type', a.mime_type,
                'duration_ms', a.duration_ms, 'width', a.width, 'height', a.height,
                'technical_metadata', a.technical_metadata
            ))
            FROM assets a
            WHERE a.id = ANY(
                SELECT jsonb_array_elements_text(t.summary->'asset_ids')::uuid
            )
        )
    ) as project_file
FROM timelines t
JOIN projects p ON t.project_id = p.id
WHERE t.id = '{{timeline_id}}';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 3 | organizations, users, memberships |
| Projects & Assets | 2 | projects, assets (renditions embedded as JSONB) |
| Timeline (Document) | 2 | timelines, timeline_versions |
| Publishing | 2 | platform_connections, publications |
| AI & Collaboration | 3 | ai_jobs, comments, activity_log |
| **Total** | **12** | Lowest table count; timeline complexity is in the document |

---

## Key Design Decisions

1. **Timeline as a single JSON document** — the editing state (tracks, clips, effects, transitions, captions, markers, AI results) is stored as one JSONB column. This eliminates the 5-table JOIN required in the normalized model to load a timeline and matches how NLE project files work.

2. **Explicit version history table** — every save creates a snapshot in `timeline_versions`. This provides undo/redo at the version level (not individual operations), version comparison, and the ability to restore any past state. This is simpler than event sourcing but coarser-grained.

3. **`summary` column for queries without document parsing** — denormalized fields (duration, track count, clip count, asset IDs, last editor) enable listing and searching timelines without deserializing the full document.

4. **Renditions embedded in assets** — since renditions are tightly bound to their parent asset and always loaded together, they are stored as a JSONB array within the asset row rather than a separate table.

5. **`timeline_version` on publications** — each publication records which version of the timeline it was rendered from, enabling "what exactly was published?" queries without relying on timestamps.

6. **AI results embedded in timeline document** — highlights, scene boundaries, and filler word detections are stored within the timeline document under `ai_results`. This means the editor can display AI overlays without additional queries.

7. **Comments reference timeline version** — the `context` JSONB on comments includes `timeline_version`, so reviewers' comments remain meaningful even after the timeline has been edited further.

8. **Read performance is excellent** — loading a timeline for editing is one `SELECT` returning one row. No JOINs, no N+1 queries, no aggregation. This is the fastest possible read path for the editor.

9. **Write performance trade-off** — every edit requires writing the full document back. For a timeline with 500 clips, this might be 100-500 KB of JSONB. PostgreSQL TOAST compression helps, but it is inherently more expensive than updating a single clip row.

10. **Portable project format** — the document structure can be directly exported as a project file and imported into another instance. This supports the self-hosted deployment target identified in the project README without requiring a complex export/import pipeline.
