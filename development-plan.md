# Video Production & Publishing — Phased Development Plan

> Project: 168-video-production-publishing · Created: 2026-05-25
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | TypeScript (Node.js) | Full-stack language covering API, frontend, and build tooling; strong FFmpeg bindings (fluent-ffmpeg); WebCodecs API support in the browser; best fit for a browser-based video editor with real-time collaboration |
| API framework | Fastify + tRPC | Fastify provides high-performance HTTP for file uploads (tus protocol) and streaming; tRPC provides end-to-end type safety between API and React frontend; OpenAPI spec auto-generated via fastify-swagger for third-party integrations |
| Database | PostgreSQL 16 | JSONB support for hybrid relational+JSON data model (Data Model Suggestion 3); GIN indexes for AI tag search; row-level security for multi-tenancy; partitioning for audit logs; mature ecosystem |
| Task queue | BullMQ (Redis-backed) | Async processing for video transcoding (FFmpeg), AI captioning, highlight detection, and publishing jobs; supports priorities, retries, rate limiting, and job progress tracking |
| Cache / Pub-Sub | Redis 7 | Shared backing store for BullMQ task queue, session cache, real-time collaboration pub-sub (WebSocket fan-out), and rate limiting |
| Frontend | React 19 + Next.js 15 | Server components for dashboard/project listing pages; client components for the timeline editor; App Router for file-based routing; server actions for form submissions |
| Timeline editor | Custom canvas (HTML5 Canvas + React) | No off-the-shelf React timeline editor meets the requirements; canvas-based rendering provides 60fps timeline scrubbing; WebCodecs API for frame-accurate preview |
| Video processing | FFmpeg (via fluent-ffmpeg) | Industry-standard transcoding, HLS/DASH packaging, thumbnail extraction, waveform generation; wraps all codec/container support (H.264, H.265, AV1, MP4, WebM, MKV) |
| AI captioning | OpenAI Whisper API + local whisper.cpp fallback | Whisper large-v3 for high-accuracy transcription in 100+ languages; local whisper.cpp for self-hosted deployments; speaker diarisation via pyannote.audio |
| AI features | Anthropic Claude API + custom models | Claude for semantic video search, highlight labelling, and B-roll suggestions; custom lightweight models for scene detection and reframing |
| Object storage | S3-compatible (AWS S3 / MinIO) | S3 for cloud deployment; MinIO for self-hosted; presigned URLs for direct browser upload; lifecycle policies for rendition cleanup |
| Real-time collaboration | Yjs (CRDT) + WebSocket | Yjs provides conflict-free collaborative editing of timeline state; WebSocket transport via HocusPocus server; proven by Figma-like collaborative editors |
| Streaming delivery | HLS via hls.js | HLS (RFC 8216) with fMP4 segments (CMAF); hls.js for browser playback; Video.js as the player shell; supports Widevine/FairPlay DRM via EME |
| Upload protocol | tus (resumable upload) | Open protocol for reliable large file uploads (RFC-aligned); used by Vimeo, Mux, and Cloudinary; tus-node-server for the backend; tus-js-client for the browser |
| Authentication | NextAuth.js + OAuth 2.0 | Email/password + Google/GitHub OAuth; JWT session tokens (RFC 7519); per-organization RBAC |
| Containerisation | Docker + Docker Compose | Multi-service deployment (API, worker, frontend, Redis, PostgreSQL, MinIO); single docker-compose.yml for local development and self-hosted deployment |
| Testing | Vitest + Playwright | Vitest for unit and integration tests (fast, ESM-native, compatible with the TypeScript ecosystem); Playwright for E2E browser tests of the editor UI |
| Code quality | ESLint + Prettier + TypeScript strict mode | ESLint with @typescript-eslint for linting; Prettier for formatting; TypeScript strict mode with no-any for type safety |
| Package manager | pnpm | Workspace support for monorepo (frontend + API + shared types + worker); faster installs and strict dependency resolution |
| Monorepo | Turborepo | Orchestrates build/test/lint across packages; caches build artifacts; parallelises independent tasks |

### Project Structure

```
video-production-publishing/
├── turbo.json
├── pnpm-workspace.yaml
├── docker-compose.yml
├── Dockerfile.api
├── Dockerfile.worker
├── Dockerfile.web
├── .env.example
├── packages/
│   ├── shared/                          # Shared types, constants, utilities
│   │   ├── src/
│   │   │   ├── types/
│   │   │   │   ├── asset.ts
│   │   │   │   ├── timeline.ts
│   │   │   │   ├── project.ts
│   │   │   │   ├── publishing.ts
│   │   │   │   ├── ai-jobs.ts
│   │   │   │   └── index.ts
│   │   │   ├── constants/
│   │   │   │   ├── codecs.ts
│   │   │   │   ├── platforms.ts
│   │   │   │   └── aspect-ratios.ts
│   │   │   └── utils/
│   │   │       ├── time.ts
│   │   │       └── validation.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── db/                              # Database schema, migrations, queries
│   │   ├── src/
│   │   │   ├── schema.ts                # Drizzle ORM schema definitions
│   │   │   ├── migrations/
│   │   │   ├── seed.ts
│   │   │   └── client.ts
│   │   ├── drizzle.config.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── api/                             # Fastify API server
│   │   ├── src/
│   │   │   ├── server.ts
│   │   │   ├── router/
│   │   │   │   ├── auth.ts
│   │   │   │   ├── organizations.ts
│   │   │   │   ├── projects.ts
│   │   │   │   ├── assets.ts
│   │   │   │   ├── timelines.ts
│   │   │   │   ├── captions.ts
│   │   │   │   ├── ai-jobs.ts
│   │   │   │   ├── publishing.ts
│   │   │   │   └── collaboration.ts
│   │   │   ├── middleware/
│   │   │   │   ├── auth.ts
│   │   │   │   ├── rbac.ts
│   │   │   │   └── rate-limit.ts
│   │   │   ├── services/
│   │   │   │   ├── asset.service.ts
│   │   │   │   ├── timeline.service.ts
│   │   │   │   ├── transcoding.service.ts
│   │   │   │   ├── caption.service.ts
│   │   │   │   ├── publishing.service.ts
│   │   │   │   └── ai.service.ts
│   │   │   ├── upload/
│   │   │   │   └── tus-handler.ts
│   │   │   └── websocket/
│   │   │       ├── collaboration.ts
│   │   │       └── job-progress.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── worker/                          # Background job processor
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── processors/
│   │   │   │   ├── transcode.ts
│   │   │   │   ├── caption.ts
│   │   │   │   ├── highlight.ts
│   │   │   │   ├── reframe.ts
│   │   │   │   ├── scene-detect.ts
│   │   │   │   ├── render.ts
│   │   │   │   └── publish.ts
│   │   │   └── ffmpeg/
│   │   │       ├── commands.ts
│   │   │       ├── hls.ts
│   │   │       └── probe.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   └── web/                             # Next.js frontend
│       ├── src/
│       │   ├── app/
│       │   │   ├── layout.tsx
│       │   │   ├── page.tsx
│       │   │   ├── (auth)/
│       │   │   │   ├── login/
│       │   │   │   └── register/
│       │   │   ├── (dashboard)/
│       │   │   │   ├── projects/
│       │   │   │   ├── assets/
│       │   │   │   ├── publishing/
│       │   │   │   └── settings/
│       │   │   └── editor/
│       │   │       └── [timelineId]/
│       │   ├── components/
│       │   │   ├── ui/                  # Base UI components (shadcn/ui)
│       │   │   ├── editor/
│       │   │   │   ├── Timeline.tsx
│       │   │   │   ├── Track.tsx
│       │   │   │   ├── Clip.tsx
│       │   │   │   ├── Toolbar.tsx
│       │   │   │   ├── PreviewPlayer.tsx
│       │   │   │   ├── PropertyPanel.tsx
│       │   │   │   ├── AssetBrowser.tsx
│       │   │   │   └── CaptionEditor.tsx
│       │   │   ├── publishing/
│       │   │   │   ├── PlatformConnect.tsx
│       │   │   │   ├── PublishDialog.tsx
│       │   │   │   └── SchedulePicker.tsx
│       │   │   └── collaboration/
│       │   │       ├── CommentThread.tsx
│       │   │       └── PresenceCursors.tsx
│       │   ├── hooks/
│       │   │   ├── useTimeline.ts
│       │   │   ├── useCollaboration.ts
│       │   │   ├── useAssetUpload.ts
│       │   │   └── useVideoPlayer.ts
│       │   └── lib/
│       │       ├── api-client.ts
│       │       ├── timeline-engine.ts
│       │       └── webcodecs.ts
│       ├── package.json
│       └── tsconfig.json
├── tests/
│   ├── fixtures/
│   │   ├── sample-video-720p.mp4
│   │   ├── sample-audio.wav
│   │   ├── sample-caption.vtt
│   │   └── timeline-document.json
│   ├── e2e/
│   │   ├── upload.spec.ts
│   │   ├── editor.spec.ts
│   │   ├── publishing.spec.ts
│   │   └── collaboration.spec.ts
│   └── integration/
│       ├── api/
│       └── worker/
└── scripts/
    ├── dev.sh
    ├── seed-db.sh
    └── generate-test-fixtures.sh
```

---

## Phase 1: Foundation & Project Skeleton

### Purpose

Establish the monorepo structure, development tooling, database schema, authentication, and Docker environment. After this phase, a developer can run `docker-compose up`, create an account, log in, and see an empty dashboard. This is the scaffolding every subsequent phase builds upon.

### Tasks

#### 1.1 — Monorepo Setup & Tooling

**What**: Initialise the pnpm workspace with Turborepo, configure TypeScript, ESLint, Prettier, and shared tsconfig across all packages.

**Design**:

```typescript
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**"] },
    "dev": { "cache": false, "persistent": true },
    "lint": {},
    "test": { "dependsOn": ["build"] },
    "typecheck": { "dependsOn": ["^build"] }
  }
}

// pnpm-workspace.yaml
packages:
  - "packages/*"

// packages/shared/tsconfig.json (base config extended by all packages)
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src"
  }
}
```

**Testing**:
- `Unit: pnpm install completes without peer dependency warnings`
- `Unit: turbo build succeeds across all packages`
- `Unit: turbo lint passes with zero violations on scaffolded code`
- `Unit: turbo typecheck passes with zero errors`

---

#### 1.2 — Database Schema & Migrations

**What**: Define the PostgreSQL schema using Drizzle ORM, following the Hybrid Relational + JSONB data model (Data Model Suggestion 3), and create initial migrations.

**Design**:

