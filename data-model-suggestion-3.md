# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Video Production & Publishing · Created: 2026-05-20

## Philosophy

This model uses a reduced set of relational tables for core entities and relationships, while pushing variable, platform-specific, and AI-generated metadata into JSONB columns. The relational skeleton provides referential integrity and indexable foreign keys for the essential domain model (organizations, projects, assets, timelines), while JSONB columns absorb the enormous variability in video metadata, platform-specific publishing fields, AI processing results, and per-codec technical details.

This is the approach used by modern API-first platforms like Mux, where the core resource model (Assets, Playback IDs, Tracks) is relational but per-asset metadata, encoding parameters, and integration-specific fields live in flexible JSON. It is well-suited for a video platform where YouTube, TikTok, Instagram, and LinkedIn each require different metadata schemas for publishing, every codec has different technical properties, and AI features produce varied output structures.

The key insight is that a video production platform has a stable core domain (projects contain timelines, timelines contain tracks, tracks contain clips, clips reference assets) but enormous variability at the edges (publishing metadata, effect parameters, AI results, codec details). JSONB absorbs the variability without requiring migrations.

**Best for:** Teams wanting rapid iteration, multi-platform publishing flexibility, and MVP speed without sacrificing relational integrity for core entities.

**Trade-offs:**
- PRO: Fewer tables and migrations than fully normalized model
- PRO: New platform integrations require zero schema changes
- PRO: AI feature outputs stored without schema coupling
- PRO: Fast to iterate on during MVP development
- PRO: JSONB columns are indexable with GIN indexes in PostgreSQL
- CON: JSONB fields lack database-level constraints (validation shifts to application)
- CON: Complex JSONB queries can be slower than indexed relational columns
- CON: Schema documentation must be maintained separately from DDL
- CON: JSONB bloat can increase row sizes and reduce cache efficiency

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO/IEC 14496-12 (ISOBMFF) | Container format details in `assets.technical_metadata` JSONB |
| ISO/IEC 23090-3 (AV1) / ISO/IEC 23008-2 (HEVC) | Codec details captured in `assets.technical_metadata` |
| RFC 8216 (HLS) / ISO/IEC 23009-1 (DASH) | Streaming config in `renditions.config` JSONB |
| W3C WebVTT / SRT / EBU-TT | Caption format in `captions.format`, cues in `captions.cues` JSONB array |
| Schema.org VideoObject | Mapped to `publications.metadata` JSONB for SEO generation |
| SMPTE MXF/IMF | Broadcast interchange details in `renditions.config` JSONB |
| VMAF | Quality scores stored in `renditions.quality_metrics` JSONB |
| OAuth 2.0 (RFC 6749) | Platform auth in `platform_connections.credentials` JSONB |
| tus Protocol | Upload state in `assets.upload_state` JSONB |

---

## Core Tables

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "storage_limit_gb": 50,
    --   "brand_kit": { "primary_color": "#FF0000", "logo_url": "...", "fonts": ["Inter", "Roboto"] },
    --   "default_export_format": "mp4",
    --   "default_frame_rate": 30,
    --   "watermark_url": "...",
    --   "allowed_publish_platforms": ["youtube", "tiktok", "instagram"]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    auth            JSONB NOT NULL DEFAULT '{}',
    -- auth example:
    -- {
    --   "provider": "google",
    --   "provider_id": "1234567890",
    --   "password_hash": null,
    --   "email_verified": true,
    --   "mfa_enabled": false
    -- }
    preferences     JSONB NOT NULL DEFAULT '{}',
    -- preferences example:
    -- { "theme": "dark", "default_track_height": 80, "keyboard_shortcuts": {...} }
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'editor',
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- permissions example:
    -- ["publish", "invite_members", "manage_brand_kit", "delete_assets"]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organization_id, user_id)
);

CREATE INDEX idx_memberships_org ON memberships(organization_id);
CREATE INDEX idx_memberships_user ON memberships(user_id);
```

## Projects & Assets

```sql
CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "target_platforms": ["youtube", "tiktok", "instagram_reels"],
    --   "due_date": "2026-06-15",
    --   "default_aspect_ratio": "16:9",
    --   "brand_template_id": "uuid",
    --   "labels": ["campaign-q2", "product-launch"]
    -- }
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_projects_org ON projects(organization_id);
CREATE INDEX idx_projects_status ON projects(status);
CREATE INDEX idx_projects_labels ON projects USING gin((config->'labels'));

