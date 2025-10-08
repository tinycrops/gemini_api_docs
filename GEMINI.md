# Content Economics Platform

## Project Overview

The Content Economics Platform is a comprehensive AI-powered system that monitors, analyzes, and optimizes the economic viability of YouTube content creation. It uses the Gemini API to analyze videos, predict performance, and provide actionable insights for content creators.

The platform demonstrates its own value proposition by creating educational content about AI tools while simultaneously using those tools to analyze and optimize that content—creating a self-validating feedback loop.

## System Architecture

### Core Components

1. **Documentation Generator** (`/tools/doc-generator`)
   - Crawls and extracts content from developer documentation sites
   - Uses Gemini API with structured output to generate clean markdown documentation
   - Supports multiple documentation sources via configuration
   - Tracks documentation versions and updates

2. **Video Analysis Engine** (`/services/video-analysis`)
   - Uploads videos to Gemini Files API or uses YouTube URLs
   - Analyzes content structure, pacing, hooks, and retention factors
   - Provides timestamped insights and improvement suggestions
   - Supports batch analysis of up to 10 videos simultaneously

3. **Metrics Collector** (`/services/metrics-collector`)
   - Polls YouTube Data API for video performance metrics
   - Calculates derived metrics (engagement rate, ROI, efficiency scores)
   - Stores time-series data for trend analysis
   - Supports custom economic models per user

4. **Prediction Engine** (`/services/predictions`)
   - Trains on historical video performance data
   - Predicts views, engagement, and ROI before production
   - Provides confidence intervals and risk factors
   - Offers pre-production viability assessments

5. **Dashboard Application** (`/apps/dashboard`)
   - Real-time performance monitoring
   - Economic viability tracking (costs, revenue, ROI)
   - AI analysis visualization with timestamped insights
   - Comparative analysis across videos
   - Predictive analytics for future content

6. **API Server** (`/apps/api`)
   - RESTful API for all platform features
   - User authentication and authorization
   - YouTube channel integration
   - Webhook support for real-time updates

## Technology Stack

### Backend
- **Language**: Python 3.11+
- **Framework**: FastAPI
- **Database**: PostgreSQL 15+ (metrics, analysis results, user data)
- **Cache/Queue**: Redis (caching, Celery job queue)
- **Task Queue**: Celery (scheduled metric collection, analysis jobs)
- **External APIs**:
  - Google Gemini API (video analysis, structured output)
  - YouTube Data API v3 (metrics collection)

### Frontend
- **Framework**: React 18 + TypeScript
- **Build Tool**: Vite
- **Styling**: TailwindCSS 3.x
- **UI Components**: shadcn/ui
- **Charts**: Recharts
- **State Management**: React Query + Zustand
- **Routing**: React Router v6

### Infrastructure
- **Backend Hosting**: Railway or Render
- **Frontend Hosting**: Vercel
- **CI/CD**: GitHub Actions
- **Monitoring**: Sentry (error tracking)
- **Analytics**: PostHog (product analytics)

## Project Structure