```typescript
// packages/db/src/schema.ts
import { pgTable, uuid, varchar, text, bigint, integer, boolean,
         timestamp, jsonb, index, uniqueIndex } from "drizzle-orm/pg-core";

export const organizations = pgTable("organizations", {
  id:        uuid("id").primaryKey().defaultRandom(),
  name:      varchar("name", { length: 255 }).notNull(),
  slug:      varchar("slug", { length: 100 }).notNull().unique(),
  planTier:  varchar("plan_tier", { length: 50 }).notNull().default("free"),
  settings:  jsonb("settings").notNull().default({}),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
});

export const users = pgTable("users", {
  id:          uuid("id").primaryKey().defaultRandom(),
  email:       varchar("email", { length: 255 }).notNull().unique(),
  displayName: varchar("display_name", { length: 255 }).notNull(),
  avatarUrl:   text("avatar_url"),
  auth:        jsonb("auth").notNull().default({}),
  preferences: jsonb("preferences").notNull().default({}),
  lastLoginAt: timestamp("last_login_at", { withTimezone: true }),
  createdAt:   timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt:   timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
});

export const memberships = pgTable("memberships", {
  id:             uuid("id").primaryKey().defaultRandom(),
  organizationId: uuid("organization_id").notNull().references(() => organizations.id, { onDelete: "cascade" }),
  userId:         uuid("user_id").notNull().references(() => users.id, { onDelete: "cascade" }),
  role:           varchar("role", { length: 50 }).notNull().default("editor"),
  permissions:    jsonb("permissions").notNull().default([]),
  createdAt:      timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  uniqueMember: uniqueIndex("uq_membership").on(t.organizationId, t.userId),
  orgIdx:       index("idx_memberships_org").on(t.organizationId),
  userIdx:      index("idx_memberships_user").on(t.userId),
}));

export const projects = pgTable("projects", {
  id:             uuid("id").primaryKey().defaultRandom(),
  organizationId: uuid("organization_id").notNull().references(() => organizations.id, { onDelete: "cascade" }),
  name:           varchar("name", { length: 255 }).notNull(),
  description:    text("description"),
  status:         varchar("status", { length: 50 }).notNull().default("draft"),
  config:         jsonb("config").notNull().default({}),
  createdBy:      uuid("created_by").notNull().references(() => users.id),
  createdAt:      timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt:      timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  orgIdx:    index("idx_projects_org").on(t.organizationId),
  statusIdx: index("idx_projects_status").on(t.status),
}));

export const assets = pgTable("assets", {
  id:                uuid("id").primaryKey().defaultRandom(),
  organizationId:    uuid("organization_id").notNull().references(() => organizations.id, { onDelete: "cascade" }),
  projectId:         uuid("project_id").references(() => projects.id, { onDelete: "set null" }),
  uploadedBy:        uuid("uploaded_by").notNull().references(() => users.id),
  assetType:         varchar("asset_type", { length: 50 }).notNull(),
  filename:          varchar("filename", { length: 500 }).notNull(),
  mimeType:          varchar("mime_type", { length: 100 }).notNull(),
  fileSizeBytes:     bigint("file_size_bytes", { mode: "number" }).notNull(),
  storagePath:       text("storage_path").notNull(),
  thumbnailUrl:      text("thumbnail_url"),
  durationMs:        bigint("duration_ms", { mode: "number" }),
  width:             integer("width"),
  height:            integer("height"),
  technicalMetadata: jsonb("technical_metadata").notNull().default({}),
  uploadState:       jsonb("upload_state"),
  aiMetadata:        jsonb("ai_metadata").notNull().default({}),
  isDeleted:         boolean("is_deleted").notNull().default(false),
  createdAt:         timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt:         timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  orgIdx:     index("idx_assets_org").on(t.organizationId),
  typeIdx:    index("idx_assets_type").on(t.assetType),
  notDeleted: index("idx_assets_not_deleted").on(t.organizationId).where(sql`is_deleted = false`),
}));

export const renditions = pgTable("renditions", {
  id:             uuid("id").primaryKey().defaultRandom(),
  assetId:        uuid("asset_id").notNull().references(() => assets.id, { onDelete: "cascade" }),
  renditionType:  varchar("rendition_type", { length: 50 }).notNull(),
  status:         varchar("status", { length: 50 }).notNull().default("pending"),
  storagePath:    text("storage_path"),
  playbackUrl:    text("playback_url"),
  fileSizeBytes:  bigint("file_size_bytes", { mode: "number" }),
  config:         jsonb("config").notNull().default({}),
  qualityMetrics: jsonb("quality_metrics"),
  createdAt:      timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  assetIdx: index("idx_renditions_asset").on(t.assetId),
  typeIdx:  index("idx_renditions_type").on(t.renditionType),
}));

export const timelines = pgTable("timelines", {
  id:         uuid("id").primaryKey().defaultRandom(),
  projectId:  uuid("project_id").notNull().references(() => projects.id, { onDelete: "cascade" }),
  name:       varchar("name", { length: 255 }).notNull().default("Main Timeline"),
  version:    integer("version").notNull().default(1),
  settings:   jsonb("settings").notNull().default({}),
  durationMs: bigint("duration_ms", { mode: "number" }).notNull().default(0),
  isActive:   boolean("is_active").notNull().default(true),
  createdBy:  uuid("created_by").notNull().references(() => users.id),
  createdAt:  timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt:  timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  projectIdx: index("idx_timelines_project").on(t.projectId),
}));

export const tracks = pgTable("tracks", {
  id:         uuid("id").primaryKey().defaultRandom(),
  timelineId: uuid("timeline_id").notNull().references(() => timelines.id, { onDelete: "cascade" }),
  trackType:  varchar("track_type", { length: 20 }).notNull(),
  name:       varchar("name", { length: 255 }),
  trackIndex: integer("track_index").notNull(),
  state:      jsonb("state").notNull().default({}),
  createdAt:  timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt:  timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  timelineIdx: index("idx_tracks_timeline").on(t.timelineId),
}));

export const clips = pgTable("clips", {
  id:              uuid("id").primaryKey().defaultRandom(),
  trackId:         uuid("track_id").notNull().references(() => tracks.id, { onDelete: "cascade" }),
  assetId:         uuid("asset_id").references(() => assets.id),
  clipType:        varchar("clip_type", { length: 50 }).notNull(),
  timelineStartMs: bigint("timeline_start_ms", { mode: "number" }).notNull(),
  timelineEndMs:   bigint("timeline_end_ms", { mode: "number" }).notNull(),
  sourceStartMs:   bigint("source_start_ms", { mode: "number" }).default(0),
  sourceEndMs:     bigint("source_end_ms", { mode: "number" }),
  properties:      jsonb("properties").notNull().default({}),
  effects:         jsonb("effects").notNull().default([]),
  transitionIn:    jsonb("transition_in"),
  transitionOut:   jsonb("transition_out"),
  createdAt:       timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt:       timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  trackIdx:    index("idx_clips_track").on(t.trackId),
  assetIdx:    index("idx_clips_asset").on(t.assetId),
  timelinePos: index("idx_clips_timeline_pos").on(t.trackId, t.timelineStartMs),
}));

export const captions = pgTable("captions", {
  id:          uuid("id").primaryKey().defaultRandom(),
  assetId:     uuid("asset_id").references(() => assets.id, { onDelete: "cascade" }),
  timelineId:  uuid("timeline_id").references(() => timelines.id, { onDelete: "cascade" }),
  language:    varchar("language", { length: 10 }).notNull(),
  format:      varchar("format", { length: 20 }).notNull().default("webvtt"),
  source:      varchar("source", { length: 50 }).notNull().default("ai_generated"),
  status:      varchar("status", { length: 50 }).notNull().default("draft"),
  storagePath: text("storage_path"),
  cues:        jsonb("cues").notNull().default([]),
  metadata:    jsonb("metadata").notNull().default({}),
  createdAt:   timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt:   timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  assetIdx:    index("idx_captions_asset").on(t.assetId),
  timelineIdx: index("idx_captions_timeline").on(t.timelineId),
}));

export const aiJobs = pgTable("ai_jobs", {
  id:             uuid("id").primaryKey().defaultRandom(),
  organizationId: uuid("organization_id").notNull().references(() => organizations.id, { onDelete: "cascade" }),
  assetId:        uuid("asset_id").references(() => assets.id),
  timelineId:     uuid("timeline_id").references(() => timelines.id),
  jobType:        varchar("job_type", { length: 100 }).notNull(),
  status:         varchar("status", { length: 50 }).notNull().default("queued"),
  priority:       integer("priority").notNull().default(5),
  input:          jsonb("input").notNull().default({}),
  output:         jsonb("output"),
  error:          jsonb("error"),
  createdBy:      uuid("created_by").notNull().references(() => users.id),
  startedAt:      timestamp("started_at", { withTimezone: true }),
  completedAt:    timestamp("completed_at", { withTimezone: true }),
  createdAt:      timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  orgIdx:    index("idx_ai_jobs_org").on(t.organizationId),
  statusIdx: index("idx_ai_jobs_status").on(t.status),
}));

export const platformConnections = pgTable("platform_connections", {
  id:             uuid("id").primaryKey().defaultRandom(),
  organizationId: uuid("organization_id").notNull().references(() => organizations.id, { onDelete: "cascade" }),
  platform:       varchar("platform", { length: 50 }).notNull(),
  displayName:    varchar("display_name", { length: 255 }).notNull(),
  credentials:    jsonb("credentials").notNull(),
  isActive:       boolean("is_active").notNull().default(true),
  createdAt:      timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt:      timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  orgIdx: index("idx_platform_conn_org").on(t.organizationId),
}));

export const publications = pgTable("publications", {
  id:               uuid("id").primaryKey().defaultRandom(),
  projectId:        uuid("project_id").notNull().references(() => projects.id, { onDelete: "cascade" }),
  timelineId:       uuid("timeline_id").notNull().references(() => timelines.id),
  connectionId:     uuid("connection_id").notNull().references(() => platformConnections.id),
  status:           varchar("status", { length: 50 }).notNull().default("draft"),
  scheduledAt:      timestamp("scheduled_at", { withTimezone: true }),
  publishedAt:      timestamp("published_at", { withTimezone: true }),
  metadata:         jsonb("metadata").notNull().default({}),
  renderConfig:     jsonb("render_config").notNull().default({}),
  platformResponse: jsonb("platform_response"),
  analytics:        jsonb("analytics").notNull().default({}),
  errorDetails:     jsonb("error_details"),
  createdBy:        uuid("created_by").notNull().references(() => users.id),
  createdAt:        timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt:        timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  projectIdx:  index("idx_publications_project").on(t.projectId),
  statusIdx:   index("idx_publications_status").on(t.status),
  scheduledIdx: index("idx_publications_scheduled").on(t.scheduledAt),
}));

export const comments = pgTable("comments", {
  id:         uuid("id").primaryKey().defaultRandom(),
  projectId:  uuid("project_id").notNull().references(() => projects.id, { onDelete: "cascade" }),
  userId:     uuid("user_id").notNull().references(() => users.id),
  parentId:   uuid("parent_id").references(() => comments.id, { onDelete: "cascade" }),
  body:       text("body").notNull(),
  context:    jsonb("context").notNull().default({}),
  isResolved: boolean("is_resolved").notNull().default(false),
  createdAt:  timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt:  timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  projectIdx: index("idx_comments_project").on(t.projectId),
}));

export const activityLog = pgTable("activity_log", {
  id:             uuid("id").primaryKey().defaultRandom(),
  organizationId: uuid("organization_id").notNull().references(() => organizations.id),
  userId:         uuid("user_id").references(() => users.id),
  action:         varchar("action", { length: 100 }).notNull(),
  resourceType:   varchar("resource_type", { length: 50 }).notNull(),
  resourceId:     uuid("resource_id"),
  details:        jsonb("details").notNull().default({}),
  createdAt:      timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  orgIdx:      index("idx_activity_org").on(t.organizationId, t.createdAt),
  resourceIdx: index("idx_activity_resource").on(t.resourceType, t.resourceId),
}));
```

**Testing**:
- `Unit: drizzle-kit generate produces valid SQL migration files`
- `Integration (real DB): migration applies cleanly to empty PostgreSQL 16 database`
- `Integration (real DB): migration is idempotent — running twice does not error`
- `Unit: all foreign key references resolve correctly`
- `Unit: JSONB default values are valid JSON`

---

#### 1.3 — Authentication & Organisation Management

**What**: Implement user registration, login (email/password + OAuth), JWT session handling, organisation creation, and role-based membership.

**Design**:

```typescript
// packages/shared/src/types/auth.ts
export interface AuthUser {
  id: string;
  email: string;
  displayName: string;
  avatarUrl: string | null;
  organizationId: string;
  role: "owner" | "admin" | "editor" | "reviewer" | "viewer";
  permissions: string[];
}

export interface RegisterInput {
  email: string;
  password: string;
  displayName: string;
}

export interface LoginInput {
  email: string;
  password: string;
}

export interface OAuthCallbackInput {
  provider: "google" | "github";
  code: string;
  state: string;
}

// API endpoints
// POST /api/auth/register        → { user, token }
// POST /api/auth/login           → { user, token }
// GET  /api/auth/oauth/:provider → redirect to provider
// GET  /api/auth/oauth/callback  → { user, token }
// POST /api/auth/logout          → 204
// GET  /api/auth/me              → AuthUser

// POST /api/organizations                       → Organization
// GET  /api/organizations/:id                    → Organization
// PATCH /api/organizations/:id                   → Organization
// POST /api/organizations/:id/members            → Membership
// DELETE /api/organizations/:id/members/:userId   → 204
// PATCH /api/organizations/:id/members/:userId    → Membership (role change)
```

RBAC middleware:

