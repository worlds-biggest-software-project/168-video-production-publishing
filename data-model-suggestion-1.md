# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Video Production & Publishing · Created: 2026-05-20

## Philosophy

This model follows classical normalized relational design principles, with a dedicated table for every distinct concept in the video production and publishing domain. Every relationship is expressed through foreign keys and junction tables, ensuring referential integrity at the database level. This is the approach used by enterprise media asset management systems like Brightcove and Wistia, where data integrity, complex cross-entity queries, and regulatory compliance (GDPR, accessibility) demand strict schema enforcement.

The normalized approach makes the schema self-documenting: any developer can inspect the DDL and understand the domain without reading application code. It supports complex analytical queries across projects, assets, tracks, publishing channels, and user activity without denormalization or materialized views.

**Best for:** Teams prioritizing data integrity, complex reporting, and long-term maintainability over rapid iteration speed.

**Trade-offs:**
- PRO: Full referential integrity enforced at database level
- PRO: Complex cross-entity queries without denormalization
- PRO: Schema is self-documenting and auditable
- PRO: Standard PostgreSQL tooling and migration patterns
- CON: Higher table count increases JOIN complexity for common reads
- CON: Schema changes require migrations for every new field
- CON: Less flexible for jurisdiction-specific or plugin-specific metadata
- CON: Many-to-many junction tables add write overhead

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO/IEC 14496-12 (ISOBMFF) | Container format metadata stored in `asset_renditions` codec and container fields |
| ISO/IEC 23090-3 (AV1) / ISO/IEC 23008-2 (HEVC) | Codec identifiers in `asset_renditions.codec` |
| RFC 8216 (HLS) | Streaming protocol tracked in `asset_renditions.streaming_protocol` |
| ISO/IEC 23009-1 (MPEG-DASH) | Alternative streaming protocol in `asset_renditions.streaming_protocol` |
| W3C WebVTT | Caption format stored in `captions.format` |
| Schema.org VideoObject | Published video metadata maps to `published_videos` fields (name, description, thumbnailUrl, uploadDate, duration) |
| WCAG 2.2 SC 1.2.2 | Caption requirement tracked in `captions` table per asset |
| OAuth 2.0 (RFC 6749) | Platform credentials stored in `publishing_platforms` for social publishing |
| tus Protocol | Upload session tracking in `uploads` table |
| SMPTE MXF/IMF | Interchange format support tracked in `asset_renditions.container_format` |

---

## Core Identity & Multi-Tenancy

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',  -- free, creator, pro, business, enterprise
    storage_limit_gb BIGINT NOT NULL DEFAULT 5,
    storage_used_bytes BIGINT NOT NULL DEFAULT 0,
    brand_kit_json  JSONB,  -- { "primary_color": "#FF0000", "logo_url": "...", "fonts": [...] }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_organizations_slug ON organizations(slug);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    password_hash   TEXT,
    auth_provider   VARCHAR(50),   -- local, google, github
    auth_provider_id VARCHAR(255),
    email_verified  BOOLEAN NOT NULL DEFAULT false,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_users_email ON users(email);

CREATE TABLE organization_members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'editor',  -- owner, admin, editor, reviewer, viewer
    invited_by      UUID REFERENCES users(id),
    invited_at      TIMESTAMPTZ,
    accepted_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, user_id)
);