CREATE TABLE assets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    project_id      UUID REFERENCES projects(id) ON DELETE SET NULL,  -- null = org-level library asset
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    asset_type      VARCHAR(50) NOT NULL,  -- video, audio, image, font, graphic
    filename        VARCHAR(500) NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    storage_path    TEXT NOT NULL,
    thumbnail_url   TEXT,
    -- Core media properties (relational for fast filtering)
    duration_ms     BIGINT,
    width           INTEGER,
    height          INTEGER,
    -- Variable technical metadata (JSONB for codec/format flexibility)
    technical_metadata JSONB NOT NULL DEFAULT '{}',
    -- technical_metadata example for video:
    -- {
    --   "codec": "h264", "profile": "high", "level": "4.1",
    --   "container": "mp4", "frame_rate": 29.97, "frame_rate_mode": "variable",
    --   "bit_depth": 8, "color_space": "bt709", "color_range": "limited",
    --   "bitrate_kbps": 8500, "sample_rate": 48000, "audio_codec": "aac",
    --   "audio_channels": 2, "audio_bitrate_kbps": 192,
    --   "hdr_format": null, "rotation": 0
    -- }
    -- technical_metadata example for image:
    -- {
    --   "format": "png", "color_space": "srgb", "dpi": 300,
    --   "has_alpha": true, "exif": { "camera": "...", "lens": "..." }
    -- }
    upload_state    JSONB,
    -- upload_state example (tus protocol):
    -- { "tus_id": "abc123", "bytes_uploaded": 536870912, "status": "complete",
    --   "checksum_sha256": "a1b2c3..." }
    ai_metadata     JSONB NOT NULL DEFAULT '{}',
    -- ai_metadata example:
    -- {
    --   "tags": [{"tag": "interview", "confidence": 0.95}, {"tag": "indoor", "confidence": 0.88}],
    --   "transcript_id": "uuid",
    --   "scene_count": 12,
    --   "detected_faces": 3,
    --   "dominant_colors": ["#1a1a1a", "#f5f5f5"],
    --   "content_rating": "safe"
    -- }
    is_deleted      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assets_org ON assets(organization_id);
CREATE INDEX idx_assets_project ON assets(project_id);
CREATE INDEX idx_assets_type ON assets(asset_type);
CREATE INDEX idx_assets_not_deleted ON assets(organization_id) WHERE is_deleted = false;
CREATE INDEX idx_assets_ai_tags ON assets USING gin((ai_metadata->'tags'));
CREATE INDEX idx_assets_duration ON assets(duration_ms) WHERE duration_ms IS NOT NULL;

CREATE TABLE renditions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES assets(id) ON DELETE CASCADE,
    rendition_type  VARCHAR(50) NOT NULL,  -- proxy, hls, dash, thumbnail, social_preview, broadcast
    status          VARCHAR(50) NOT NULL DEFAULT 'pending',
    storage_path    TEXT,
    playback_url    TEXT,
    file_size_bytes BIGINT,
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example for HLS:
    -- {
    --   "streaming_protocol": "hls", "codec": "h264",
    --   "width": 1280, "height": 720, "bitrate_kbps": 2500,
    --   "segment_duration_s": 6, "playlist_type": "vod",
    --   "drm": { "widevine": true, "fairplay": true }
    -- }
    -- config example for broadcast (SMPTE):
    -- {
    --   "container": "mxf", "codec": "prores_422hq",
    --   "width": 3840, "height": 2160, "frame_rate": 25.0,
    --   "color_space": "bt2020", "bit_depth": 10
    -- }
    quality_metrics JSONB,
    -- quality_metrics example:
    -- { "vmaf_score": 92.4, "psnr": 38.2, "ssim": 0.97, "bitrate_kbps": 2480 }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_renditions_asset ON renditions(asset_id);