```typescript
// packages/api/src/middleware/rbac.ts
export function requireRole(...roles: string[]) {
  return async (req: FastifyRequest, reply: FastifyReply) => {
    const user = req.user as AuthUser;
    if (!roles.includes(user.role)) {
      return reply.code(403).send({ error: "Insufficient permissions" });
    }
  };
}

export function requirePermission(permission: string) {
  return async (req: FastifyRequest, reply: FastifyReply) => {
    const user = req.user as AuthUser;
    if (!user.permissions.includes(permission)) {
      return reply.code(403).send({ error: `Missing permission: ${permission}` });
    }
  };
}
```

Password hashing uses bcrypt with cost factor 12. JWT tokens are signed with RS256, expire after 7 days, and include `userId`, `organizationId`, and `role`.

**Testing**:
- `Unit: valid registration input → user created, hashed password stored, JWT returned`
- `Unit: duplicate email registration → 409 Conflict error`
- `Unit: valid login → JWT with correct claims returned`
- `Unit: invalid password → 401 Unauthorized`
- `Unit: JWT with expired token → 401 Unauthorized`
- `Unit: RBAC — editor role cannot access /organizations/:id/members POST`
- `Unit: RBAC — owner role can access all endpoints`
- `Integration (mocked OAuth): Google OAuth callback with valid code → user created/linked, JWT returned`
- `Integration (mocked OAuth): OAuth callback with invalid state → 400 Bad Request`
- `Integration (real DB): create organisation → organisation persisted with correct slug`
- `Integration (real DB): invite member → membership created with default editor role`

---

#### 1.4 — Docker Compose Development Environment

**What**: Create Docker Compose configuration for local development with hot-reload, PostgreSQL, Redis, and MinIO (S3-compatible object storage).

**Design**:

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: videoprod
      POSTGRES_USER: videoprod
      POSTGRES_PASSWORD: devpassword
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U videoprod"]
      interval: 5s
      timeout: 3s
      retries: 5

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s

  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes: ["miniodata:/data"]

  api:
    build:
      context: .
      dockerfile: Dockerfile.api
      target: dev
    ports: ["4000:4000"]
    depends_on:
      postgres: { condition: service_healthy }
      redis: { condition: service_healthy }
      minio: { condition: service_started }
    environment:
      DATABASE_URL: postgres://videoprod:devpassword@postgres:5432/videoprod
      REDIS_URL: redis://redis:6379
      S3_ENDPOINT: http://minio:9000
      S3_ACCESS_KEY: minioadmin
      S3_SECRET_KEY: minioadmin
      S3_BUCKET: videoprod-assets
      JWT_SECRET: dev-secret-key
    volumes:
      - ./packages/api/src:/app/packages/api/src
      - ./packages/shared/src:/app/packages/shared/src

  worker:
    build:
      context: .
      dockerfile: Dockerfile.worker
      target: dev
    depends_on:
      postgres: { condition: service_healthy }
      redis: { condition: service_healthy }
      minio: { condition: service_started }
    environment:
      DATABASE_URL: postgres://videoprod:devpassword@postgres:5432/videoprod
      REDIS_URL: redis://redis:6379
      S3_ENDPOINT: http://minio:9000
      S3_ACCESS_KEY: minioadmin
      S3_SECRET_KEY: minioadmin
      S3_BUCKET: videoprod-assets
    volumes:
      - ./packages/worker/src:/app/packages/worker/src

  web:
    build:
      context: .
      dockerfile: Dockerfile.web
      target: dev
    ports: ["3000:3000"]
    depends_on: ["api"]
    environment:
      NEXT_PUBLIC_API_URL: http://localhost:4000
    volumes:
      - ./packages/web/src:/app/packages/web/src

volumes:
  pgdata:
  miniodata:
```

```ini
# .env.example
DATABASE_URL=postgres://videoprod:devpassword@localhost:5432/videoprod
REDIS_URL=redis://localhost:6379
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=videoprod-assets
JWT_SECRET=change-me-in-production
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
WHISPER_API_KEY=
ANTHROPIC_API_KEY=
```

**Testing**:
- `Integration: docker-compose up --build completes without errors`
- `Integration: PostgreSQL healthcheck passes within 15 seconds`
- `Integration: API server responds to GET /health with 200`
- `Integration: MinIO bucket creation script succeeds`
- `Integration: hot-reload — modifying an API source file triggers restart`

---

#### 1.5 — Dashboard Shell & Project CRUD

**What**: Build the Next.js dashboard with project listing, creation, and basic navigation. No editor functionality yet — just the organisational shell.

**Design**:

```typescript
// packages/shared/src/types/project.ts
export interface Project {
  id: string;
  organizationId: string;
  name: string;
  description: string | null;
  status: "draft" | "in_progress" | "review" | "approved" | "published" | "archived";
  config: ProjectConfig;
  createdBy: string;
  createdAt: string;
  updatedAt: string;
}

export interface ProjectConfig {
  targetPlatforms: Platform[];
  dueDate: string | null;
  defaultAspectRatio: "16:9" | "9:16" | "1:1" | "4:5";
  labels: string[];
}

export type Platform = "youtube" | "tiktok" | "instagram_reels" | "linkedin" | "vimeo";

// API routes
// GET    /api/projects              → { projects: Project[], total: number }
// POST   /api/projects              → Project
// GET    /api/projects/:id          → Project
// PATCH  /api/projects/:id          → Project
// DELETE /api/projects/:id          → 204

// Next.js pages
// /                      → redirect to /projects
// /projects              → project list with create button
// /projects/new          → create project form
// /projects/:id          → project detail with timeline list
// /settings              → organisation settings
```

**Testing**:
- `Unit: ProjectConfig Zod schema validates correct input`
- `Unit: ProjectConfig Zod schema rejects invalid aspect ratio`
- `Integration (real DB): create project → project appears in list endpoint`
- `Integration (real DB): delete project → cascades to timelines`
- `E2E: navigate to /projects → see empty state with "Create Project" button`
- `E2E: fill create project form → project appears in list`
- `E2E: click project → see project detail page with empty timeline list`

---

## Phase 2: Asset Management & Upload Pipeline

### Purpose

Enable users to upload video, audio, and image files via the tus resumable upload protocol, store them in S3-compatible storage, extract technical metadata using FFmpeg, and generate thumbnails and proxy renditions. After this phase, the asset library is functional and ready to supply media to the timeline editor.

### Tasks

#### 2.1 — tus Resumable Upload Server

**What**: Implement the tus protocol (tus.io) for reliable large file uploads with pause/resume support, progress tracking, and direct S3 storage.

**Design**:

```typescript
// packages/api/src/upload/tus-handler.ts
import { Server as TusServer } from "@tus/server";
import { S3Store } from "@tus/s3-store";

export function createTusServer(config: {
  s3Endpoint: string;
  s3Bucket: string;
  s3AccessKey: string;
  s3SecretKey: string;
  maxSizeBytes: number;
}): TusServer {
  const store = new S3Store({
    s3ClientConfig: {
      endpoint: config.s3Endpoint,
      credentials: {
        accessKeyId: config.s3AccessKey,
        secretAccessKey: config.s3SecretKey,
      },
      forcePathStyle: true,
    },
    bucket: config.s3Bucket,
    partSize: 8 * 1024 * 1024, // 8MB multipart chunks
  });

  return new TusServer({
    path: "/api/uploads",
    datastore: store,
    maxSize: config.maxSizeBytes,
    generateUrl: (req, { proto, host, path, id }) =>
      `${proto}://${host}${path}/${id}`,
    namingFunction: (req) => `${crypto.randomUUID()}`,
    onUploadCreate: async (req, res, upload) => {
      // Validate file type from metadata
      const mimeType = upload.metadata?.filetype;
      const allowedTypes = ["video/", "audio/", "image/"];
      if (!allowedTypes.some((t) => mimeType?.startsWith(t))) {
        throw { status_code: 415, body: "Unsupported media type" };
      }
      // Create uploads record in database
      return res;
    },
    onUploadFinish: async (req, res, upload) => {
      // Enqueue asset processing job (probe + thumbnail + proxy)
      await assetProcessingQueue.add("process-upload", {
        uploadId: upload.id,
        storagePath: upload.storage?.path,
        filename: upload.metadata?.filename,
        mimeType: upload.metadata?.filetype,
        fileSizeBytes: upload.size,
        userId: req.user.id,
        organizationId: req.user.organizationId,
      });
      return res;
    },
  });
}
```

Upload state machine: `initiated → uploading → processing → complete → failed | cancelled`

**Testing**:
- `Unit: upload with valid video MIME type → accepted, upload record created`
- `Unit: upload with application/pdf MIME type → 415 Unsupported Media Type`
- `Integration (mocked S3): full upload lifecycle → status transitions correctly`
- `Integration (real MinIO): upload 10MB test file → file exists in S3 bucket`
- `Integration (real MinIO): pause and resume upload → file completes successfully`
- `Integration (real MinIO): upload exceeding max size → rejected with 413`
- `Unit: onUploadFinish → BullMQ job enqueued with correct payload`

---

#### 2.2 — FFmpeg Asset Probing & Metadata Extraction

**What**: Process uploaded files with FFmpeg to extract codec, resolution, frame rate, duration, colour space, and audio channel information, then update the asset record with `technical_metadata`.

**Design**:

```typescript
// packages/worker/src/ffmpeg/probe.ts
import ffmpeg from "fluent-ffmpeg";

export interface ProbeResult {
  codec: string;           // h264, h265, av1, prores
  container: string;       // mp4, mov, webm, mkv
  width: number;
  height: number;
  durationMs: number;
  frameRate: number;       // 29.97, 30, 60, etc.
  frameRateMode: "constant" | "variable";
  bitDepth: number;        // 8, 10, 12
  colorSpace: string;      // bt709, bt2020, srgb
  colorRange: "limited" | "full";
  bitrateKbps: number;
  audioCodec: string | null;
  audioChannels: number | null;
  audioSampleRate: number | null;
  audioBitrateKbps: number | null;
  rotation: number;        // 0, 90, 180, 270
  hdrFormat: string | null; // hlg, pq, dolby_vision
}

export async function probeAsset(filePath: string): Promise<ProbeResult> {
  return new Promise((resolve, reject) => {
    ffmpeg.ffprobe(filePath, (err, metadata) => {
      if (err) return reject(err);
      const videoStream = metadata.streams.find((s) => s.codec_type === "video");
      const audioStream = metadata.streams.find((s) => s.codec_type === "audio");
      if (!videoStream && !audioStream) {
        return reject(new Error("No video or audio stream found"));
      }
      resolve({
        codec: videoStream?.codec_name ?? "",
        container: metadata.format.format_name?.split(",")[0] ?? "",
        width: videoStream?.width ?? 0,
        height: videoStream?.height ?? 0,
        durationMs: Math.round((metadata.format.duration ?? 0) * 1000),
        frameRate: parseFrameRate(videoStream?.r_frame_rate),
        frameRateMode: videoStream?.r_frame_rate === videoStream?.avg_frame_rate ? "constant" : "variable",
        bitDepth: videoStream?.bits_per_raw_sample ? parseInt(videoStream.bits_per_raw_sample) : 8,
        colorSpace: videoStream?.color_space ?? "bt709",
        colorRange: videoStream?.color_range === "pc" ? "full" : "limited",
        bitrateKbps: Math.round((metadata.format.bit_rate ?? 0) / 1000),
        audioCodec: audioStream?.codec_name ?? null,
        audioChannels: audioStream?.channels ?? null,
        audioSampleRate: audioStream?.sample_rate ? parseInt(audioStream.sample_rate) : null,
        audioBitrateKbps: audioStream?.bit_rate ? Math.round(parseInt(audioStream.bit_rate) / 1000) : null,
        rotation: parseRotation(videoStream?.tags?.rotate),
        hdrFormat: detectHdr(videoStream),
      });
    });
  });
}
```

**Testing**:
- `Unit: probe H.264 MP4 → correct codec, resolution, duration`
- `Unit: probe H.265 MOV with 10-bit → bitDepth = 10, colorSpace = bt2020`
- `Unit: probe audio-only WAV → width/height = 0, audioCodec = pcm_s16le`
- `Unit: probe rotated mobile video → rotation = 90`
- `Unit: probe file with no streams → error thrown`
- `Fixture: test against committed sample-video-720p.mp4`

---

#### 2.3 — Thumbnail & Proxy Rendition Generation

**What**: Generate thumbnail images and low-resolution proxy renditions for every uploaded video asset, enabling fast timeline scrubbing without downloading full-resolution files.

**Design**:

```typescript
// packages/worker/src/processors/transcode.ts
export interface ThumbnailConfig {
  timestamps: number[];   // seconds into the video
  width: number;          // 320px default
  format: "jpg" | "webp";
}