CREATE INDEX idx_org_members_org ON organization_members(organization_id);
CREATE INDEX idx_org_members_user ON organization_members(user_id);
```

## Workspace & Project Management

```sql
CREATE TABLE workspaces (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_workspaces_org ON workspaces(organization_id);

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspaces(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',  -- draft, in_progress, review, approved, published, archived
    target_platforms TEXT[],  -- {'youtube', 'tiktok', 'instagram_reels', 'linkedin'}
    due_date        DATE,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_projects_workspace ON projects(workspace_id);
CREATE INDEX idx_projects_status ON projects(status);
```

## Media Asset Management

```sql
CREATE TABLE assets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspaces(id) ON DELETE CASCADE,
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    asset_type      VARCHAR(50) NOT NULL,  -- video, audio, image, font, graphic
    filename        VARCHAR(500) NOT NULL,
    original_filename VARCHAR(500) NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    storage_path    TEXT NOT NULL,
    storage_provider VARCHAR(50) NOT NULL DEFAULT 's3',  -- s3, gcs, azure_blob, local
    duration_ms     BIGINT,          -- for video/audio
    width           INTEGER,         -- for video/image
    height          INTEGER,         -- for video/image
    frame_rate      DECIMAL(6,3),    -- for video (e.g., 29.970)
    sample_rate     INTEGER,         -- for audio (e.g., 48000)
    channels        SMALLINT,        -- for audio (e.g., 2 = stereo)
    codec           VARCHAR(50),     -- h264, h265, av1, aac, opus
    container_format VARCHAR(50),    -- mp4, mov, webm, mkv, wav
    color_space     VARCHAR(50),     -- bt709, bt2020, srgb
    bit_depth       SMALLINT,        -- 8, 10, 12
    thumbnail_url   TEXT,
    waveform_data   JSONB,           -- audio waveform for timeline display
    checksum_sha256 VARCHAR(64),
    is_deleted      BOOLEAN NOT NULL DEFAULT false,
    deleted_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assets_workspace ON assets(workspace_id);
CREATE INDEX idx_assets_type ON assets(asset_type);
CREATE INDEX idx_assets_uploaded_by ON assets(uploaded_by);
CREATE INDEX idx_assets_deleted ON assets(is_deleted) WHERE is_deleted = false;

CREATE TABLE asset_tags (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES assets(id) ON DELETE CASCADE,
    tag             VARCHAR(100) NOT NULL,
    source          VARCHAR(50) NOT NULL DEFAULT 'manual',  -- manual, ai_auto_tag, ai_scene_detection
    confidence      DECIMAL(4,3),  -- for AI-generated tags (0.000 - 1.000)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_asset_tags_asset ON asset_tags(asset_id);
CREATE INDEX idx_asset_tags_tag ON asset_tags(tag);

CREATE TABLE asset_renditions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES assets(id) ON DELETE CASCADE,
    rendition_type  VARCHAR(50) NOT NULL,  -- original, proxy, thumbnail, hls, dash, social_preview
    width           INTEGER,
    height          INTEGER,
    bitrate_kbps    INTEGER,
    codec           VARCHAR(50),
    container_format VARCHAR(50),
    streaming_protocol VARCHAR(20),  -- hls, dash
    file_size_bytes BIGINT,
    storage_path    TEXT NOT NULL,
    playback_url    TEXT,
    status          VARCHAR(50) NOT NULL DEFAULT 'pending',  -- pending, processing, ready, failed
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_renditions_asset ON asset_renditions(asset_id);
CREATE INDEX idx_renditions_type ON asset_renditions(rendition_type);
```

## Upload Management

```sql
CREATE TABLE uploads (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspaces(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    asset_id        UUID REFERENCES assets(id),  -- linked after upload completes
    tus_upload_id   VARCHAR(255),  -- tus protocol upload identifier
    filename        VARCHAR(500) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    bytes_uploaded  BIGINT NOT NULL DEFAULT 0,
    mime_type       VARCHAR(100),
    status          VARCHAR(50) NOT NULL DEFAULT 'initiated',  -- initiated, uploading, processing, complete, failed, cancelled
    error_message   TEXT,
    source          VARCHAR(50) NOT NULL DEFAULT 'browser',  -- browser, mobile, api, ingest_url
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_uploads_workspace ON uploads(workspace_id);
CREATE INDEX idx_uploads_status ON uploads(status);
```

## Timeline & Editing

```sql
CREATE TABLE timelines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL DEFAULT 'Main Timeline',
    duration_ms     BIGINT NOT NULL DEFAULT 0,
    frame_rate      DECIMAL(6,3) NOT NULL DEFAULT 30.000,
    width           INTEGER NOT NULL DEFAULT 1920,
    height          INTEGER NOT NULL DEFAULT 1080,
    version         INTEGER NOT NULL DEFAULT 1,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_timelines_project ON timelines(project_id);

CREATE TABLE tracks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    timeline_id     UUID NOT NULL REFERENCES timelines(id) ON DELETE CASCADE,
    track_type      VARCHAR(20) NOT NULL,  -- video, audio, caption, effect
    name            VARCHAR(255),
    track_index     INTEGER NOT NULL,  -- z-order / layer position
    is_muted        BOOLEAN NOT NULL DEFAULT false,
    is_locked       BOOLEAN NOT NULL DEFAULT false,
    is_visible      BOOLEAN NOT NULL DEFAULT true,
    volume          DECIMAL(4,3) DEFAULT 1.000,  -- 0.000 to 2.000 for audio
    opacity         DECIMAL(4,3) DEFAULT 1.000,  -- 0.000 to 1.000 for video
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tracks_timeline ON tracks(timeline_id);

CREATE TABLE clips (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    track_id        UUID NOT NULL REFERENCES tracks(id) ON DELETE CASCADE,
    asset_id        UUID REFERENCES assets(id),  -- null for generated clips (titles, effects)
    clip_type       VARCHAR(50) NOT NULL,  -- media, title, transition, effect, gap
    timeline_start_ms BIGINT NOT NULL,     -- position on timeline
    timeline_end_ms   BIGINT NOT NULL,     -- end position on timeline
    source_start_ms   BIGINT DEFAULT 0,    -- trim start within source asset
    source_end_ms     BIGINT,              -- trim end within source asset
    playback_speed  DECIMAL(5,3) DEFAULT 1.000,
    volume          DECIMAL(4,3) DEFAULT 1.000,
    opacity         DECIMAL(4,3) DEFAULT 1.000,
    position_x      INTEGER DEFAULT 0,     -- for picture-in-picture
    position_y      INTEGER DEFAULT 0,
    scale_x         DECIMAL(5,3) DEFAULT 1.000,
    scale_y         DECIMAL(5,3) DEFAULT 1.000,
    rotation_deg    DECIMAL(6,2) DEFAULT 0.00,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_clips_track ON clips(track_id);
CREATE INDEX idx_clips_asset ON clips(asset_id);
CREATE INDEX idx_clips_timeline_pos ON clips(track_id, timeline_start_ms);

CREATE TABLE clip_effects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    clip_id         UUID NOT NULL REFERENCES clips(id) ON DELETE CASCADE,
    effect_type     VARCHAR(100) NOT NULL,  -- fade_in, fade_out, blur, color_correct, chroma_key, crop
    effect_order    INTEGER NOT NULL DEFAULT 0,
    start_ms        BIGINT,  -- relative to clip start; null = whole clip
    end_ms          BIGINT,
    parameters      JSONB NOT NULL DEFAULT '{}',
    -- parameters example: { "brightness": 0.1, "contrast": 1.2, "saturation": 0.9 }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_clip_effects_clip ON clip_effects(clip_id);

CREATE TABLE transitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    track_id        UUID NOT NULL REFERENCES tracks(id) ON DELETE CASCADE,
    from_clip_id    UUID NOT NULL REFERENCES clips(id) ON DELETE CASCADE,
    to_clip_id      UUID NOT NULL REFERENCES clips(id) ON DELETE CASCADE,
    transition_type VARCHAR(100) NOT NULL,  -- crossfade, dissolve, wipe_left, slide_up
    duration_ms     INTEGER NOT NULL DEFAULT 500,
    parameters      JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_transitions_track ON transitions(track_id);
```

## Captions & Transcription

```sql
CREATE TABLE captions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID REFERENCES assets(id) ON DELETE CASCADE,
    timeline_id     UUID REFERENCES timelines(id) ON DELETE CASCADE,
    language        VARCHAR(10) NOT NULL,  -- BCP 47 language tag (en, es, fr, zh-Hans)
    format          VARCHAR(20) NOT NULL DEFAULT 'webvtt',  -- webvtt, srt, ebu_tt
    source          VARCHAR(50) NOT NULL DEFAULT 'ai_generated',  -- ai_generated, manual, imported
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',  -- draft, reviewed, approved
    storage_path    TEXT,
    is_default      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_captions_asset ON captions(asset_id);
CREATE INDEX idx_captions_timeline ON captions(timeline_id);

CREATE TABLE caption_cues (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    caption_id      UUID NOT NULL REFERENCES captions(id) ON DELETE CASCADE,
    cue_index       INTEGER NOT NULL,
    start_ms        BIGINT NOT NULL,
    end_ms          BIGINT NOT NULL,
    text            TEXT NOT NULL,
    speaker         VARCHAR(255),  -- speaker diarisation label
    style           JSONB,  -- { "align": "center", "position": "bottom", "fontSize": "24px" }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_caption_cues_caption ON caption_cues(caption_id);
CREATE INDEX idx_caption_cues_time ON caption_cues(caption_id, start_ms);

CREATE TABLE transcriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES assets(id) ON DELETE CASCADE,
    language        VARCHAR(10) NOT NULL,
    engine          VARCHAR(50) NOT NULL DEFAULT 'whisper',  -- whisper, deepgram, google, manual
    confidence      DECIMAL(4,3),
    full_text       TEXT,
    word_timestamps JSONB,  -- [{ "word": "hello", "start_ms": 1000, "end_ms": 1200, "confidence": 0.98 }]
    status          VARCHAR(50) NOT NULL DEFAULT 'processing',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_transcriptions_asset ON transcriptions(asset_id);
```

## AI Processing

```sql
CREATE TABLE ai_jobs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspaces(id) ON DELETE CASCADE,
    asset_id        UUID REFERENCES assets(id),
    timeline_id     UUID REFERENCES timelines(id),
    job_type        VARCHAR(100) NOT NULL,
    -- job types: transcription, caption_generation, highlight_detection, vertical_reframe,
    --            scene_detection, filler_removal, background_removal, broll_suggestion,
    --            auto_color_grade, voice_clone, engagement_prediction
    status          VARCHAR(50) NOT NULL DEFAULT 'queued',  -- queued, processing, completed, failed
    priority        SMALLINT NOT NULL DEFAULT 5,
    parameters      JSONB NOT NULL DEFAULT '{}',
    result          JSONB,
    error_message   TEXT,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_jobs_workspace ON ai_jobs(workspace_id);
CREATE INDEX idx_ai_jobs_status ON ai_jobs(status);
CREATE INDEX idx_ai_jobs_type ON ai_jobs(job_type);

CREATE TABLE ai_highlights (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES assets(id) ON DELETE CASCADE,
    ai_job_id       UUID NOT NULL REFERENCES ai_jobs(id) ON DELETE CASCADE,
    start_ms        BIGINT NOT NULL,
    end_ms          BIGINT NOT NULL,
    score           DECIMAL(4,3) NOT NULL,  -- 0.000 to 1.000 relevance/impact score
    label           VARCHAR(255),
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_highlights_asset ON ai_highlights(asset_id);
CREATE INDEX idx_highlights_score ON ai_highlights(score DESC);

CREATE TABLE ai_scenes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES assets(id) ON DELETE CASCADE,
    ai_job_id       UUID NOT NULL REFERENCES ai_jobs(id) ON DELETE CASCADE,
    scene_index     INTEGER NOT NULL,
    start_ms        BIGINT NOT NULL,
    end_ms          BIGINT NOT NULL,
    thumbnail_url   TEXT,
    description     TEXT,
    tags            TEXT[],
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_scenes_asset ON ai_scenes(asset_id);
```

## Publishing & Distribution

```sql
CREATE TABLE publishing_platforms (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    platform        VARCHAR(50) NOT NULL,  -- youtube, tiktok, instagram, linkedin, facebook, vimeo, custom
    display_name    VARCHAR(255) NOT NULL,
    auth_type       VARCHAR(50) NOT NULL DEFAULT 'oauth2',
    access_token    TEXT,  -- encrypted at rest
    refresh_token   TEXT,  -- encrypted at rest
    token_expires_at TIMESTAMPTZ,
    platform_user_id VARCHAR(255),
    platform_channel_id VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_pub_platforms_org ON publishing_platforms(organization_id);

CREATE TABLE published_videos (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    timeline_id     UUID NOT NULL REFERENCES timelines(id),
    platform_id     UUID NOT NULL REFERENCES publishing_platforms(id),
    -- Schema.org VideoObject aligned fields
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    thumbnail_url   TEXT,
    duration_ms     BIGINT,
    -- Publishing metadata
    platform_video_id VARCHAR(255),  -- YouTube video ID, TikTok post ID, etc.
    platform_url    TEXT,            -- public URL on the platform
    privacy_status  VARCHAR(50) NOT NULL DEFAULT 'private',  -- public, unlisted, private
    publish_status  VARCHAR(50) NOT NULL DEFAULT 'draft',    -- draft, scheduled, publishing, published, failed
    scheduled_at    TIMESTAMPTZ,
    published_at    TIMESTAMPTZ,
    aspect_ratio    VARCHAR(20),     -- 16:9, 9:16, 1:1, 4:5
    rendition_id    UUID REFERENCES asset_renditions(id),
    caption_ids     UUID[],
    tags            TEXT[],
    category        VARCHAR(100),
    error_message   TEXT,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_published_project ON published_videos(project_id);
CREATE INDEX idx_published_platform ON published_videos(platform_id);
CREATE INDEX idx_published_status ON published_videos(publish_status);
CREATE INDEX idx_published_scheduled ON published_videos(scheduled_at) WHERE scheduled_at IS NOT NULL;

CREATE TABLE publish_analytics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    published_video_id UUID NOT NULL REFERENCES published_videos(id) ON DELETE CASCADE,
    fetched_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    views           BIGINT DEFAULT 0,
    likes           BIGINT DEFAULT 0,
    comments        BIGINT DEFAULT 0,
    shares          BIGINT DEFAULT 0,
    watch_time_seconds BIGINT DEFAULT 0,
    avg_view_duration_seconds DECIMAL(10,2),
    click_through_rate DECIMAL(5,4),
    raw_data        JSONB  -- platform-specific analytics payload
);

CREATE INDEX idx_analytics_video ON publish_analytics(published_video_id);
CREATE INDEX idx_analytics_fetched ON publish_analytics(fetched_at);
```

## Collaboration

```sql
CREATE TABLE comments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    timeline_id     UUID REFERENCES timelines(id),
    clip_id         UUID REFERENCES clips(id) ON DELETE SET NULL,
    user_id         UUID NOT NULL REFERENCES users(id),
    parent_id       UUID REFERENCES comments(id) ON DELETE CASCADE,  -- threaded replies
    body            TEXT NOT NULL,
    timestamp_ms    BIGINT,  -- timeline position the comment refers to
    is_resolved     BOOLEAN NOT NULL DEFAULT false,
    resolved_by     UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comments_project ON comments(project_id);
CREATE INDEX idx_comments_timeline ON comments(timeline_id);
CREATE INDEX idx_comments_parent ON comments(parent_id);

CREATE TABLE review_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    timeline_id     UUID NOT NULL REFERENCES timelines(id),
    created_by      UUID NOT NULL REFERENCES users(id),
    share_token     VARCHAR(64) NOT NULL UNIQUE,  -- for external reviewer access
    expires_at      TIMESTAMPTZ,
    password_hash   TEXT,
    allow_download  BOOLEAN NOT NULL DEFAULT false,
    status          VARCHAR(50) NOT NULL DEFAULT 'active',  -- active, expired, revoked
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_reviews_project ON review_sessions(project_id);
CREATE INDEX idx_reviews_token ON review_sessions(share_token);
```

## Templates & Brand Kit

```sql
CREATE TABLE templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    category        VARCHAR(100),  -- intro, outro, lower_third, full_video, social_post
    timeline_data   JSONB NOT NULL,  -- serialized timeline structure
    thumbnail_url   TEXT,
    is_public       BOOLEAN NOT NULL DEFAULT false,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_templates_org ON templates(organization_id);
CREATE INDEX idx_templates_category ON templates(category);
```

## Audit Log

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    user_id         UUID REFERENCES users(id),
    action          VARCHAR(100) NOT NULL,
    -- actions: asset.upload, asset.delete, project.create, timeline.edit,
    --          video.publish, video.unpublish, member.invite, member.remove
    resource_type   VARCHAR(50) NOT NULL,
    resource_id     UUID NOT NULL,
    details         JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organization_id);
CREATE INDEX idx_audit_user ON audit_log(user_id);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_created ON audit_log(created_at);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 3 | organizations, users, organization_members |
| Workspace & Projects | 2 | workspaces, projects |
| Media Assets | 3 | assets, asset_tags, asset_renditions |
| Uploads | 1 | uploads (tus protocol tracking) |
| Timeline & Editing | 5 | timelines, tracks, clips, clip_effects, transitions |
| Captions & Transcription | 3 | captions, caption_cues, transcriptions |
| AI Processing | 3 | ai_jobs, ai_highlights, ai_scenes |
| Publishing & Distribution | 3 | publishing_platforms, published_videos, publish_analytics |
| Collaboration | 2 | comments, review_sessions |
| Templates | 1 | templates |
| Audit | 1 | audit_log |
| **Total** | **27** | |

---

## Key Design Decisions

1. **UUID primary keys everywhere** — enables distributed ID generation, safe for multi-region deployment, and avoids sequential ID enumeration attacks.

2. **Separate `assets` and `asset_renditions`** — one source asset can have many renditions (proxy, HLS, DASH, thumbnails), matching how Mux, Cloudinary, and Brightcove model their asset pipelines.

3. **Timeline > Track > Clip hierarchy** — mirrors the VideoDB 4-layer architecture (Asset > Clip > Track > Timeline) and maps directly to how professional NLEs (DaVinci Resolve, Premiere Pro) structure their project files.

4. **`caption_cues` as separate rows** — each subtitle cue is a row rather than a JSONB blob, enabling SQL-based search across all captions (e.g., find all videos where a specific phrase is spoken), time-range queries, and bulk updates.

5. **`ai_jobs` as a generic job queue** — all AI operations (transcription, highlight detection, reframing, etc.) share one table with `job_type` discrimination, simplifying job scheduling and status monitoring.

6. **`publishing_platforms` with encrypted tokens** — OAuth tokens for YouTube, TikTok, etc. are stored per-organization with token rotation support, following RFC 6749 patterns.

7. **Schema.org alignment in `published_videos`** — fields like `title`, `description`, `thumbnail_url`, `duration_ms` map directly to Schema.org VideoObject properties for SEO structured data generation.

8. **Soft delete on assets** — `is_deleted` flag with `deleted_at` timestamp allows recovery and compliance with data retention policies before permanent deletion.

9. **Audit log with JSONB details** — captures structured change details without requiring schema changes for every new audit event type.

10. **`track_index` for z-ordering** — integer ordering on tracks determines render layering, matching how all timeline-based editors handle video compositing.
