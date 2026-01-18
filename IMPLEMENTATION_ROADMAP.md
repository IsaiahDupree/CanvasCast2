# CanvasCast Implementation Roadmap

## Overview

Transform CanvasCast into a Prompt-to-Video generator by reusing BlankLogo's proven scaffolding and swapping out the business logic.

---

## BlankLogo Scaffolding Analysis

### ✅ Directly Reusable (Keep As-Is)

| Component | Location | Notes |
|-----------|----------|-------|
| **Monorepo structure** | Root `package.json`, `pnpm-workspace.yaml` | Rename workspace packages |
| **Auth system** | `apps/web/src/lib/supabase*`, middleware | Supabase Auth works great |
| **Job queue** | BullMQ + Redis setup | Perfect for async video gen |
| **Storage layer** | Supabase Storage / R2 | Keep for video assets |
| **Stripe integration** | Existing billing/credits | Credit system already built |
| **Email notifications** | `apps/worker/src/notify.ts` | Modify templates only |
| **API structure** | `apps/api/` Express setup | Add new endpoints |
| **Tailwind/UI setup** | Web styling | Keep modern UI framework |
| **Deployment configs** | `render.yaml`, `railway.json` | Adjust service names |
| **Test infrastructure** | Playwright, Vitest | Adapt test cases |

### 🔄 Modify (Swap Business Logic)

| Component | Current (BlankLogo) | Target (CanvasCast) |
|-----------|---------------------|---------------------|
| **Worker pipeline** | FFmpeg watermark crop | Remotion render + Image Gen + TTS + Whisper |
| **Job states** | `queued → processing → completed` | `QUEUED → SCRIPTING → SCENE_PLANNING → IMAGE_GEN → VOICE_GEN → ALIGNMENT → RENDERING → UPLOAD_PACKAGING → READY` |
| **Landing page** | Video upload | Prompt input box |
| **Dashboard** | Video list + download | Projects + job status stepper + results |
| **API endpoints** | `/jobs/upload` | `/draft`, `/projects`, `/projects/:id/jobs` |

### ➕ Add New

| Feature | Description |
|---------|-------------|
| **Draft prompts** | Pre-auth prompt saving (anonymous session) |
| **Projects table** | Video request container |
| **Scene plan JSON** | LLM-generated scene structure |
| **Transcript alignment** | Word-level timestamps |
| **Manifest output** | Complete asset bundle metadata |
| **Remotion integration** | Video composition + rendering |
| **Gemini API** | Image generation |
| **TTS service** | Voice synthesis |
| **Whisper alignment** | Word timestamp extraction |

---

## Implementation Phases

### Phase 1: Foundation (Days 1-2)

**Goal:** Get the monorepo running with renamed packages

```bash
# Tasks:
1. Copy BlankLogo structure to CanvasCast-Target
2. Rename all @blanklogo/* packages to @canvascast/*
3. Update package.json names and scripts
4. Verify dev environment starts
5. Set up new Supabase project (or reuse existing)
```

**Files to modify:**
- `package.json` (root + all apps/packages)
- `pnpm-workspace.yaml`
- All import statements referencing `@blanklogo/*`

### Phase 2: Database Schema (Day 2)

**Goal:** New tables for video generation workflow

**New migrations:**

```sql
-- draft_prompts (pre-auth)
CREATE TABLE draft_prompts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_token TEXT NOT NULL,
  prompt_text TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  claimed_by_user_id UUID REFERENCES auth.users(id)
);

-- projects
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id),
  title TEXT,
  prompt_text TEXT NOT NULL,
  transcript_text TEXT,
  template_id TEXT DEFAULT 'narrated_storyboard_v1',
  options_json JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Modify jobs table: add new states, progress fields
ALTER TABLE jobs ADD COLUMN IF NOT EXISTS
  state TEXT CHECK (state IN (
    'QUEUED', 'SCRIPTING', 'SCENE_PLANNING', 'IMAGE_GEN', 
    'VOICE_GEN', 'ALIGNMENT', 'RENDERING', 'UPLOAD_PACKAGING', 
    'READY', 'FAILED'
  ));

-- job_steps (detailed progress)
CREATE TABLE job_steps (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  job_id UUID NOT NULL REFERENCES jobs(id),
  step_name TEXT NOT NULL,
  state TEXT CHECK (state IN ('started', 'succeeded', 'failed')),
  started_at TIMESTAMPTZ,
  finished_at TIMESTAMPTZ,
  logs_url TEXT
);

-- assets
CREATE TABLE assets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  job_id UUID NOT NULL REFERENCES jobs(id),
  type TEXT NOT NULL, -- video, audio, image, captions, zip, manifest
  url TEXT NOT NULL,
  metadata_json JSONB DEFAULT '{}'
);
```

### Phase 3: API Endpoints (Days 3-4)

**Goal:** New REST endpoints for video generation flow

**New endpoints:**