export interface ProxyConfig {
  width: number;          // 640px
  height: number;         // proportional
  codec: "h264";
  bitrateKbps: number;    // 800
  audioCodec: "aac";
  audioBitrateKbps: number; // 64
}

export async function generateThumbnails(
  inputPath: string,
  outputDir: string,
  config: ThumbnailConfig
): Promise<string[]> {
  // Uses FFmpeg to extract frames at specified timestamps
  // Returns array of S3 paths for generated thumbnails
}

export async function generateProxy(
  inputPath: string,
  outputPath: string,
  config: ProxyConfig
): Promise<{ storagePath: string; fileSizeBytes: number }> {
  // Transcodes to low-res H.264 for timeline preview
  // Returns S3 path and file size
}

// Rendition types and their status lifecycle:
// pending → processing → ready | failed
```

Waveform generation for audio tracks:

```typescript
export async function generateWaveform(
  inputPath: string,
  samplesPerSecond: number  // 10 samples/sec for overview, 100 for zoomed view
): Promise<number[]> {
  // Uses FFmpeg audiowaveform filter to extract amplitude peaks
  // Returns array of normalized float values [0.0 - 1.0]
}
```

**Testing**:
- `Unit: thumbnail generation for 60s video with timestamps [5, 30, 55] → 3 JPG files`
- `Unit: proxy generation → output resolution matches config`
- `Unit: proxy generation → output codec is H.264`
- `Unit: waveform generation → array length matches expected sample count`
- `Integration (real MinIO): generated files stored at correct S3 paths`
- `Integration (real MinIO): rendition record created with status "ready"`

---

#### 2.4 — Asset Library API & UI

**What**: Build the API endpoints and React UI for browsing, searching, filtering, and managing media assets within an organisation.

**Design**:

```typescript
// API endpoints
// GET    /api/assets?type=video&search=interview&page=1&limit=20  → { assets: Asset[], total: number }
// GET    /api/assets/:id                                           → Asset (with renditions)
// PATCH  /api/assets/:id                                           → Asset (rename, update tags)
// DELETE /api/assets/:id                                           → 204 (soft delete)

// Query filters
export interface AssetQueryParams {
  type?: "video" | "audio" | "image";
  search?: string;           // filename search
  tags?: string[];           // AI-detected tag filter
  minDuration?: number;      // milliseconds
  maxDuration?: number;
  sortBy?: "created_at" | "filename" | "duration_ms" | "file_size_bytes";
  sortOrder?: "asc" | "desc";
  page?: number;
  limit?: number;
}
```

React components:

```typescript
// packages/web/src/components/editor/AssetBrowser.tsx
interface AssetBrowserProps {
  organizationId: string;
  onSelect: (asset: Asset) => void;     // for drag-to-timeline
  mode: "browse" | "select";
}

// Displays: grid of thumbnails, search bar, type filter, sort dropdown
// Drag support: HTML5 drag API with asset ID in transfer data
// Upload: tus-js-client upload widget with progress bar
```

**Testing**:
- `Unit: GET /assets with type=video → returns only video assets`
- `Unit: GET /assets with search=interview → fuzzy matches filename`
- `Unit: DELETE /assets/:id → sets is_deleted=true, does not remove from storage`
- `Integration (real DB): upload + probe + list → new asset appears in results`
- `E2E: open asset browser → see uploaded videos with thumbnails`
- `E2E: drag asset from browser → transfer data contains asset ID`
- `E2E: upload video via browser → progress bar updates, asset appears on completion`

---

## Phase 3: Timeline Editor Core

### Purpose

Build the canvas-based timeline editor with multi-track support, clip placement, trimming, and video preview. This is the core editing experience — the heart of the product. After this phase, users can create timelines, drag assets onto tracks, trim clips, rearrange them, and preview the result.

### Tasks

#### 3.1 — Timeline Data Model & State Management

**What**: Implement the client-side timeline state engine that manages tracks, clips, and editing operations with undo/redo support.

**Design**:

```typescript
// packages/web/src/lib/timeline-engine.ts
export interface TimelineState {
  settings: TimelineSettings;
  tracks: Track[];
  durationMs: number;
  playheadMs: number;
  zoomLevel: number;         // pixels per millisecond
  scrollOffsetMs: number;
  selectedClipIds: Set<string>;
  selectedTrackId: string | null;
}

export interface TimelineSettings {
  frameRate: number;          // 24, 25, 30, 60
  width: number;              // 1920
  height: number;             // 1080
  backgroundColor: string;
  audioSampleRate: number;    // 48000
}

export interface Track {
  id: string;
  type: "video" | "audio" | "caption" | "effect";
  name: string;
  index: number;
  state: TrackState;
  clips: Clip[];
}

export interface TrackState {
  muted: boolean;
  locked: boolean;
  visible: boolean;
  volume: number;
  opacity: number;
  solo: boolean;
  heightPx: number;
  color: string;
}

export interface Clip {
  id: string;
  assetId: string | null;
  type: "media" | "title" | "transition" | "gap" | "generated";
  timelineStartMs: number;
  timelineEndMs: number;
  sourceStartMs: number;
  sourceEndMs: number | null;
  properties: ClipProperties;
  effects: ClipEffect[];
  transitionIn: Transition | null;
  transitionOut: Transition | null;
}

export interface ClipProperties {
  speed: number;
  volume: number;
  opacity: number;
  position: { x: number; y: number };
  scale: { x: number; y: number };
  rotation: number;
  crop: { top: number; right: number; bottom: number; left: number };
  flip: { horizontal: boolean; vertical: boolean };
}

export interface ClipEffect {
  type: string;    // color_correct, fade_in, fade_out, blur, chroma_key
  order: number;
  params: Record<string, unknown>;
}

export interface Transition {
  type: string;    // crossfade, dissolve, wipe_left, slide_up
  durationMs: number;
  curve: "linear" | "ease_in" | "ease_out" | "ease_in_out";
}

// Timeline operations (all are undoable)
export type TimelineAction =
  | { type: "ADD_TRACK"; track: Track }
  | { type: "REMOVE_TRACK"; trackId: string }
  | { type: "REORDER_TRACK"; trackId: string; newIndex: number }
  | { type: "ADD_CLIP"; trackId: string; clip: Clip }
  | { type: "REMOVE_CLIP"; clipId: string }
  | { type: "MOVE_CLIP"; clipId: string; newTrackId: string; newStartMs: number }
  | { type: "TRIM_CLIP"; clipId: string; edge: "start" | "end"; newMs: number }
  | { type: "SPLIT_CLIP"; clipId: string; atMs: number }
  | { type: "UPDATE_CLIP_PROPERTIES"; clipId: string; properties: Partial<ClipProperties> }
  | { type: "ADD_EFFECT"; clipId: string; effect: ClipEffect }
  | { type: "REMOVE_EFFECT"; clipId: string; effectIndex: number }
  | { type: "SET_TRANSITION"; clipId: string; edge: "in" | "out"; transition: Transition | null }
  | { type: "UPDATE_TRACK_STATE"; trackId: string; state: Partial<TrackState> };

// Undo/redo stack using immer patches
export function createTimelineStore(initial: TimelineState): TimelineStore;
```

The timeline store uses Zustand with immer middleware for immutable state updates. Each action generates inverse patches stored on an undo stack (max 200 operations).

**Testing**:
- `Unit: ADD_CLIP → clip appears in correct track, timeline duration recalculated`
- `Unit: MOVE_CLIP to different track → clip removed from source, added to destination`
- `Unit: TRIM_CLIP start edge → sourceStartMs adjusted, timelineStartMs adjusted`
- `Unit: SPLIT_CLIP at 5000ms → two clips, first ends at 5000, second starts at 5000`
- `Unit: undo after ADD_CLIP → clip removed`
- `Unit: redo after undo → clip restored`
- `Unit: 201 operations → oldest undo entry dropped (max 200)`
- `Unit: MOVE_CLIP to overlapping position → clips shifted to make room (ripple edit)`

---

#### 3.2 — Canvas-Based Timeline Renderer

**What**: Render the timeline UI using HTML5 Canvas for track headers and clip blocks, with interactive handles for trimming, moving, and selecting.

**Design**:

```typescript
// packages/web/src/components/editor/Timeline.tsx
interface TimelineProps {
  store: TimelineStore;
  assets: Map<string, Asset>;    // asset metadata for thumbnail display
}

// Rendering layers (drawn bottom to top):
// 1. Track backgrounds (alternating colors)
// 2. Clip blocks (coloured rectangles with asset thumbnails)
// 3. Transition overlaps (diagonal hatching)
// 4. Waveforms (for audio clips)
// 5. Selection highlights
// 6. Trim handles (on hover)
// 7. Playhead (vertical red line)
// 8. Time ruler (top bar with timecode labels)

// Interaction handlers:
// - Click clip → select
// - Shift+click → multi-select
// - Drag clip body → move (within track or cross-track)
// - Drag trim handle → trim start/end
// - Double-click clip → open property panel
// - Right-click → context menu (split, delete, duplicate, add effect)
// - Scroll wheel → horizontal scroll
// - Ctrl+scroll → zoom in/out
// - Space → play/pause

// Keyboard shortcuts:
// Ctrl+Z → undo
// Ctrl+Shift+Z → redo
// Delete/Backspace → delete selected clips
// S → split at playhead
// C → cut (copy + delete)
// V → paste
// M → add marker

// Performance: requestAnimationFrame loop renders at 60fps
// Only redraws dirty regions when state changes
// Uses OffscreenCanvas for thumbnail rendering
```

Time ruler format: `HH:MM:SS:FF` (hours, minutes, seconds, frames) following SMPTE timecode conventions.

**Testing**:
- `Unit: timeline with 3 tracks renders 3 track backgrounds`
- `Unit: clip at timeline_start_ms=5000 with zoom=0.1 renders at x=500px`
- `Unit: trimming clip start handle → TRIM_CLIP action dispatched`
- `Unit: moving clip across tracks → MOVE_CLIP action dispatched with new trackId`
- `Unit: split at playhead → SPLIT_CLIP action dispatched at correct millisecond`
- `E2E: drag asset from asset browser to timeline → clip appears at drop position`
- `E2E: trim clip → clip visually shorter, preview updates`
- `E2E: Ctrl+Z → visual state reverts`
- `Unit: zoom in → more detail visible, clip width increases`
- `Unit: 1000 clips on timeline → render completes within 16ms (60fps budget)`

---

#### 3.3 — Video Preview Player

**What**: Build the preview player that plays back the timeline composition in real-time using proxy renditions, with frame-accurate seeking tied to the playhead.

**Design**:

```typescript
// packages/web/src/components/editor/PreviewPlayer.tsx
interface PreviewPlayerProps {
  store: TimelineStore;
  assets: Map<string, Asset>;
}

// Preview architecture:
// - Canvas element renders the composed frame
// - WebCodecs API decodes individual frames for precise seeking
// - hls.js streams proxy renditions for smooth playback
// - Multiple video elements in a hidden pool for active clips
// - Audio context mixes audio tracks with per-track volume

// Playback states:
// stopped → playing → paused → stopped

export interface PlaybackController {
  play(): void;
  pause(): void;
  stop(): void;
  seekTo(ms: number): void;
  setPlaybackRate(rate: number): void;    // 0.25x to 4x
  getCurrentTimeMs(): number;
  isPlaying(): boolean;
}

