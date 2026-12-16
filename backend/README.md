# Phonox Backend

AI-powered vinyl record identification and collection management system.

## Architecture

The backend uses a **LangGraph-based agent workflow** that orchestrates vinyl record identification through multiple data sources.

### Agent Workflow (6-node graph)

```
validate_images
    ↓
extract_features
    ↓
vision_extraction (configured Claude vision model)
    ↓
lookup_metadata (Discogs + MusicBrainz)
    ↓
websearch_fallback (Tavily + DuckDuckGo)
    ↓
confidence_gate → auto_commit or requires_review
```

### Directory Structure

```
backend/
├── main.py                 # FastAPI app entry point
├── database.py             # SQLAlchemy ORM models
├── magazine_models.py      # Validated magazine snapshots and editorial drafts
├── magazine_service.py     # Persistent jobs, batched research and atomic editions
├── magazine_sources.py     # Free artist background: Wikipedia, Discogs, MusicBrainz
├── magazine_pdf.py         # Landscape A4 layout: compact album/artist cards, artist contents
├── agent/
│   ├── graph.py           # LangGraph workflow builder
│   ├── state.py           # State models (TypedDict)
│   ├── vision.py          # Configured Claude vision analysis
│   ├── metadata.py        # Discogs/MusicBrainz lookup
│   ├── websearch.py       # Tavily web search
│   ├── barcode_utils.py   # Barcode validation/parsing
│   └── __init__.py
├── api/
│   ├── routes.py          # API endpoints (/identify, /chat)
│   ├── register.py        # Register endpoints (/register)
│   ├── magazine.py        # User-scoped magazine lifecycle (/api/magazine)
│   ├── analysis.py        # Latest collection analysis per user (/api/analysis)
│   ├── models.py          # Pydantic request/response models
│   └── __init__.py
└── tools/
    ├── web_tools.py       # Utility functions for web search
    └── __init__.py
```

## Key Components

### 1. Vision Extraction (`agent/vision.py`)

Uses the configured vision model (recommended: Claude Sonnet 5.5) to extract metadata from vinyl record artwork:
- Artist, title, year
- Label, catalog number
- Genres, visual cues
- Album art characteristics

**Cost**: Depends on the effective model, image tokens, prompts and output. See the
[cost model](../docs/architecture/cost-model.md) for current rates and estimation guidance.

### 2. Metadata Lookup (`agent/metadata.py`)

Queries structured databases:
- **Discogs**: Comprehensive vinyl database with pricing
- **MusicBrainz**: Music metadata with acoustic fingerprinting
- Returns normalized metadata with confidence scores

**Cost**: Free (rate-limited)

### 3. Web Search Fallback (`agent/websearch.py`)

When primary sources have low confidence (<0.75):
- Uses Tavily API for targeted web search
- Falls back to DuckDuckGo for free search (up to 3 attempts with backoff; the second one pins Bing, Google and Yahoo)
- Extracts relevant sources and information
- Returns structured results with citations

**Cost**: ~$0.0005 per search (Tavily)

### 4. Confidence Gate (`agent/graph.py`)

Decision logic:
- High confidence (>0.85) → Auto-commit to register
- Medium confidence (0.65-0.85) → Send for user review
- Low confidence (<0.65) → Require manual input

## API Endpoints

### Collection Magazine