```
content-economics-platform/
├── apps/
│   ├── api/                      # FastAPI backend
│   │   ├── main.py
│   │   ├── routers/
│   │   │   ├── auth.py
│   │   │   ├── videos.py
│   │   │   ├── analysis.py
│   │   │   ├── metrics.py
│   │   │   └── predictions.py
│   │   ├── models/               # SQLAlchemy models
│   │   ├── schemas/              # Pydantic schemas
│   │   └── dependencies.py
│   │
│   └── dashboard/                # React frontend
│       ├── src/
│       │   ├── components/
│       │   │   ├── VideoPerformance.tsx
│       │   │   ├── EconomicViability.tsx
│       │   │   ├── AIAnalysis.tsx
│       │   │   └── PredictiveInsights.tsx
│       │   ├── hooks/
│       │   ├── lib/
│       │   ├── pages/
│       │   └── App.tsx
│       └── package.json
│
├── services/
│   ├── video-analysis/
│   │   ├── analyzer.py           # Main Gemini API integration
│   │   ├── schemas.py            # Structured output schemas
│   │   └── utils.py
│   │
│   ├── metrics-collector/
│   │   ├── collector.py          # YouTube API integration
│   │   ├── calculator.py         # Derived metrics calculation
│   │   └── scheduler.py          # Celery tasks
│   │
│   └── predictions/
│       ├── predictor.py          # Prediction engine
│       ├── models.py             # ML model definitions
│       └── training.py           # Model training pipeline
│
├── tools/
│   ├── doc-generator/
│   │   ├── generate_docs.py      # CLI tool
│   │   ├── scraper.py            # Web scraping
│   │   ├── processor.py          # Gemini processing
│   │   └── config.yaml           # Documentation sources
│   │
│   └── cli/
│       └── cep.py                # Platform CLI tool
│
├── shared/
│   ├── database.py               # Database connection
│   ├── gemini_client.py          # Gemini API client wrapper
│   ├── youtube_client.py         # YouTube API client wrapper
│   └── schemas.py                # Shared Pydantic models
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── docs/
│   ├── API.md                    # API documentation
│   ├── DEPLOYMENT.md
│   ├── SCHEMAS.md                # Data schemas reference
│   └── DEVELOPMENT.md
│
├── scripts/
│   ├── setup_db.py
│   ├── seed_data.py
│   └── migrate.py
│
├── .env.example
├── docker-compose.yml
├── pyproject.toml
└── README.md
```

## Data Models

### Video
```python
class Video:
    id: UUID
    user_id: UUID
    youtube_id: str
    title: str
    description: str
    published_at: datetime
    duration_seconds: int
    thumbnail_url: str
    production_cost: Decimal
    production_hours: float
    status: str  # "uploaded" | "analyzing" | "analyzed"
    created_at: datetime
    updated_at: datetime
```

### VideoMetrics
```python
class VideoMetrics:
    id: UUID
    video_id: UUID
    timestamp: datetime
    views: int
    likes: int
    comments: int
    shares: int
    watch_time_hours: float
    avg_view_duration_seconds: float
    ctr: float  # Click-through rate
    engagement_rate: float
    estimated_revenue: Decimal
```

### VideoAnalysis
```python
class VideoAnalysis:
    id: UUID
    video_id: UUID
    analyzed_at: datetime
    gemini_file_id: str  # Files API reference
    
    # Structured output from Gemini
    hook_effectiveness: int  # 1-10
    hook_duration_seconds: int
    topic_clarity_score: int  # 1-10
    pacing_rating: str  # "too_fast" | "good" | "too_slow"
    visual_quality: int  # 1-10
    audio_quality: int  # 1-10
    retention_prediction: float  # 0-1
    
    key_moments: List[KeyMoment]  # JSON field
    suggested_improvements: List[str]  # JSON field
    target_audience_match: str
```

### VideoPrediction
```python
class VideoPrediction:
    id: UUID
    video_id: UUID  # nullable (pre-production predictions)
    concept_description: str  # nullable
    predicted_at: datetime
    
    estimated_views_30_days: int
    confidence_interval_low: int
    confidence_interval_high: int
    estimated_engagement_rate: float
    predicted_roi: float
    success_probability: float  # 0-1
    risk_factors: List[str]  # JSON field
```