```typescript
// apps/api/src/routes/

// Draft (pre-auth)
POST /api/v1/draft
  body: { promptText, sessionToken }
  returns: { draftId }

// Projects (auth required)
POST /api/v1/projects
  body: { promptText, transcriptMode, transcriptText?, templateId, options }
  returns: { projectId }

GET /api/v1/projects
  returns: { projects: Project[] }

GET /api/v1/projects/:projectId
  returns: { project, jobs }

// Jobs
POST /api/v1/projects/:projectId/jobs
  returns: { jobId }
  action: reserves credit, queues job

GET /api/v1/jobs/:jobId
  returns: { jobId, state, progressPct, statusMessage, steps, assets }

// Keep existing
POST /api/webhooks/stripe
GET /health
GET /diagnostics
```

### Phase 4: Worker Pipeline (Days 5-8)

**Goal:** Replace FFmpeg pipeline with video generation pipeline

**New pipeline structure:**

```
apps/worker/src/pipeline/
├── index.ts           # Job orchestrator
├── scripting.ts       # LLM → transcript
├── scene-planning.ts  # LLM → scene_plan.json
├── image-gen.ts       # Gemini API → scene images
├── voice-gen.ts       # TTS → narration audio
├── alignment.ts       # Whisper → word timestamps
├── rendering.ts       # Remotion → MP4
└── packaging.ts       # Zip + manifest + upload
```

**Key integrations:**
1. **OpenAI/Anthropic** - Script + scene plan generation
2. **Gemini API** - Image generation (Nano Banana for consistency)
3. **Hugging Face / OpenAI TTS** - Voice synthesis
4. **OpenAI Whisper** - Word-level alignment
5. **Remotion** - Video composition (runs in container)

### Phase 5: Web Frontend (Days 9-12)

**Goal:** New UI screens per PRD

**Pages to create/modify:**

```
apps/web/src/app/
├── page.tsx                    # Landing (prompt input)
├── signup/page.tsx             # Signup gate (prompt restored)
├── create/page.tsx             # Post-auth editor
├── jobs/[jobId]/page.tsx       # Live status stepper
├── results/[jobId]/page.tsx    # Download results
├── billing/page.tsx            # Credits + plans
└── dashboard/page.tsx          # Project list
```

**Components to build:**

```
apps/web/src/components/
├── PromptInput.tsx             # Multi-line prompt box
├── ExampleDropdown.tsx         # "Try an example" selector
├── JobStepper.tsx              # 9-step progress indicator
├── AssetDownloads.tsx          # Download buttons grid
├── VideoPlayer.tsx             # MP4 preview player
└── CreditDisplay.tsx           # Trial/credits remaining
```

### Phase 6: Integration & Testing (Days 13-14)

**Goal:** End-to-end flow working

**Test scenarios:**
1. Anonymous prompt → signup → job created
2. Job progresses through all 9 states
3. Email sent on READY
4. All assets downloadable
5. Credits deducted correctly
6. Failed job → credit refund

---

## File Mapping: BlankLogo → CanvasCast

| BlankLogo File | CanvasCast Equivalent | Action |
|----------------|----------------------|--------|
| `apps/web/src/app/page.tsx` | Landing with prompt | **Replace** |
| `apps/web/src/app/dashboard/` | Projects list | **Modify** |
| `apps/api/src/routes/jobs.ts` | Draft + projects + jobs | **Extend** |
| `apps/worker/src/index.ts` | New pipeline orchestrator | **Replace** |
| `apps/worker/src/pipeline/` | All new pipeline steps | **Create** |
| `supabase/migrations/` | Add new tables | **Extend** |

---

## Environment Variables (New)

```env
# Add to existing .env files

# OpenAI (scripting + alignment)
OPENAI_API_KEY=sk-...

# Gemini (image generation)
GEMINI_API_KEY=...

# TTS (choose one)
HUGGINGFACE_API_KEY=...
# or
OPENAI_TTS_API_KEY=sk-...

# Remotion (if using Lambda)
REMOTION_AWS_ACCESS_KEY_ID=...
REMOTION_AWS_SECRET_ACCESS_KEY=...
REMOTION_AWS_REGION=us-east-1

# Modal (if using for compute)
MODAL_TOKEN_ID=...
MODAL_TOKEN_SECRET=...
```

---

## Quick Start Commands

```bash
# 1. Navigate to workspace
cd /Users/isaiahdupree/Documents/Software/YoutubeNewb-CanvasCast_2

# 2. Reference BlankLogo structure
ls -la BlankLogo-Source/

# 3. Work in CanvasCast target
cd CanvasCast-Target/

# 4. Copy BlankLogo scaffolding (preserving CanvasCast git)
# We'll do this incrementally, file by file

# 5. Install dependencies
pnpm install

# 6. Start Supabase
pnpm db:start

# 7. Run migrations
pnpm db:migrate

# 8. Start dev servers
pnpm dev        # Web
pnpm dev:api    # API  
pnpm dev:worker # Worker
```

---

## Next Steps

1. **Confirm approach** - Review this roadmap
2. **Begin Phase 1** - Copy structure, rename packages
3. **Set up services** - Supabase project, API keys
4. **Iterate** - Build pipeline step by step

---

## Reference Links

- **BlankLogo Source:** `./BlankLogo-Source/`
- **CanvasCast Target:** `./CanvasCast-Target/`
- **PRD:** `./PRD.md`
- **Remotion Docs:** https://remotion.dev/docs
- **Gemini API:** https://ai.google.dev/docs
- **BullMQ:** https://docs.bullmq.io/