// Frame composition:
// 1. Determine which clips are active at current playhead position
// 2. For each active video clip: decode frame at (playhead - clip.timelineStartMs + clip.sourceStartMs)
// 3. Apply clip effects (brightness, contrast, opacity)
// 4. Composite layers using canvas drawImage with globalAlpha
// 5. Apply transitions between overlapping clips
```

Seeking snaps to the nearest frame boundary based on the timeline's frame rate (e.g., at 30fps, snap to nearest 33.33ms boundary).

**Testing**:
- `Unit: play → playhead advances at real-time rate`
- `Unit: pause → playhead stops, getCurrentTimeMs returns stable value`
- `Unit: seekTo(5000) → playhead jumps to 5000ms, preview shows correct frame`
- `Unit: two overlapping clips at playhead → both rendered with correct opacity`
- `Unit: muted track → audio not mixed for that track`
- `Unit: playback rate 2x → playhead advances at double speed`
- `E2E: press Space → video plays in preview, clips render in sequence`
- `E2E: drag playhead → preview updates in real-time (scrubbing)`

---

#### 3.4 — Property Panel & Basic Effects

**What**: Build the property panel sidebar that displays and edits clip properties (speed, volume, opacity, position, scale, rotation) and applies basic effects (fade in/out, colour correction).

**Design**:

```typescript
// packages/web/src/components/editor/PropertyPanel.tsx
interface PropertyPanelProps {
  store: TimelineStore;
  selectedClip: Clip | null;
}

// Panel sections (shown when a clip is selected):
// 1. Transform: position X/Y, scale X/Y, rotation, crop
// 2. Timing: speed (0.1x - 4x), playback direction
// 3. Audio: volume slider (0-200%), fade in/out duration
// 4. Video: opacity slider (0-100%), blend mode
// 5. Effects: list of applied effects with parameter controls
// 6. Colour correction: brightness, contrast, saturation, temperature, tint

// Available effects:
export const AVAILABLE_EFFECTS = [
  { type: "fade_in", params: { durationMs: 500, curve: "ease_in_out" } },
  { type: "fade_out", params: { durationMs: 500, curve: "ease_in_out" } },
  { type: "color_correct", params: { brightness: 0, contrast: 1, saturation: 1, temperature: 0, tint: 0 } },
  { type: "blur", params: { radius: 5, type: "gaussian" } },
  { type: "crop", params: { top: 0, right: 0, bottom: 0, left: 0 } },
] as const;
```

**Testing**:
- `Unit: change speed to 2x → clip timeline_end_ms halved`
- `Unit: change opacity to 50% → UPDATE_CLIP_PROPERTIES dispatched with opacity: 0.5`
- `Unit: add fade_in effect → effects array gains entry with correct defaults`
- `Unit: adjust colour correction brightness → effect params updated`
- `Unit: remove effect → effects array shrinks by one`
- `E2E: select clip → property panel shows current values`
- `E2E: change volume slider → audio preview updates`

---

#### 3.5 — Timeline Persistence (Save/Load)

**What**: Persist timeline state to the database and load it when the editor opens, including auto-save with debouncing.

**Design**:

```typescript
// API endpoints
// GET    /api/timelines/:id            → Timeline (with tracks, clips from DB)
// PUT    /api/timelines/:id            → Timeline (full save)
// PATCH  /api/timelines/:id/autosave   → 204 (debounced partial save)
// GET    /api/projects/:id/timelines   → Timeline[] (list for project)
// POST   /api/projects/:id/timelines   → Timeline (create new)

// Auto-save strategy:
// 1. After any user action, start a 2-second debounce timer
// 2. After debounce, diff current state against last saved state
// 3. Send only changed tracks/clips to PATCH endpoint
// 4. Full save (PUT) triggered manually (Ctrl+S) or every 5 minutes
// 5. Version number incremented on every full save
```

**Testing**:
- `Unit: full save serialises TimelineState → valid DB records`
- `Unit: load from DB → TimelineState matches what was saved`
- `Integration (real DB): save timeline with 3 tracks, 10 clips → all persisted`
- `Integration (real DB): load timeline → all tracks, clips, effects restored`
- `Unit: auto-save debounce → rapid actions produce single save call`
- `E2E: edit timeline, refresh browser → edits preserved`

---

## Phase 4: Transitions, Multi-Format Export & Basic Rendering

### Purpose

Add visual transitions between clips and enable exporting the edited timeline as rendered video files in multiple formats (MP4/H.264, WebM/VP9, MOV). After this phase, users can produce finished video files from their edits.

### Tasks

#### 4.1 — Transition System

**What**: Implement the transition engine supporting crossfade, dissolve, wipe, and slide transitions between adjacent clips.

**Design**:

```typescript
// packages/shared/src/types/timeline.ts
export const TRANSITION_TYPES = {
  crossfade: { minDurationMs: 100, maxDurationMs: 5000, defaultMs: 500 },
  dissolve:  { minDurationMs: 100, maxDurationMs: 5000, defaultMs: 1000 },
  wipe_left: { minDurationMs: 200, maxDurationMs: 3000, defaultMs: 500 },
  wipe_right: { minDurationMs: 200, maxDurationMs: 3000, defaultMs: 500 },
  slide_up:  { minDurationMs: 200, maxDurationMs: 3000, defaultMs: 500 },
  slide_down: { minDurationMs: 200, maxDurationMs: 3000, defaultMs: 500 },
  fade_to_black: { minDurationMs: 100, maxDurationMs: 3000, defaultMs: 500 },
} as const;

// FFmpeg filter graph for rendering transitions
export function buildTransitionFilter(
  transition: Transition,
  clip1Duration: number,
  clip2Duration: number
): string {
  // Returns FFmpeg filter_complex string
  // e.g., "[0:v][1:v]xfade=transition=fade:duration=0.5:offset=29.5[outv]"
}
```

**Testing**:
- `Unit: crossfade between two clips → FFmpeg xfade filter with correct offset and duration`
- `Unit: transition duration exceeding clip length → clamped to shorter clip`
- `Unit: drag transition handle in editor → duration updates visually`
- `E2E: add crossfade between clips → preview shows blended frames`
- `Fixture: render 2-clip timeline with dissolve → output video smooth transition`

---

#### 4.2 — Server-Side Video Rendering

**What**: Build the rendering pipeline that composes a timeline into a finished video file using FFmpeg, with progress tracking via WebSocket.

**Design**:

```typescript
// packages/worker/src/processors/render.ts
export interface RenderJobInput {
  timelineId: string;
  outputFormat: "mp4" | "webm" | "mov";
  outputConfig: {
    codec: "h264" | "vp9" | "prores";
    width: number;
    height: number;
    frameRate: number;
    bitrateKbps: number;
    audioCodec: "aac" | "opus" | "pcm";
    audioBitrateKbps: number;
  };
  aspectRatio: "16:9" | "9:16" | "1:1" | "4:5";
  burnCaptions: boolean;
  captionLanguage?: string;
}

export interface RenderProgress {
  timelineId: string;
  phase: "preparing" | "downloading_assets" | "rendering" | "uploading" | "complete" | "failed";
  percent: number;        // 0-100
  currentFrameMs: number;
  totalDurationMs: number;
  estimatedTimeRemainingS: number;
}

// Render pipeline:
// 1. Download all referenced assets from S3 to local temp directory
// 2. Build FFmpeg filter_complex graph from timeline state
// 3. Execute FFmpeg with progress pipe (parsed for percent)
// 4. Upload rendered output to S3
// 5. Create rendition record
// 6. Report progress via BullMQ job progress → WebSocket broadcast
```

**Testing**:
- `Unit: single-clip timeline → FFmpeg command with correct input/output codec`
- `Unit: multi-track timeline → filter_complex with overlay filters`
- `Unit: timeline with transitions → xfade filters in correct order`
- `Unit: 9:16 aspect ratio → output resolution 1080x1920`
- `Integration (real FFmpeg): render 2-clip MP4 → valid video file`
- `Integration (real FFmpeg): render with burned captions → subtitles visible`
- `Unit: progress callback fires at regular intervals during render`
- `E2E: click "Export" → progress bar updates, download link appears on completion`

---

#### 4.3 — Export Dialog & Download

**What**: Build the export UI with format selection, quality presets, and progress tracking.

**Design**:

```typescript
// Export presets
export const EXPORT_PRESETS = {
  youtube_1080p: { codec: "h264", width: 1920, height: 1080, bitrateKbps: 8000, audioCodec: "aac", audioBitrateKbps: 192 },
  youtube_4k:    { codec: "h264", width: 3840, height: 2160, bitrateKbps: 35000, audioCodec: "aac", audioBitrateKbps: 320 },
  tiktok_9_16:   { codec: "h264", width: 1080, height: 1920, bitrateKbps: 4000, audioCodec: "aac", audioBitrateKbps: 128 },
  instagram_1_1: { codec: "h264", width: 1080, height: 1080, bitrateKbps: 4000, audioCodec: "aac", audioBitrateKbps: 128 },
  web_720p:      { codec: "vp9",  width: 1280, height: 720,  bitrateKbps: 2500, audioCodec: "opus", audioBitrateKbps: 128 },
  broadcast_prores: { codec: "prores", width: 1920, height: 1080, bitrateKbps: 100000, audioCodec: "pcm", audioBitrateKbps: 1536 },
} as const;

// API endpoints
// POST   /api/timelines/:id/render   → { jobId: string }
// GET    /api/render-jobs/:id        → RenderJob (with progress)
// GET    /api/render-jobs/:id/download → redirect to presigned S3 URL
```

**Testing**:
- `Unit: preset selection → correct codec/resolution/bitrate applied`
- `Unit: custom settings override preset defaults`
- `E2E: select "YouTube 1080p" preset → export starts, progress shown, download available`
- `E2E: select "TikTok 9:16" → output aspect ratio is vertical`

---

## Phase 5: AI Captioning & Transcription

### Purpose

Integrate AI-powered speech-to-text transcription (Whisper), auto-caption generation in 70+ languages, caption editing, and export to WebVTT/SRT/EBU-TT formats. This is the first AI-augmented feature and a table-stakes requirement per the feature survey. Captions satisfy WCAG 2.2 SC 1.2.2 accessibility requirements.

### Tasks

#### 5.1 — Whisper Transcription Pipeline

**What**: Build the transcription worker that processes video/audio assets through OpenAI Whisper API (cloud) or whisper.cpp (self-hosted) to produce word-level timestamped transcripts.

**Design**:

```typescript
// packages/worker/src/processors/caption.ts
export interface TranscriptionInput {
  assetId: string;
  language?: string;       // BCP 47 tag, or null for auto-detect
  engine: "whisper_api" | "whisper_local";
  enableDiarisation: boolean;
}

export interface TranscriptionResult {
  language: string;
  confidence: number;
  text: string;
  words: WordTimestamp[];
  segments: Segment[];
  speakers: string[];      // if diarisation enabled
}

export interface WordTimestamp {
  word: string;
  startMs: number;
  endMs: number;
  confidence: number;
  speaker?: string;
}

export interface Segment {
  index: number;
  startMs: number;
  endMs: number;
  text: string;
  speaker?: string;
  confidence: number;
}

// Pipeline:
// 1. Download asset audio track from S3 (extract with FFmpeg if video)
// 2. Convert to 16kHz mono WAV (Whisper input format)
// 3. Send to Whisper API or process locally with whisper.cpp
// 4. If diarisation enabled: run pyannote.audio via Python sidecar
// 5. Merge diarisation labels with word timestamps
// 6. Store result in captions table as draft
```

**Testing**:
- `Unit: audio extraction from video → 16kHz mono WAV output`
- `Integration (mocked Whisper): 30s audio → TranscriptionResult with word timestamps`
- `Unit: segment grouping → sentences split at natural boundaries (< 3s per cue)`
- `Unit: auto-detect language → correct BCP 47 tag returned`
- `Integration (real Whisper API): sample-audio.wav → recognisable transcript`
- `Unit: diarisation merge → speaker labels assigned to correct word ranges`

---

#### 5.2 — Caption Editor UI

**What**: Build an interactive caption editor that displays cues synced to the timeline, supports text editing, timing adjustment, and speaker labelling.

**Design**:

```typescript
// packages/web/src/components/editor/CaptionEditor.tsx
interface CaptionEditorProps {
  captions: Caption;
  store: TimelineStore;
  onCueUpdate: (cueIndex: number, updates: Partial<CaptionCue>) => void;
}

// UI layout:
// Left panel: scrollable cue list with text, speaker, start/end times
// Right panel: timeline-synced waveform with cue markers
// Bottom: caption style controls (font, size, position, colour)