### User
```python
class User:
    id: UUID
    email: str
    hashed_password: str
    youtube_channel_id: str
    youtube_access_token: str  # encrypted
    youtube_refresh_token: str  # encrypted
    default_cpm: Decimal  # Custom economic model
    default_hourly_rate: Decimal
    subscription_tier: str  # "free" | "pro" | "enterprise"
    created_at: datetime
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login and get JWT
- `POST /api/auth/refresh` - Refresh access token
- `GET /api/auth/youtube/authorize` - Initiate YouTube OAuth
- `GET /api/auth/youtube/callback` - YouTube OAuth callback

### Videos
- `GET /api/videos` - List user's videos
- `GET /api/videos/{id}` - Get video details
- `POST /api/videos` - Register new video for tracking
- `PUT /api/videos/{id}` - Update video metadata
- `DELETE /api/videos/{id}` - Remove video from tracking

### Analysis
- `POST /api/analysis/video/{id}` - Trigger video analysis
- `GET /api/analysis/video/{id}` - Get analysis results
- `POST /api/analysis/batch` - Analyze multiple videos
- `POST /api/analysis/compare` - Compare two videos
- `GET /api/analysis/thumbnail/{id}` - Analyze thumbnail

### Metrics
- `GET /api/metrics/video/{id}` - Get video metrics history
- `GET /api/metrics/video/{id}/latest` - Get latest metrics
- `POST /api/metrics/refresh` - Force metrics refresh
- `GET /api/metrics/aggregate` - Aggregate metrics across videos

### Predictions
- `POST /api/predictions/video/{id}` - Predict video performance
- `POST /api/predictions/concept` - Predict pre-production viability
- `GET /api/predictions/{id}` - Get prediction details
- `GET /api/predictions/accuracy` - Get prediction accuracy stats

### Dashboard
- `GET /api/dashboard/overview` - Get dashboard summary
- `GET /api/dashboard/roi-trend` - Get ROI trend data
- `GET /api/dashboard/top-videos` - Get top performing videos
- `GET /api/dashboard/insights` - Get AI-generated insights

## Gemini API Integration

### Structured Output Schemas

#### VideoAnalysis Schema
```python
from pydantic import BaseModel

class KeyMoment(BaseModel):
    timestamp: str  # MM:SS format
    event_type: str  # "hook" | "demo" | "explanation" | "cta" | "transition"
    effectiveness: int  # 1-10
    description: str

class VideoAnalysisOutput(BaseModel):
    hook_effectiveness: int
    hook_duration_seconds: int
    topic_clarity_score: int
    pacing_rating: str
    visual_quality: int
    audio_quality: int
    retention_prediction: float
    key_moments: list[KeyMoment]
    suggested_improvements: list[str]
    target_audience_match: str
    strong_points: list[str]
    weak_points: list[str]
```

#### ComparativeAnalysis Schema
```python
class ComparativeAnalysisOutput(BaseModel):
    video_a_summary: str
    video_b_summary: str
    common_success_factors: list[str]
    key_differences: list[str]
    performance_gap_explanation: str
    recommendations_for_a: list[str]
    recommendations_for_b: list[str]
    winner: str  # "video_a" | "video_b" | "tie"
    confidence: float  # 0-1
```

#### PredictionOutput Schema
```python
class PredictionOutput(BaseModel):
    estimated_views_30_days: int
    confidence_interval: tuple[int, int]
    estimated_engagement_rate: float
    predicted_roi: float
    success_probability: float
    risk_factors: list[str]
    success_factors: list[str]
    comparable_videos: list[str]  # Similar successful videos
    recommended_changes: list[str]
```

### Video Analysis Flow
1. Upload video to Gemini Files API (or use YouTube URL)
2. Wait for file status to be ACTIVE
3. Generate content with structured output schema
4. Parse JSON response into VideoAnalysis model
5. Store in database
6. Return to frontend

### System Instructions
```python
VIDEO_ANALYSIS_SYSTEM_INSTRUCTION = """
You are an expert video content analyst specializing in educational technology content on YouTube. 

Analyze videos with focus on:
- Hook effectiveness (first 15 seconds)
- Content structure and pacing
- Visual and audio quality
- Educational value and clarity
- Audience engagement factors
- Retention optimization

Provide specific, actionable feedback with timestamps.
Be direct and constructive. Prioritize insights that impact performance metrics.
"""
```

## Economic Formulas

### ROI Calculation
```python
def calculate_roi(video: Video, metrics: VideoMetrics) -> float:
    """
    ROI = (Revenue - Cost) / Cost × 100
    """
    revenue = metrics.estimated_revenue
    cost = video.production_cost
    
    if cost == 0:
        return 0.0
    
    return ((revenue - cost) / cost) * 100
```

### Break-Even Views
```python
def calculate_breakeven_views(video: Video, cpm: Decimal) -> int:
    """
    Break-even views = (Production Cost / CPM) × 1000
    """
    return int((video.production_cost / cpm) * 1000)