Every `/api/magazine` request requires `?user_tag=<collection-user>`.
There is at most one magazine per user, enforced by a database unique constraint.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/magazine` | Status, current edition, collection changes and optional draft (`include_draft=false` for lightweight responses) |
| POST | `/api/magazine/prepare` | Prepare an English editorial draft; returns 202 |
| PUT | `/api/magazine/draft` | Save foreword, artist portraits and record group/description edits using `version` |
| POST | `/api/magazine/publish` | Approve the draft version and render the PDF; returns 202 |
| POST | `/api/magazine/cancel` | Stop at the next safe job boundary; keep the current PDF |
| GET | `/api/magazine/pdf` | Open current PDF; `download=true` sends an attachment |
| GET | `/api/magazine/images/{image_id}` | Read an image from this user's persistent draft/current snapshot |
| DELETE | `/api/magazine` | Delete the magazine and its files, never collection records; returns 204 |

Preparation uses `MagazineSettings`: title, subtitle, display name, foreword,
cover image, private-note opt-in, research and explicit consent.
Research requires `consent=true`. Research is batched: one AI call for up to 5 artist chapters
and 8 albums (portraits, one-line facts and album texts), at most **300 AI calls per job**; AI
output is limited to **3,000 tokens**, input evidence is bounded, and automatic AI retries
are disabled. Wikipedia, Discogs and MusicBrainz lookups are free and do not use the budget;
EUR values are always the `estimated_value_eur` stored in the collection; the magazine never researches prices. The
existing web search helper can make two Tavily attempts plus DuckDuckGo fallback within a
call. The UI's EUR allowance is an estimate, not a
provider price guarantee. Missing keys/sources and budget exhaustion produce
visible draft warnings, not fabricated portraits or prices.

The existing `ANTHROPIC_CHAT_MODEL`, `ANTHROPIC_API_KEY`, `DISCOGS_TOKEN` and
`TAVILY_API_KEY` configuration is reused; no new secrets are required.
Image analysis uses `ANTHROPIC_VISION_MODEL` and `ANTHROPIC_AGGREGATION_MODEL`;
`ANTHROPIC_ENHANCEMENT_MODEL` is no longer used (metadata merging is rule-based). The
other variables, `DISCOGS_TOKEN` and
`MUSICBRAINZ_ENABLED` (default `false`) are passed to the container by
`docker-compose.yml`, and the backend logs the effective models at startup.
See [API request examples](../docs/api/endpoints.md#collection-magazine).

**Deployment:** rebuild the backend (`docker compose up -d --build backend`) to
install ReportLab and pypdf. The IBM Plex fonts (SIL OFL) ship in `backend/fonts/`. `Base.metadata.create_all` adds the new
`collection_magazines` table without changing existing record tables.
Files live under `UPLOAD_DIR/magazines` (default `/app/uploads/magazines` in the
Compose backend), covered by the existing persistent uploads volume.
Back up that directory together with the database.

Run one backend API process for this store, as in the existing Compose setup.
Jobs use a single background worker and persist status/drafts in PostgreSQL.
On restart, interrupted jobs become explicitly retryable failures; paid calls
are never automatically replayed. The current PDF stays available.
Obsolete PDFs/assets are removed after successful replacement; hourly maintenance
removes unreferenced work within 24 hours. Saved editorial drafts are persistent
magazine state, not disposable temporary work.

**Access model:** `user_tag` is the existing collection scope, not authentication.
The new routes enforce that scope but do not add login/authorization to Phonox.

### Collection Analysis

The most recent AI collection analysis is stored per user (one row in `collection_analyses`)
so it can always be reopened. `user_tag` is required like for the other collection routes.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/analysis` | The latest analysis (`summary`, `record_count`, `total_value_eur`, `created_at`); 404 if none |
| PUT | `/api/analysis` | Store/replace it; body `{summary, record_count, total_value_eur?}`, summary up to 100,000 characters |

The table is created automatically on startup (`create_all`).

### Identification

```bash
POST /api/v1/identify
Content-Type: multipart/form-data
- images: File[] (jpeg, png, webp, gif)

Response: { record_id, status: 'pending' }
```

```bash
GET /api/v1/identify/{record_id}
Response: { status, artist, title, confidence, ... }
```

### Chat

```bash
POST /api/v1/chat
Body: { message: string, thread_id?: string }
Response: { message, web_enhanced?, collection_queried?, sources_used?, search_results? }
# web_enhanced=true  — web_search or search_vinyl_prices was called
# collection_queried=true — query_collection or quiz_collection was called
```

### Register (Collection Management)

```bash
POST /api/register/add
Body: { user_tag, vinyl_record_data }
Response: { id, created_at }

GET /api/register?user_tag=user1
Response: RegisterRecord[]   (each with is_favorite: bool)

PUT /api/register/update
Body: { record_id, ...fields }   (only the fields sent are changed, e.g. { record_id, is_favorite: true })

DELETE /api/register/{record_id}
Response: { success: true }
```

## Chat Agent (`agent/chat_agent.py`)

A separate **LangGraph ReAct agent** handles the `/api/v1/chat` endpoint. It runs a `START → agent ↔ tools → END` graph with `PostgresSaver` memory (one thread per record or session).

### Chat Tools

| Tool | Purpose |
|------|---------|
| `web_search` | Tavily/DuckDuckGo search for vinyl history, pressings, labels |
| `search_vinyl_prices` | Market pricing lookup for a specific artist + title |
| `query_collection` | Query `vinyl_records` table — full-schema filtering, sorting, count/stats; results include cover image markdown and Spotify links |
| `quiz_collection` | Generate multiple-choice quizzes from the user's collection |