// Editing capabilities:
// - Click cue → seek preview player to cue start time
// - Edit cue text inline
// - Drag cue boundaries to adjust timing
// - Merge two adjacent cues
// - Split a cue at cursor position
// - Assign/change speaker label
// - Bulk edit: search and replace across all cues
// - Mark cue as reviewed/approved

export interface CaptionCue {
  index: number;
  startMs: number;
  endMs: number;
  text: string;
  speaker: string | null;
  confidence: number;
  style: CaptionStyle;
}

export interface CaptionStyle {
  align: "left" | "center" | "right";
  position: "top" | "middle" | "bottom";
  fontSize: string;
  fontFamily: string;
  color: string;
  backgroundColor: string;
  opacity: number;
}
```

**Testing**:
- `Unit: click cue → playhead seeks to cue startMs`
- `Unit: edit cue text → onCueUpdate called with new text`
- `Unit: drag cue boundary → startMs/endMs updated`
- `Unit: merge adjacent cues → single cue with combined text`
- `Unit: split cue at word boundary → two cues with correct timing`
- `E2E: generate captions → cue list appears, editable`
- `E2E: edit cue text → changes persist after save`

---

#### 5.3 — Caption Export (WebVTT, SRT, EBU-TT)

**What**: Export captions to WebVTT (W3C standard), SRT, and EBU-TT formats for accessibility compliance.

**Design**:

```typescript
// packages/shared/src/utils/caption-export.ts
export function exportWebVTT(cues: CaptionCue[], metadata?: WebVTTMetadata): string {
  // W3C WebVTT format
  // WEBVTT
  //
  // 1
  // 00:00:01.000 --> 00:00:03.500
  // Welcome to today's episode
}

export function exportSRT(cues: CaptionCue[]): string {
  // SubRip format
  // 1
  // 00:00:01,000 --> 00:00:03,500
  // Welcome to today's episode
}

export function exportEBUTT(cues: CaptionCue[], language: string): string {
  // EBU-TT-D XML format for broadcast compliance
}

// API endpoint
// GET /api/captions/:id/export?format=webvtt → WebVTT file download
// GET /api/captions/:id/export?format=srt    → SRT file download
// GET /api/captions/:id/export?format=ebu_tt → EBU-TT XML download
```

**Testing**:
- `Unit: WebVTT export → valid WebVTT with correct timecodes`
- `Unit: SRT export → comma-separated milliseconds (SRT convention)`
- `Unit: EBU-TT export → valid XML with correct namespace`
- `Unit: cue with styling → WebVTT position/alignment cue settings emitted`
- `Fixture: round-trip WebVTT export → import → export produces identical output`
- `Unit: empty cues array → valid WebVTT with header only`

---

## Phase 6: AI Highlight Detection & Vertical Reframing

### Purpose

Add the first differentiating AI features: automatic highlight detection that identifies high-impact moments in long-form video, and automatic vertical reframing that produces 9:16 clips for TikTok/Reels/Shorts from 16:9 source material. These are key competitive advantages identified in the research.

### Tasks

#### 6.1 — AI Highlight Detection

**What**: Analyse video content to identify high-impact, shareable moments based on audio energy, speech cadence, facial expressions, and semantic content.

**Design**:

```typescript
// packages/worker/src/processors/highlight.ts
export interface HighlightDetectionInput {
  assetId: string;
  minDurationS: number;       // default: 15
  maxDurationS: number;       // default: 60
  maxClips: number;           // default: 10
  targetPlatforms: Platform[];
}

export interface DetectedHighlight {
  startMs: number;
  endMs: number;
  score: number;                // 0.0 - 1.0
  label: string;                // AI-generated label
  reason: string;               // Why this was selected
  suggestedAspectRatios: string[];
  thumbnailUrl: string;
}

// Detection pipeline:
// 1. Extract audio waveform peaks (energy analysis)
// 2. Get transcript with word-level timestamps (reuse Whisper output)
// 3. Send transcript segments to Claude API for semantic analysis:
//    - Identify quotable statements, emotional peaks, surprising revelations
//    - Score each segment for viral potential
// 4. Correlate audio energy peaks with semantic scores
// 5. Find optimal clip boundaries (start at sentence boundaries, end at pauses)
// 6. Generate thumbnail for each highlight
// 7. Store results in ai_jobs output JSONB

// Claude API prompt structure:
const HIGHLIGHT_SYSTEM_PROMPT = `You are a video editor analysing a transcript to identify
the most impactful, shareable moments. For each segment, assess:
- Emotional intensity (humour, surprise, inspiration)
- Quotability (standalone value without context)
- Visual potential (implied action or reaction)
Return a JSON array of scored segments.`;
```

**Testing**:
- `Unit: 60-minute transcript → 5-10 highlights returned within constraints`
- `Unit: all highlights within minDuration/maxDuration bounds`
- `Unit: highlights do not overlap`
- `Unit: highlight boundaries align with sentence boundaries`
- `Integration (mocked Claude): transcript input → scored highlights with labels`
- `E2E: click "Detect Highlights" → progress bar, results shown as timeline markers`
- `E2E: click highlight marker → preview seeks to highlight start`

---

#### 6.2 — Automatic Vertical Reframing

**What**: Automatically reframe 16:9 video to 9:16, 1:1, and 4:5 aspect ratios using face detection and motion tracking to keep subjects centred.

**Design**:

```typescript
// packages/worker/src/processors/reframe.ts
export interface ReframeInput {
  assetId: string;
  targetAspectRatio: "9:16" | "1:1" | "4:5";
  strategy: "face_tracking" | "center_crop" | "rule_of_thirds";
}

export interface ReframeResult {
  renditionId: string;
  cropKeyframes: CropKeyframe[];
}

export interface CropKeyframe {
  timeMs: number;
  cropX: number;          // left edge of crop rectangle
  cropY: number;          // top edge
  cropWidth: number;
  cropHeight: number;
}

// Pipeline:
// 1. Run face detection on sampled frames (every 500ms)
// 2. Track primary face position across frames
// 3. Generate smooth crop pan path (interpolate between keyframes)
// 4. Apply crop using FFmpeg crop + scale filters
// 5. Smooth camera movement using easing curves (avoid jerky pans)

// FFmpeg command pattern:
// ffmpeg -i input.mp4 -vf "crop=w:h:x:y,scale=1080:1920" output.mp4
// With dynamic crop values per frame via sendcmd filter
```

**Testing**:
- `Unit: 1920x1080 → 9:16 reframe → output 1080x1920`
- `Unit: single centred face → crop centred on face`
- `Unit: face moves left to right → crop pans smoothly`
- `Unit: no faces detected → fallback to centre crop`
- `Unit: crop keyframes interpolated → no jumps between frames`
- `Integration (real FFmpeg): reframe sample video → output plays correctly`
- `E2E: select asset → "Reframe for TikTok" → new rendition generated`

---

#### 6.3 — Filler Word & Silence Removal

**What**: Detect and optionally remove filler words (um, uh, like, you know) and long silences from audio tracks.

**Design**:

```typescript
// packages/worker/src/processors/filler-removal.ts
export interface FillerDetectionInput {
  assetId: string;
  fillerWords: string[];         // default: ["um", "uh", "er", "like", "you know", "basically", "actually"]
  silenceThresholdDb: number;    // default: -40
  minSilenceDurationMs: number;  // default: 1000
}

export interface FillerDetectionResult {
  fillerWords: FillerInstance[];
  silences: SilenceInstance[];
  totalFillerDurationMs: number;
  totalSilenceDurationMs: number;
  cleanedDurationMs: number;
}

export interface FillerInstance {
  word: string;
  startMs: number;
  endMs: number;
  confidence: number;
}

// Detection uses transcript word timestamps from Whisper
// Removal creates a new timeline with filler segments marked as gaps
// User can review and accept/reject each removal before applying
```

**Testing**:
- `Unit: transcript with "um" at 5.2s → FillerInstance at startMs 5200`
- `Unit: 2-second silence at -50dB → SilenceInstance detected`
- `Unit: silence shorter than threshold → not detected`
- `Unit: removal applied → timeline clips split around filler, gaps closed`
- `E2E: run filler detection → highlighted segments shown on timeline`
- `E2E: accept removal → audio plays without fillers`

---

## Phase 7: Multi-Platform Publishing

### Purpose

Connect to YouTube, TikTok, Instagram, and LinkedIn for direct video publishing with platform-specific metadata, scheduled posting, and analytics fetching. This completes the "ingest to distribution" pipeline that defines the product.

### Tasks

#### 7.1 — OAuth Platform Connections

**What**: Implement OAuth 2.0 flows (RFC 6749) for connecting YouTube, TikTok, Instagram, and LinkedIn accounts, with secure token storage and refresh.

**Design**:

```typescript
// packages/api/src/services/publishing.service.ts
export interface PlatformConnector {
  platform: Platform;
  getAuthUrl(state: string): string;
  exchangeCode(code: string): Promise<PlatformTokens>;
  refreshToken(refreshToken: string): Promise<PlatformTokens>;
  getUserInfo(accessToken: string): Promise<PlatformUserInfo>;
}

export interface PlatformTokens {
  accessToken: string;
  refreshToken: string;
  expiresAt: Date;
  scope: string[];
}

// Supported platforms and their OAuth scopes:
// YouTube:   youtube.upload, youtube.readonly
// TikTok:    user.info.basic, video.upload, video.publish
// Instagram: instagram_basic, instagram_content_publish
// LinkedIn:  w_member_social

// Token storage: encrypted with AES-256-GCM before writing to platform_connections.credentials JSONB
// Token refresh: automatic refresh when token expires within 5 minutes of an API call

// API endpoints
// GET  /api/publishing/platforms                → list connected platforms
// POST /api/publishing/connect/:platform        → redirect to OAuth provider
// GET  /api/publishing/callback/:platform       → handle OAuth callback, store tokens
// DELETE /api/publishing/platforms/:id           → disconnect platform
```

**Testing**:
- `Unit: YouTube auth URL contains correct client_id and scopes`
- `Unit: OAuth callback with valid code → tokens stored encrypted`
- `Unit: expired token → automatic refresh before API call`
- `Unit: token refresh failure → platform marked inactive, user notified`
- `Integration (mocked OAuth): full connect flow → platform_connections record created`
- `E2E: click "Connect YouTube" → OAuth popup → return to app with connected status`

---

#### 7.2 — Platform-Specific Publishing

**What**: Upload rendered videos to each platform with correct metadata schemas, handling per-platform requirements (title length limits, thumbnail specs, privacy settings).

**Design**:

```typescript
// packages/worker/src/processors/publish.ts
export interface PublishInput {
  publicationId: string;
  platform: Platform;
  renditionId: string;
  metadata: PlatformMetadata;
}

// Per-platform metadata shapes (stored in publications.metadata JSONB):
export interface YouTubeMetadata {
  title: string;              // max 100 chars
  description: string;        // max 5000 chars
  tags: string[];             // max 500 chars total
  categoryId: string;         // YouTube category ID
  privacyStatus: "public" | "unlisted" | "private";
  madeForKids: boolean;
  defaultLanguage: string;
  thumbnailPath?: string;
  playlistIds?: string[];
}

export interface TikTokMetadata {
  title: string;              // max 150 chars
  privacyLevel: "PUBLIC_TO_EVERYONE" | "MUTUAL_FOLLOW_FRIENDS" | "SELF_ONLY";
  disableDuet: boolean;
  disableStitch: boolean;
  disableComment: boolean;
  brandContentToggle: boolean;
}

export interface InstagramMetadata {
  caption: string;            // max 2200 chars
  shareToFeed: boolean;
  coverTimestampMs?: number;
  locationId?: string;
}

// Publishing pipeline:
// 1. Download rendered video from S3
// 2. Validate metadata against platform constraints
// 3. Upload video via platform API (resumable where supported)
// 4. Set metadata (title, description, tags)
// 5. Upload thumbnail if provided (YouTube)
// 6. Set privacy/scheduling
// 7. Store platform_video_id and platform_url in publications.platform_response
// 8. Update publication status to "published"