CREATE INDEX idx_renditions_type ON renditions(rendition_type);
```

## Timeline & Editing

```sql
CREATE TABLE timelines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL DEFAULT 'Main Timeline',
    version         INTEGER NOT NULL DEFAULT 1,
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "frame_rate": 30.0, "width": 1920, "height": 1080,
    --   "background_color": "#000000", "audio_sample_rate": 48000
    -- }
    duration_ms     BIGINT NOT NULL DEFAULT 0,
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
    track_index     INTEGER NOT NULL,
    state           JSONB NOT NULL DEFAULT '{}',
    -- state example:
    -- {
    --   "muted": false, "locked": false, "visible": true,
    --   "volume": 1.0, "opacity": 1.0, "solo": false,
    --   "height_px": 80, "color": "#4A90D9"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tracks_timeline ON tracks(timeline_id);

CREATE TABLE clips (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    track_id        UUID NOT NULL REFERENCES tracks(id) ON DELETE CASCADE,
    asset_id        UUID REFERENCES assets(id),
    clip_type       VARCHAR(50) NOT NULL,  -- media, title, transition, gap, generated
    -- Core positioning (relational for timeline rendering queries)
    timeline_start_ms BIGINT NOT NULL,
    timeline_end_ms   BIGINT NOT NULL,
    source_start_ms   BIGINT DEFAULT 0,
    source_end_ms     BIGINT,
    -- Variable clip properties (JSONB for type-specific flexibility)
    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties example for media clip:
    -- {
    --   "speed": 1.0, "volume": 1.0, "opacity": 1.0,
    --   "position": { "x": 0, "y": 0 },
    --   "scale": { "x": 1.0, "y": 1.0 },
    --   "rotation": 0,
    --   "crop": { "top": 0, "right": 0, "bottom": 0, "left": 0 },
    --   "flip": { "horizontal": false, "vertical": false }
    -- }
    -- properties example for title clip:
    -- {
    --   "text": "Welcome to the Show",
    --   "font_family": "Inter", "font_size": 48, "font_weight": "bold",
    --   "color": "#FFFFFF", "background_color": "rgba(0,0,0,0.5)",
    --   "alignment": "center", "animation": "fade_in"
    -- }
    effects         JSONB NOT NULL DEFAULT '[]',
    -- effects example:
    -- [
    --   { "type": "color_correct", "order": 0,
    --     "params": { "brightness": 0.1, "contrast": 1.2, "saturation": 0.9 } },
    --   { "type": "fade_in", "order": 1,
    --     "params": { "duration_ms": 500, "curve": "ease_in_out" } }
    -- ]
    transition_in   JSONB,
    -- transition_in example:
    -- { "type": "crossfade", "duration_ms": 500, "curve": "linear" }
    transition_out  JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_clips_track ON clips(track_id);
CREATE INDEX idx_clips_asset ON clips(asset_id);
CREATE INDEX idx_clips_timeline_pos ON clips(track_id, timeline_start_ms);
```

## Captions & AI

```sql
CREATE TABLE captions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID REFERENCES assets(id) ON DELETE CASCADE,
    timeline_id     UUID REFERENCES timelines(id) ON DELETE CASCADE,
    language        VARCHAR(10) NOT NULL,
    format          VARCHAR(20) NOT NULL DEFAULT 'webvtt',
    source          VARCHAR(50) NOT NULL DEFAULT 'ai_generated',
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',
    storage_path    TEXT,
    -- All cues in a single JSONB array (efficient for bulk read/write)
    cues            JSONB NOT NULL DEFAULT '[]',
    -- cues example:
    -- [
    --   { "index": 0, "start_ms": 1000, "end_ms": 3500,
    --     "text": "Welcome to today's episode",
    --     "speaker": "Host", "confidence": 0.96 },
    --   { "index": 1, "start_ms": 3600, "end_ms": 6200,
    --     "text": "We have a great show for you",
    --     "speaker": "Host", "confidence": 0.94 }
    -- ]
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- { "engine": "whisper", "model_version": "large-v3",
    --   "total_cues": 245, "word_count": 3200,
    --   "avg_confidence": 0.94, "processing_time_ms": 45000 }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_captions_asset ON captions(asset_id);
CREATE INDEX idx_captions_timeline ON captions(timeline_id);

CREATE TABLE ai_jobs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    asset_id        UUID REFERENCES assets(id),
    timeline_id     UUID REFERENCES timelines(id),
    job_type        VARCHAR(100) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'queued',
    priority        SMALLINT NOT NULL DEFAULT 5,
    input           JSONB NOT NULL DEFAULT '{}',
    -- input example for highlight_detection:
    -- { "min_duration_s": 15, "max_clips": 10, "target_platforms": ["tiktok", "youtube_shorts"] }
    output          JSONB,
    -- output example for highlight_detection:
    -- {
    --   "highlights": [
    --     { "start_ms": 120000, "end_ms": 135000, "score": 0.92,
    --       "label": "Key insight", "suggested_aspect_ratios": ["9:16", "1:1"] },
    --     { "start_ms": 340000, "end_ms": 358000, "score": 0.87,
    --       "label": "Emotional moment", "suggested_aspect_ratios": ["9:16"] }
    --   ],
    --   "processing_time_ms": 28000, "model": "highlight-v2"
    -- }
    error           JSONB,
    -- error example: { "code": "MODEL_TIMEOUT", "message": "...", "retry_count": 2 }
    created_by      UUID NOT NULL REFERENCES users(id),
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_jobs_org ON ai_jobs(organization_id);
CREATE INDEX idx_ai_jobs_status ON ai_jobs(status);
```

## Publishing & Distribution

```sql
CREATE TABLE platform_connections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    platform        VARCHAR(50) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    credentials     JSONB NOT NULL,  -- encrypted at application level
    -- credentials example for YouTube:
    -- {
    --   "auth_type": "oauth2",
    --   "access_token": "ya29.a0...",
    --   "refresh_token": "1//0e...",
    --   "token_expires_at": "2026-05-20T14:00:00Z",
    --   "channel_id": "UCxxxxxx",
    --   "channel_title": "My Channel"
    -- }
    -- credentials example for TikTok:
    -- {
    --   "auth_type": "oauth2",
    --   "access_token": "act.xxx",
    --   "open_id": "xxx",
    --   "creator_username": "@mychannel"
    -- }
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_platform_conn_org ON platform_connections(organization_id);

CREATE TABLE publications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    timeline_id     UUID NOT NULL REFERENCES timelines(id),
    connection_id   UUID NOT NULL REFERENCES platform_connections(id),
    -- Core fields (relational for querying/filtering)
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',  -- draft, rendering, scheduled, publishing, published, failed
    scheduled_at    TIMESTAMPTZ,
    published_at    TIMESTAMPTZ,
    -- Platform-specific metadata (JSONB for per-platform flexibility)
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example for YouTube:
    -- {
    --   "title": "How AI is Changing Video Production",
    --   "description": "In this episode...",
    --   "tags": ["ai", "video", "production"],
    --   "category_id": "28",
    --   "privacy_status": "public",
    --   "made_for_kids": false,
    --   "default_language": "en",
    --   "thumbnail_url": "...",
    --   "playlist_ids": ["PLxxxxxx"],
    --   "end_screen_template": "subscribe_and_next"
    -- }
    -- metadata example for TikTok:
    -- {
    --   "title": "AI Video Magic ✨",
    --   "privacy_level": "PUBLIC_TO_EVERYONE",
    --   "disable_duet": false,
    --   "disable_stitch": false,
    --   "disable_comment": false,
    --   "brand_content_toggle": false,
    --   "brand_organic_toggle": false
    -- }
    -- metadata example for Instagram Reels:
    -- {
    --   "caption": "Creating videos just got easier...",
    --   "share_to_feed": true,
    --   "audio_name": "Original Audio",
    --   "location_id": null
    -- }
    render_config   JSONB NOT NULL DEFAULT '{}',
    -- render_config example:
    -- {
    --   "aspect_ratio": "9:16", "codec": "h264",
    --   "width": 1080, "height": 1920,
    --   "bitrate_kbps": 4000, "max_duration_s": 60,
    --   "include_captions": true, "caption_style": "burned_in",
    --   "caption_language": "en"
    -- }
    platform_response JSONB,
    -- platform_response example:
    -- {
    --   "platform_video_id": "dQw4w9WgXcQ",
    --   "platform_url": "https://youtube.com/watch?v=dQw4w9WgXcQ",
    --   "processing_status": "complete"
    -- }
    analytics       JSONB NOT NULL DEFAULT '{}',
    -- analytics example (updated periodically):
    -- {
    --   "last_fetched": "2026-05-20T12:00:00Z",
    --   "views": 15420, "likes": 892, "comments": 156,
    --   "shares": 234, "saves": 67,
    --   "avg_view_duration_s": 42.3,
    --   "click_through_rate": 0.048,
    --   "audience_retention": [1.0, 0.95, 0.88, 0.72, 0.65, 0.58]
    -- }
    error_details   JSONB,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_publications_project ON publications(project_id);
CREATE INDEX idx_publications_status ON publications(status);
CREATE INDEX idx_publications_scheduled ON publications(scheduled_at) WHERE scheduled_at IS NOT NULL;
CREATE INDEX idx_publications_connection ON publications(connection_id);
```

## Collaboration & Audit

```sql
CREATE TABLE comments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    parent_id       UUID REFERENCES comments(id) ON DELETE CASCADE,
    body            TEXT NOT NULL,
    context         JSONB NOT NULL DEFAULT '{}',
    -- context example:
    -- {
    --   "timeline_id": "uuid", "clip_id": "uuid",
    --   "timestamp_ms": 45000,
    --   "drawing_annotations": [{ "type": "circle", "x": 400, "y": 300, "radius": 50 }]
    -- }
    is_resolved     BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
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
CREATE INDEX idx_activity_resource ON activity_log(resource_type, resource_id);
```

## Example Queries

### Search assets by AI-detected tags

```sql
-- Find all assets tagged "interview" with confidence > 0.8
SELECT id, filename, duration_ms, ai_metadata->'tags' as tags
FROM assets
WHERE organization_id = '{{org_id}}'
  AND is_deleted = false
  AND ai_metadata->'tags' @> '[{"tag": "interview"}]'::jsonb;
```

### Get platform-specific publishing metadata

```sql
-- No need for platform-specific tables; just query the JSONB
SELECT
    p.id,
    p.status,
    p.metadata->>'title' as title,
    p.platform_response->>'platform_url' as url,
    (p.analytics->>'views')::bigint as views,
    pc.platform
FROM publications p
JOIN platform_connections pc ON p.connection_id = pc.id
WHERE p.project_id = '{{project_id}}'
ORDER BY (p.analytics->>'views')::bigint DESC NULLS LAST;
```

### Retrieve a full timeline with tracks, clips, and effects

```sql
SELECT
    t.id as timeline_id,
    t.settings,
    tr.id as track_id,
    tr.track_type,
    tr.track_index,
    tr.state as track_state,
    c.id as clip_id,
    c.clip_type,
    c.timeline_start_ms,
    c.timeline_end_ms,
    c.properties,
    c.effects,
    c.transition_in,
    c.transition_out,
    a.filename as asset_filename,
    a.thumbnail_url
FROM timelines t
JOIN tracks tr ON tr.timeline_id = t.id
LEFT JOIN clips c ON c.track_id = tr.id
LEFT JOIN assets a ON c.asset_id = a.id
WHERE t.id = '{{timeline_id}}'
ORDER BY tr.track_index, c.timeline_start_ms;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 3 | organizations, users, memberships |
| Projects & Assets | 3 | projects, assets, renditions |
| Timeline & Editing | 3 | timelines, tracks, clips |
| Captions & AI | 2 | captions, ai_jobs |
| Publishing | 2 | platform_connections, publications |
| Collaboration & Audit | 2 | comments, activity_log |
| **Total** | **15** | ~45% fewer tables than normalized model |

---

## Key Design Decisions

1. **JSONB for platform-specific publishing metadata** — YouTube, TikTok, Instagram, LinkedIn, and Vimeo each require completely different fields (YouTube has `category_id` and `made_for_kids`; TikTok has `disable_duet` and `disable_stitch`; Instagram has `share_to_feed`). A single `publications.metadata` JSONB column handles all platforms without per-platform tables.

2. **JSONB for clip properties and effects** — clip properties vary by type (media clips have speed/volume, title clips have font/text, effect clips have parameters). Storing in JSONB avoids either a wide sparse table or a complex inheritance pattern.

3. **Captions cues as JSONB array** — for most operations (display during playback, export to WebVTT), all cues for a caption track are loaded at once. Storing them as a JSONB array avoids N+1 queries and simplifies bulk operations. Trade-off: cross-caption text search requires a GIN index or full-text-search on the JSONB.

4. **`technical_metadata` JSONB on assets** — video, audio, and image assets have completely different technical properties (frame rate vs. sample rate vs. DPI). JSONB absorbs this variability while core fields (duration_ms, width, height) remain relational for filtering.

5. **Analytics stored inline on publications** — rather than a separate analytics table with time-series data, the latest analytics snapshot is stored directly on the publication. This simplifies the common query ("show me all my published videos with their stats") at the cost of losing historical analytics trends.

6. **GIN indexes on JSONB** — PostgreSQL GIN indexes on `ai_metadata->'tags'` and `config->'labels'` enable efficient containment queries without extracting JSONB into relational columns.

7. **Credentials as JSONB** — each publishing platform has different OAuth fields and token structures. JSONB allows storing platform-specific auth data without schema coupling. All credential JSONB is encrypted at the application layer.

8. **15 tables vs. 27** — the hybrid approach consolidates the normalized model's 27 tables into 15 by folding variable data into JSONB. This reduces migration count, JOIN depth, and cognitive overhead for the development team.

9. **`render_config` on publications** — each publication can target a different aspect ratio, codec, and resolution. Storing this as JSONB alongside the publication means a single project can publish 16:9 to YouTube and 9:16 to TikTok without separate render configuration tables.

10. **Activity log with JSONB details** — mirrors the normalized model's audit log but with a simpler name and the same JSONB flexibility for recording structured change details.