```

### Efficiency Score
```python
def calculate_efficiency_score(
    video: Video,
    metrics: VideoMetrics,
    analysis: VideoAnalysis
) -> float:
    """
    Efficiency = (Engagement × Quality × Relevance) / Time Invested
    """
    engagement = metrics.engagement_rate / 100  # Normalize to 0-1
    quality = (analysis.visual_quality + analysis.audio_quality) / 20  # 0-1
    relevance = analysis.topic_clarity_score / 10  # 0-1
    time_invested = video.production_hours
    
    return (engagement * quality * relevance) / time_invested
```

### Revenue Estimation
```python
def estimate_revenue(metrics: VideoMetrics, cpm: Decimal) -> Decimal:
    """
    Estimated Revenue = (Views / 1000) × CPM
    """
    return (metrics.views / 1000) * cpm
```

## Dashboard Features

### 1. Video Performance Page
- Real-time metrics display (views, likes, comments, shares)
- Time-series graphs (views over time, engagement trend)
- Revenue tracking with ROI indicator
- Break-even visualization
- Comparison to predictions

### 2. AI Analysis Page
- Timestamped video insights
- Key moments visualization (timeline view)
- Strength/weakness breakdown
- Improvement suggestions prioritized by impact
- Visual quality heatmap

### 3. Economic Viability Page
- Production cost breakdown
- Revenue streams (ads, sponsorships, affiliates)
- ROI calculation with trend
- Efficiency scores across videos
- Cost optimization recommendations

### 4. Predictive Insights Page
- Pre-production viability assessment
- Performance predictions with confidence intervals
- Recommended topics based on historical data
- Optimal video length suggestions
- Best posting times

### 5. Comparative Analysis Page
- Side-by-side video comparison
- Pattern recognition across successful videos
- Competitor benchmarking
- Niche performance standards

## Workflow Examples

### New Video Publishing Workflow
1. User uploads video to YouTube
2. User registers video in platform with production costs
3. System triggers Gemini analysis (via Files API or YouTube URL)
4. System begins polling YouTube API for metrics
5. Dashboard displays initial analysis and predictions
6. Metrics update automatically every 6 hours (first week)
7. System compares actual performance to predictions
8. User receives insights and recommendations

### Pre-Production Analysis Workflow
1. User enters video concept description
2. System queries historical data for similar topics
3. Gemini generates viability prediction
4. System calculates expected ROI and break-even views
5. User receives go/no-go recommendation
6. User can iterate on concept based on feedback

### Batch Competitor Analysis Workflow
1. User provides 5-10 competitor YouTube URLs
2. System analyzes all videos using Gemini (batch processing)
3. System extracts common success patterns
4. System generates strategy recommendations
5. User receives comparative report

## Configuration

### Environment Variables
```bash
# Gemini API
GEMINI_API_KEY=your_gemini_api_key

# YouTube API
YOUTUBE_API_KEY=your_youtube_api_key
YOUTUBE_CLIENT_ID=your_oauth_client_id
YOUTUBE_CLIENT_SECRET=your_oauth_client_secret

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/content_economics

# Redis
REDIS_URL=redis://localhost:6379/0

# Application
SECRET_KEY=your_secret_key_for_jwt
FRONTEND_URL=http://localhost:5173
BACKEND_URL=http://localhost:8000

# Optional
SENTRY_DSN=your_sentry_dsn
POSTHOG_API_KEY=your_posthog_key
```

### Default Economic Model
```yaml
default_economic_model:
  cpm: 3.50  # USD per 1000 views
  hourly_rate: 50.00  # USD per hour
  tool_costs:
    video_editing: 20.00  # per month
    screen_recording: 0.00  # using OBS (free)
    analytics: 15.00  # per month
```

## Testing Strategy

### Unit Tests
- Gemini API client wrapper
- Economic calculations
- Schema validations
- Prediction algorithms

### Integration Tests
- YouTube API integration
- Gemini Files API upload/retrieval
- Database operations
- Celery task execution

### End-to-End Tests
- Complete video registration → analysis → metrics flow
- Dashboard user journeys
- Authentication and authorization flows

## Deployment

### Database Setup
```bash
# Run migrations
python scripts/setup_db.py