// Uses YouTube Data API v3, TikTok Content Posting API, Instagram Graph API, LinkedIn UGC API
```

**Testing**:
- `Unit: YouTube title exceeding 100 chars → truncated with ellipsis`
- `Unit: TikTok metadata validation → rejects invalid privacyLevel`
- `Integration (mocked YouTube API): upload + metadata → platform_video_id returned`
- `Integration (mocked TikTok API): upload flow → video posted`
- `Unit: publishing failure → status set to "failed", errorDetails populated`
- `Unit: scheduled publishing → status set to "scheduled", job delayed`
- `E2E: select platform + fill metadata → click Publish → progress shown, URL returned`

---

#### 7.3 — Scheduled Publishing & Analytics

**What**: Implement scheduled posting with cron-based job scheduling and periodic analytics fetching from each platform's API.

**Design**:

```typescript
// Scheduling: BullMQ delayed jobs
// When user sets scheduledAt, create a delayed BullMQ job that fires at that time
// Job executes the publish pipeline from 7.2

// Analytics fetching: BullMQ repeatable job
// Runs every 6 hours for published videos younger than 30 days
// Fetches views, likes, comments, shares from each platform API
// Updates publications.analytics JSONB

export interface AnalyticsSnapshot {
  lastFetched: string;
  views: number;
  likes: number;
  comments: number;
  shares: number;
  saves: number;
  avgViewDurationS: number;
  clickThroughRate: number;
  audienceRetention: number[];   // % retained at each decile
}

// API endpoints
// GET  /api/publications                    → list with latest analytics
// GET  /api/publications/:id/analytics      → full analytics history
// PATCH /api/publications/:id/schedule      → update scheduled time
// DELETE /api/publications/:id              → cancel scheduled publish
```

**Testing**:
- `Unit: schedule for future time → BullMQ delayed job created with correct delay`
- `Unit: cancel scheduled publish → delayed job removed`
- `Unit: analytics fetch → publications.analytics updated with new data`
- `Integration (mocked APIs): analytics fetch for 3 platforms → all updated`
- `E2E: schedule publish for tomorrow → shows "Scheduled" badge`
- `E2E: publishing dashboard → shows view/like/comment counts per video`

---

## Phase 8: Real-Time Collaboration

### Purpose

Enable multiple editors to work on the same timeline simultaneously with presence awareness, conflict-free editing, and threaded comments. This uses Yjs CRDTs over WebSocket, following the patterns proven by Figma and Google Docs.

### Tasks

#### 8.1 — Yjs CRDT Integration for Timeline State

**What**: Integrate Yjs as the collaboration layer, syncing timeline state across connected editors with automatic conflict resolution.

**Design**:

```typescript
// packages/web/src/hooks/useCollaboration.ts
import * as Y from "yjs";
import { HocuspocusProvider } from "@hocuspocus/provider";

export function useCollaboration(timelineId: string, userId: string) {
  const ydoc = new Y.Doc();
  const provider = new HocuspocusProvider({
    url: `ws://localhost:4000/collaboration`,
    name: `timeline:${timelineId}`,
    document: ydoc,
    token: getAuthToken(),
  });

  // Yjs shared types mapping:
  // Y.Map("settings")  → TimelineSettings
  // Y.Array("tracks")  → Track[]
  //   Each track is a Y.Map with Y.Array("clips") for its clips
  // Y.Map("awareness")  → presence cursors, selections

  const awareness = provider.awareness;
  awareness.setLocalStateField("user", {
    id: userId,
    name: displayName,
    color: userColor,
    cursor: null,
    selectedClipIds: [],
  });

  return { ydoc, provider, awareness };
}
```

Server-side HocusPocus configuration:

```typescript
// packages/api/src/websocket/collaboration.ts
import { Server as HocuspocusServer } from "@hocuspocus/server";
import { Database as HocuspocusDB } from "@hocuspocus/extension-database";

const hocuspocus = HocuspocusServer.configure({
  extensions: [
    new HocuspocusDB({
      fetch: async ({ documentName }) => {
        // Load timeline state from PostgreSQL
        const timelineId = documentName.split(":")[1];
        return loadTimelineAsYDoc(timelineId);
      },
      store: async ({ documentName, state }) => {
        // Persist Yjs state to PostgreSQL
        const timelineId = documentName.split(":")[1];
        await saveYDocToTimeline(timelineId, state);
      },
    }),
  ],
  onAuthenticate: async ({ token }) => {
    // Verify JWT token
    return verifyToken(token);
  },
});
```

**Testing**:
- `Unit: two editors add clips simultaneously → both clips appear, no conflict`
- `Unit: two editors move same clip → last write wins via CRDT merge`
- `Unit: editor disconnects and reconnects → state syncs correctly`
- `Unit: awareness update → other editors see cursor position`
- `Integration: Yjs state round-trips through PostgreSQL correctly`
- `E2E: open timeline in two browser tabs → edits sync in real time`
- `E2E: see other editor's cursor and selection highlight`

---

#### 8.2 — Comments & Review Sessions

**What**: Implement threaded comments anchored to timeline positions and shareable review links for external stakeholders.

**Design**:

```typescript
// API endpoints
// POST   /api/projects/:id/comments         → Comment
// GET    /api/projects/:id/comments         → Comment[] (threaded)
// PATCH  /api/comments/:id                   → Comment (edit, resolve)
// DELETE /api/comments/:id                   → 204

// POST   /api/timelines/:id/review-sessions  → { shareToken, shareUrl }
// GET    /api/review/:shareToken             → timeline read-only view + comments

export interface CreateCommentInput {
  body: string;
  timelineId?: string;
  clipId?: string;
  timestampMs?: number;           // where on the timeline the comment refers to
  parentId?: string;              // for threaded replies
  annotations?: Annotation[];     // visual annotations (circles, arrows)
}

export interface Annotation {
  type: "circle" | "arrow" | "rectangle" | "freehand";
  x: number;
  y: number;
  width?: number;
  height?: number;
  color: string;
  points?: { x: number; y: number }[];
}

// Review session share links expire after 7 days by default
// Optional password protection
// Read-only: reviewer can only add comments, not edit timeline
```

**Testing**:
- `Unit: create comment with timestampMs → comment anchored to timeline position`
- `Unit: reply to comment → threaded under parent`
- `Unit: resolve comment → isResolved set to true`
- `Unit: create review session → unique share token generated`
- `Unit: access review link → read-only timeline with comment ability`
- `Unit: expired review link → 410 Gone`
- `E2E: click on timeline → comment dialog opens at that timestamp`
- `E2E: share review link → external user sees timeline and can comment`

---

## Phase 9: AI B-Roll Suggestions & Scene Detection

### Purpose

Add intelligent content enhancement features: AI-powered B-roll suggestions that recommend stock footage at topic transitions, and automatic scene detection that segments videos into logical scenes for easier editing. These are differentiating features identified in the competitive analysis.

### Tasks

#### 9.1 — Scene Detection

**What**: Automatically detect scene boundaries in video based on visual changes, audio transitions, and topic shifts.

**Design**:

```typescript
// packages/worker/src/processors/scene-detect.ts
export interface SceneDetectionInput {
  assetId: string;
  sensitivity: "low" | "medium" | "high";
  method: "visual" | "audio" | "combined";
}

export interface DetectedScene {
  index: number;
  startMs: number;
  endMs: number;
  thumbnailUrl: string;
  description: string;       // AI-generated scene description
  tags: string[];            // AI-generated tags (e.g., "interview", "b-roll", "title_card")
  confidence: number;
}

// Detection pipeline:
// 1. Extract frames at 2fps and compute perceptual hash for each
// 2. Detect visual discontinuities (hash distance > threshold)
// 3. Cross-reference with audio silence points
// 4. Send scene thumbnails + transcript segments to Claude for description/tagging
// 5. Store results in ai_jobs.output

// FFmpeg scene detection:
// ffmpeg -i input.mp4 -vf "select='gt(scene,0.3)',showinfo" -vsync vfr frames/%04d.jpg
```

**Testing**:
- `Unit: video with 5 clear scene changes → 5-6 scenes detected`
- `Unit: sensitivity=low → fewer, more distinct scene boundaries`
- `Unit: sensitivity=high → more granular scene splitting`
- `Unit: each scene has a thumbnail and description`
- `Integration (real FFmpeg): scene detection on sample video → valid boundaries`
- `E2E: run scene detection → scene markers appear on timeline`
- `E2E: click scene → preview seeks to scene start`

---

#### 9.2 — AI B-Roll Suggestions

**What**: Analyse transcript content and suggest relevant stock footage or motion graphics to insert at topic transition points.

**Design**:

```typescript
// packages/worker/src/processors/broll.ts
export interface BRollSuggestionInput {
  assetId: string;
  timelineId: string;
  stockProvider: "pexels" | "pixabay" | "unsplash";
  maxSuggestions: number;
}

export interface BRollSuggestion {
  insertAtMs: number;            // suggested insertion point
  durationMs: number;            // suggested duration
  reason: string;                // "Topic shift to 'climate change' — visual illustration suggested"
  stockResults: StockResult[];
  searchQuery: string;           // the query used to find stock footage
}

export interface StockResult {
  provider: string;
  id: string;
  previewUrl: string;
  downloadUrl: string;
  width: number;
  height: number;
  durationMs: number;
  licence: string;
}

// Pipeline:
// 1. Get transcript segments with scene boundaries
// 2. Identify topic transitions using Claude semantic analysis
// 3. Generate search queries for each transition point
// 4. Search stock footage APIs (Pexels Video API, Pixabay API)
// 5. Rank results by relevance
// 6. Present suggestions in the editor UI
```

**Testing**:
- `Unit: transcript about "renewable energy" → search query includes "solar panels", "wind turbines"`
- `Unit: suggestion insertAtMs falls on a scene boundary`
- `Integration (mocked Pexels API): search query → stock results returned`
- `Integration (mocked Claude): transcript → relevant search queries generated`
- `E2E: click "Suggest B-Roll" → suggestions appear as markers on timeline`
- `E2E: click suggestion → preview of stock footage, "Insert" button`

---

## Phase 10: HLS Streaming & Advanced Playback

### Purpose

Generate HLS (RFC 8216) adaptive bitrate streams for published videos with CMAF packaging (ISO/IEC 23000-19), enabling professional-quality playback with adaptive quality switching. Support AV1 codec (ISO/IEC 23090-3) for bandwidth-efficient delivery.

### Tasks

#### 10.1 — HLS Rendition Pipeline

**What**: Generate multi-bitrate HLS streams with fragmented MP4 (CMAF) segments for adaptive playback.

**Design**:

```typescript
// packages/worker/src/ffmpeg/hls.ts
export interface HLSConfig {
  renditions: HLSRendition[];
  segmentDurationS: number;      // default: 6
  playlistType: "vod" | "event";
  encryption: boolean;           // AES-128 segment encryption
}

export interface HLSRendition {
  width: number;
  height: number;
  bitrateKbps: number;
  codec: "h264" | "h265" | "av1";
  audioCodec: "aac" | "opus";
  label: string;
}

export const DEFAULT_HLS_LADDER: HLSRendition[] = [
  { width: 426,  height: 240,  bitrateKbps: 400,  codec: "h264", audioCodec: "aac", label: "240p" },
  { width: 640,  height: 360,  bitrateKbps: 800,  codec: "h264", audioCodec: "aac", label: "360p" },
  { width: 854,  height: 480,  bitrateKbps: 1400, codec: "h264", audioCodec: "aac", label: "480p" },
  { width: 1280, height: 720,  bitrateKbps: 2800, codec: "h264", audioCodec: "aac", label: "720p" },
  { width: 1920, height: 1080, bitrateKbps: 5000, codec: "h264", audioCodec: "aac", label: "1080p" },
  { width: 3840, height: 2160, bitrateKbps: 14000, codec: "h264", audioCodec: "aac", label: "4K" },
];

// FFmpeg command pattern for CMAF HLS:
// ffmpeg -i input.mp4 \
//   -map 0:v -c:v:0 libx264 -b:v:0 2800k -s 1280x720 \
//   -map 0:v -c:v:1 libx264 -b:v:1 5000k -s 1920x1080 \
//   -map 0:a -c:a aac -b:a 128k \
//   -f hls -hls_time 6 -hls_playlist_type vod \
//   -hls_segment_type fmp4 \
//   -master_pl_name master.m3u8 \
//   -var_stream_map "v:0,a:0 v:1,a:0" \
//   stream_%v/playlist.m3u8
```