### `query_collection` parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `artist`, `title`, `genre`, `label`, `catalog_number` | `str` | Partial match (ilike) |
| `barcode` | `str` | Exact match |
| `condition` | `str` | `poor`/`fair`/`good`/`excellent`/`near_mint` |
| `notes` | `str` | Full-text search in `user_notes` |
| `needs_review` | `bool` | Filter pending/reviewed records |
| `user_tag` | `str` | Exact match |
| `year_from`, `year_to` | `int` | Year range |
| `value_min`, `value_max` | `float` | Estimated value range (EUR) |
| `sort_by` | `str` | `value`\|`year`\|`artist`\|`title`\|`label`\|`created_at` |
| `sort_order` | `str` | `asc`\|`desc` |
| `limit` | `int` | 1–50, hard-capped at 50 |
| `count_only` | `bool` | Returns aggregated stats only (count, total/avg/max value) |

### Limits

- **Token budget**: 24K tokens per LLM call (`trim_messages`)
- **Message cap**: 40 messages per thread in Postgres
- **Result cap**: 50 records per `query_collection` call

---

## Database Models

### VinylRecord

```python
- id: UUID (primary key)
- status: pending | processing | complete | failed
- artist, title, year, label, catalog_number, barcode
- genres: JSON array (stored as Text)
- confidence: float
- spotify_url, estimated_value_eur, condition, user_tag, user_notes
- in_register: bool
- is_favorite: bool (default false; added to existing databases at startup), auto_commit, validation_passed: bool
- created_at, updated_at: DateTime
```

### VinylImage

```python
- id: UUID
- record_id: UUID (FK to VinylRecord)
- filename: str
- file_data: BLOB
- created_at: DateTime
```

## Environment Variables

```env
# Anthropic (required for vision analysis)
ANTHROPIC_API_KEY=sk-...
# Recommended models (set explicitly in the backend environment)
ANTHROPIC_VISION_MODEL=claude-sonnet-5-5
ANTHROPIC_CHAT_MODEL=claude-haiku-5-5
ANTHROPIC_AGGREGATION_MODEL=claude-sonnet-5-5
ANTHROPIC_ENHANCEMENT_MODEL=claude-opus-5-5

# Tavily (optional, falls back to DuckDuckGo)
TAVILY_API_KEY=tvly-...

# Database
DATABASE_URL=postgresql://user:pass@localhost/phonox

# Image storage
UPLOAD_DIR=/app/uploads

# Server
SERVER_PORT=8000
```

The recommendations above match `.env.example`. The current Compose configuration
does not forward the model variables to the backend; add them to
`services.backend.environment` and recreate the backend container to apply them.
Without explicit settings, older code-level fallback models remain active.
See the [model configuration guide](../docs/getting-started/configuration.md#vision--chat-models).

## Image Storage

Images are stored on disk at `UPLOAD_DIR` (`/app/uploads` in production):
- One file per image upload
- Database stores: filename, file_path, content_type, file_size
- Backed up with `backup.sh` (tar.gz format)
- Restored with `restore.sh`

**Why disk storage?** 
- Faster file access compared to database blobs
- Standard practice for image-heavy applications
- Separates concerns: metadata in DB, files on disk

## Development

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Locally

```bash
python -m backend.main
# API available at http://localhost:8000
# Docs at http://localhost:8000/docs
```

### Run Tests

```bash
pytest tests/
```

## Performance Metrics

- **Image validation**: <100ms
- **Vision extraction**: ~2-3s per image
- **Metadata lookup**: ~500ms per source
- **Web search**: ~1-2s per search
- **End-to-end**: ~5-8s for typical record

## Future Enhancements

- [ ] Acoustic fingerprinting for audio analysis
- [ ] Batch image processing
- [ ] Advanced caching for repeated searches
- [ ] GraphQL API option
- [ ] Real-time WebSocket updates for long-running jobs
- [ ] Rate limiting and authentication
- [ ] Advanced analytics and insights

## Troubleshooting

### Vision extraction fails
- Check ANTHROPIC_API_KEY is set
- Verify image format (JPEG, PNG, WebP, GIF)
- Image must contain visible album artwork

### Low confidence results
- Ensure good image quality
- Try multiple album art photos
- Check if record is in Discogs/MusicBrainz

### Web search not working
- Set TAVILY_API_KEY for premium search
- DuckDuckGo fallback requires internet connection