# Seed with sample data (optional)
python scripts/seed_data.py
```

### Backend Deployment
```bash
# Build and deploy API
cd apps/api
uvicorn main:app --host 0.0.0.0 --port 8000

# Start Celery worker
celery -A main.celery worker --loglevel=info

# Start Celery beat (scheduler)
celery -A main.celery beat --loglevel=info
```

### Frontend Deployment
```bash
cd apps/dashboard
npm run build
# Deploy to Vercel
vercel --prod
```

## CLI Tool

### Documentation Generator
```bash
# Generate documentation from a website
python tools/doc-generator/generate_docs.py \
  --source https://ai.google.dev/gemini-api/docs \
  --output ./docs/gemini \
  --format markdown

# Update existing documentation
python tools/doc-generator/generate_docs.py \
  --source https://ai.google.dev/gemini-api/docs \
  --output ./docs/gemini \
  --update-only
```

### Platform CLI
```bash
# Analyze a video
cep analyze --video-id abc123xyz

# Get video metrics
cep metrics --video-id abc123xyz

# Predict performance
cep predict --concept "Building an AI tool for X"

# Compare videos
cep compare --video-a abc123 --video-b def456

# Generate report
cep report --format pdf --period last_30_days
```

## Performance Considerations

### Caching Strategy
- Cache YouTube API responses for 1 hour
- Cache Gemini analysis results permanently (unless video updated)
- Cache dashboard aggregations for 15 minutes
- Use Redis for all caching

### Rate Limiting
- YouTube API: 10,000 units/day (watch quota usage)
- Gemini API: Monitor token usage and costs
- Implement exponential backoff for retries

### Optimization
- Lazy-load dashboard components
- Paginate video lists (50 per page)
- Use database indexes on frequently queried fields
- Compress API responses with gzip

## Security

### Authentication
- JWT-based authentication with refresh tokens
- YouTube OAuth 2.0 for channel access
- Encrypted token storage in database

### Data Protection
- API keys stored in environment variables
- Sensitive data encrypted at rest
- HTTPS only in production
- CORS properly configured

### API Security
- Rate limiting per user (100 requests/minute)
- Input validation on all endpoints
- SQL injection prevention (using SQLAlchemy ORM)
- XSS protection (sanitize user inputs)

## Monitoring & Observability

### Logging
- Structured logging with context
- Log levels: DEBUG (dev), INFO (prod)
- Centralized log aggregation

### Metrics
- API response times
- Gemini API token usage
- YouTube API quota usage
- Database query performance
- Celery task durations

### Alerts
- Gemini API errors
- YouTube API quota approaching limit
- Database connection issues
- Analysis failures

## Future Enhancements

### Phase 2 Features
- Thumbnail A/B testing automation
- Automated script analysis before filming
- Voice analysis (tone, pacing, clarity)
- Sentiment analysis on comments
- Competitor tracking dashboard

### Phase 3 Features
- Multi-platform support (TikTok, Instagram Reels)
- Team collaboration features
- White-label options for agencies
- Advanced ML models for prediction
- Real-time alerting (webhooks)

## Success Metrics

### Technical Metrics
- API response time: <500ms (p95)
- Video analysis completion: <2 minutes
- Prediction accuracy: ±20% of actual views
- System uptime: 99.5%

### Business Metrics
- User registration conversion: >5%
- Free-to-paid conversion: >10%
- Monthly active users: 100+ (first 6 months)
- Average videos analyzed per user: 10+
- User retention (30-day): >40%

## Documentation

See additional documentation in `/docs`:
- `API.md` - Complete API reference
- `DEPLOYMENT.md` - Deployment guides
- `SCHEMAS.md` - Data schema reference
- `DEVELOPMENT.md` - Development setup
- `GEMINI_INTEGRATION.md` - Gemini API usage patterns

## License

MIT License - See LICENSE file for details

---

**Built with**: Gemini API, FastAPI, React, PostgreSQL, Redis, and Celery

**Created by**: [Your Name/Team]

**Contact**: [Contact Information]