**Testing**:
- `Unit: HLS ladder generation → correct FFmpeg command for each rendition`
- `Unit: CMAF segments → fMP4 container, not MPEG-TS`
- `Integration (real FFmpeg): generate HLS from sample video → valid master playlist`
- `Integration: hls.js can play generated stream`
- `Unit: segment duration within 0.5s of configured value`
- `Unit: AV1 rendition uses libaom-av1 encoder`

---

#### 10.2 — Adaptive Playback with hls.js

**What**: Integrate hls.js with the preview player for adaptive bitrate playback of HLS streams, with quality selector and bandwidth estimation.

**Design**:

```typescript
// packages/web/src/hooks/useVideoPlayer.ts
import Hls from "hls.js";

export function useVideoPlayer(videoRef: RefObject<HTMLVideoElement>) {
  const [hls] = useState(() => new Hls({
    enableWorker: true,
    maxBufferLength: 30,
    maxMaxBufferLength: 600,
    startLevel: -1,            // auto quality selection
    capLevelToPlayerSize: true, // don't load 4K for small player
  }));

  return {
    loadSource: (url: string) => hls.loadSource(url),
    setQuality: (level: number) => { hls.currentLevel = level; },
    getQualities: () => hls.levels.map((l) => ({ height: l.height, bitrate: l.bitrate })),
    getBandwidth: () => hls.bandwidthEstimate,
  };
}
```

**Testing**:
- `Unit: load HLS stream → playback starts at auto quality`
- `Unit: set quality to 720p → switches to 720p rendition`
- `Unit: simulated low bandwidth → auto-downgrades quality`
- `E2E: play published video → quality selector shows available renditions`

---

## Phase 11: Mobile Editing & Ingest

### Purpose

Enable mobile video capture (ingest) directly into the platform and provide a responsive mobile editing interface for basic trim/caption workflows. Mobile ingest was identified as a differentiating feature in Mimir's competitive analysis.

### Tasks

#### 11.1 — Mobile Responsive Editor

**What**: Adapt the editor UI for mobile devices with a simplified single-track editing view, touch gestures for trimming, and responsive layout.

**Design**:

```typescript
// Mobile-specific UI adaptations:
// - Single-track view (swipe between tracks)
// - Touch gestures: pinch-to-zoom timeline, tap-to-select, long-press for context menu
// - Simplified toolbar: trim, split, delete, undo, play
// - Bottom sheet for property panel
// - Full-screen preview mode

// Breakpoints:
// >= 1024px: full desktop editor
// 768-1023px: tablet view (reduced property panel)
// < 768px: mobile view (single-track, bottom sheet)

// React hook for responsive editor
export function useEditorLayout(): "desktop" | "tablet" | "mobile" {
  const width = useWindowWidth();
  if (width >= 1024) return "desktop";
  if (width >= 768) return "tablet";
  return "mobile";
}
```

**Testing**:
- `E2E (mobile viewport): editor loads in single-track mode`
- `E2E (mobile viewport): pinch-to-zoom adjusts timeline zoom level`
- `E2E (mobile viewport): tap clip → property bottom sheet opens`
- `E2E (tablet viewport): editor shows reduced layout`

---

#### 11.2 — Mobile Video Ingest

**What**: Capture video from the device camera directly into the platform using the MediaStream Recording API (W3C MediaStream Recording).

**Design**:

```typescript
// packages/web/src/components/mobile/CameraCapture.tsx
interface CameraCaptureProps {
  organizationId: string;
  projectId: string;
  onCaptureComplete: (assetId: string) => void;
}

// Uses navigator.mediaDevices.getUserMedia for camera access
// MediaRecorder API for recording
// Progressive upload via tus while recording (chunk every 5 seconds)
// Supports front/rear camera switching
// Resolution selection: 720p, 1080p, 4K (device-dependent)

// W3C MediaStream Recording API usage:
const mediaRecorder = new MediaRecorder(stream, {
  mimeType: "video/webm;codecs=vp9",
  videoBitsPerSecond: 5000000,
});
```

**Testing**:
- `E2E (mobile, mocked camera): start recording → video chunks uploaded`
- `E2E (mobile, mocked camera): stop recording → asset created with correct duration`
- `Unit: camera switch → new stream acquired from rear camera`
- `Unit: progressive upload → tus chunks sent every 5 seconds`

---

## Phase 12: Templates, Brand Kit & Advanced Features

### Purpose

Add template-based creation, brand kit enforcement, semantic video search, and the remaining advanced features from the backlog. This phase transforms the platform from a capable editor into a complete production and publishing system for teams.

### Tasks

#### 12.1 — Template System

**What**: Build reusable project templates (intros, outros, lower thirds, full video layouts) that enforce brand consistency.

**Design**:

```typescript
// packages/shared/src/types/template.ts
export interface Template {
  id: string;
  organizationId: string;
  name: string;
  description: string;
  category: "intro" | "outro" | "lower_third" | "full_video" | "social_post" | "thumbnail";
  timelineData: TimelineState;    // serialised timeline
  placeholders: TemplatePlaceholder[];
  thumbnailUrl: string;
  isPublic: boolean;
  createdBy: string;
}

export interface TemplatePlaceholder {
  id: string;
  label: string;                  // "Main Video", "Logo", "Title Text"
  type: "video" | "audio" | "image" | "text";
  clipId: string;                 // references a clip in timelineData
  required: boolean;
}

// API endpoints
// GET    /api/templates              → Template[]
// POST   /api/templates              → Template (save current timeline as template)
// POST   /api/templates/:id/apply    → Project (create project from template)
// DELETE /api/templates/:id          → 204
```

**Testing**:
- `Unit: save timeline as template → placeholders identified from clip types`
- `Unit: apply template → new project with template timeline, placeholders marked`
- `Unit: fill placeholder with asset → clip's asset reference updated`
- `E2E: create project from "Social Post" template → editor opens with pre-built structure`

---

#### 12.2 — Brand Kit Enforcement

**What**: Implement organisation-level brand kits (colours, fonts, logos, watermarks) that are automatically applied to templates and enforced during editing.

**Design**:

```typescript
// packages/shared/src/types/brand-kit.ts
export interface BrandKit {
  primaryColor: string;
  secondaryColor: string;
  accentColor: string;
  fontFamily: string;
  headingFontFamily: string;
  logoUrl: string;
  logoPosition: "top-left" | "top-right" | "bottom-left" | "bottom-right";
  watermarkUrl: string | null;
  watermarkOpacity: number;
  introTemplateId: string | null;
  outroTemplateId: string | null;
}

// Brand enforcement:
// - Title clips default to brand fonts and colours
// - Logo auto-placed on exported videos
// - Watermark overlay applied during rendering
// - Templates locked to brand colours (non-overridable for viewer/editor roles)
```

**Testing**:
- `Unit: new title clip → uses brand font and colour`
- `Unit: render with brand kit → logo visible at configured position`
- `Unit: watermark applied → visible at configured opacity`
- `Unit: editor role cannot override brand colours on locked templates`

---

#### 12.3 — Semantic Video Search

**What**: Enable natural-language search across the media library, finding footage by describing a scene (e.g., "person walking on beach at sunset") using AI embeddings.

**Design**:

```typescript
// packages/api/src/services/ai.service.ts
export interface SemanticSearchInput {
  organizationId: string;
  query: string;             // natural language description
  limit: number;
  filters?: {
    assetType?: string;
    minDuration?: number;
    maxDuration?: number;
  };
}

export interface SemanticSearchResult {
  assetId: string;
  score: number;
  matchedSceneMs: number;    // timestamp of the matching scene
  thumbnailUrl: string;
  description: string;
}

// Pipeline:
// 1. On asset ingest: extract scene thumbnails, generate descriptions via Claude Vision
// 2. Embed descriptions using text embedding model
// 3. Store embeddings in PostgreSQL with pgvector extension
// 4. On search: embed query, cosine similarity search against stored embeddings
// 5. Return ranked results with scene timestamps

// Requires: pgvector extension for PostgreSQL
// CREATE EXTENSION vector;
// ALTER TABLE assets ADD COLUMN embedding vector(1536);
```

**Testing**:
- `Unit: search "person talking to camera" → returns interview clips`
- `Unit: search with assetType filter → only matching types returned`
- `Unit: empty results → empty array, no error`
- `Integration (mocked embeddings): search returns correctly ranked results`
- `E2E: type search query → results appear with thumbnails and timestamps`

---

#### 12.4 — Activity Log & Audit Trail

**What**: Capture all significant user actions in the activity log for compliance, debugging, and team visibility.

**Design**:

```typescript
// Activity log entries are created via middleware, not manual calls
// Every mutating API endpoint auto-logs to activity_log

export interface ActivityEntry {
  action: string;
  resourceType: string;
  resourceId: string;
  details: Record<string, unknown>;
}

// Actions tracked:
// asset.upload, asset.delete, asset.restore
// project.create, project.update, project.delete, project.archive
// timeline.create, timeline.save, timeline.version
// caption.generate, caption.approve
// video.render, video.publish, video.unpublish, video.schedule
// member.invite, member.remove, member.role_change
// platform.connect, platform.disconnect
// ai_job.create, ai_job.complete, ai_job.fail

// API endpoints
// GET /api/activity?resourceType=project&resourceId=xxx  → ActivityEntry[]
// GET /api/activity?action=video.publish&limit=50        → ActivityEntry[]
```

**Testing**:
- `Unit: create project → activity_log entry with action "project.create"`
- `Unit: publish video → activity_log entry with details including platform`
- `Unit: activity query by resourceType → filtered results`
- `Integration (real DB): 1000 log entries → pagination works correctly`
- `E2E: settings page → activity feed shows recent actions`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Project Skeleton          ─── required by everything
    │
Phase 2: Asset Management & Upload Pipeline     ─── requires Phase 1
    │
Phase 3: Timeline Editor Core                   ─── requires Phase 2
    │
Phase 4: Transitions, Export & Rendering        ─── requires Phase 3
    │
    ├── Phase 5: AI Captioning & Transcription  ─── requires Phase 3 (can parallel with Phase 4)
    │
    ├── Phase 7: Multi-Platform Publishing      ─── requires Phase 4
    │
    └── Phase 8: Real-Time Collaboration        ─── requires Phase 3 (can parallel with Phases 4-7)
         │
Phase 6: AI Highlights & Reframing             ─── requires Phase 5 (needs transcripts)
    │
Phase 9: AI B-Roll & Scene Detection           ─── requires Phase 6
    │
Phase 10: HLS Streaming & Advanced Playback    ─── requires Phase 4 (can parallel with Phases 6-9)
    │
Phase 11: Mobile Editing & Ingest              ─── requires Phase 3 (can parallel with Phases 5-10)
    │
Phase 12: Templates, Brand Kit & Advanced      ─── requires Phases 7, 8 (final integration phase)
```

### Parallelism Opportunities

- **Phases 4, 5, 8, 11** can be developed concurrently after Phase 3 is complete, as they add independent capabilities to the core editor.
- **Phase 10** can run in parallel with Phases 6-9 since HLS streaming is independent of AI features.
- **Phase 7** can start as soon as Phase 4 (rendering) is ready, without waiting for AI features.
- **Phase 12** is the integration phase and should run last.

---

## Definition of Done (per phase)

1. All tasks in the phase are implemented and code-reviewed.
2. All unit tests pass (`pnpm test`).
3. All integration tests pass (with real PostgreSQL, Redis, MinIO).
4. ESLint passes with zero errors (`pnpm lint`).
5. Prettier formatting passes (`pnpm format:check`).
6. TypeScript strict mode type checking passes with zero errors (`pnpm typecheck`).
7. Docker Compose builds succeed for all services (`docker-compose build`).
8. Feature works end-to-end in the browser (manual verification).
9. New API endpoints appear in auto-generated OpenAPI spec.
10. Database migrations run cleanly on a fresh database.
11. New environment variables documented in `.env.example`.
12. No secrets committed to version control.
13. Performance: editor maintains 60fps with 100+ clips on timeline.
14. Accessibility: new UI components meet WCAG 2.2 AA contrast ratios.
