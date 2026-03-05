# Design Document: AI Marketer Platform

## Overview

The AI Marketer platform is a comprehensive marketing automation system that replaces traditional marketing officers for small to medium-sized businesses. The system operates through a pipeline architecture where business data flows through analysis, strategy generation, content creation, approval, and publishing stages.

The platform's core value proposition is end-to-end automation: from analyzing a business's online presence to publishing optimized content across multiple social media platforms. The MVP (Phase 1) focuses on Facebook and Instagram support with text and image generation, establishing the foundational architecture that will scale to additional platforms and content types.

### Key Design Principles

1. **Pipeline Architecture**: Data flows through distinct stages (analyze → strategize → generate → approve → publish), allowing each component to be developed, tested, and scaled independently.

2. **Platform Abstraction**: A unified interface for social media platforms enables adding new platforms without modifying core business logic.

3. **Async-First Processing**: Long-running operations (content generation, publishing) use job queues to maintain responsive user experience.

4. **Fail-Safe Defaults**: The system requires explicit user approval before publishing, preventing automated mistakes from reaching public audiences.

5. **Incremental Enhancement**: The architecture supports starting with basic features (text + images) and progressively adding capabilities (video, advanced analytics) without major refactoring.

## Architecture

### System Architecture

The platform follows a microservices-inspired architecture with clear separation between frontend, backend API, worker services, and external integrations.

```mermaid
graph TB
    subgraph "Client Layer"
        WebApp[React/Next.js Web App]
    end
    
    subgraph "API Layer"
        API[Express/FastAPI Backend]
        Auth[Authentication Service]
    end
    
    subgraph "Core Services"
        Analyzer[Business Analyzer]
        Strategy[Strategy Engine]
        ContentGen[Content Generator]
        Scheduler[Schedule Manager]
        Publisher[Publishing System]
    end
    
    subgraph "Worker Layer"
        Queue[Redis Queue]
        Workers[Background Workers]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL)]
        VectorDB[(Vector DB)]
        Cache[(Redis Cache)]
        Storage[S3 Media Storage]
    end
    
    subgraph "External Services"
        OpenAI[OpenAI/Claude API]
        ImageAI[Nano Banana]
        VideoAI[Runway API]
        SocialAPIs[Social Media APIs]
    end
    
    WebApp --> API
    API --> Auth
    API --> Analyzer
    API --> Strategy
    API --> ContentGen
    API --> Scheduler
    API --> Publisher
    
    Analyzer --> Queue
    Strategy --> Queue
    ContentGen --> Queue
    Publisher --> Queue
    
    Queue --> Workers
    Workers --> DB
    Workers --> VectorDB
    Workers --> Storage
    Workers --> OpenAI
    Workers --> ImageAI
    Workers --> VideoAI
    Workers --> SocialAPIs
    
    API --> DB
    API --> Cache
```

### Technology Stack

**Frontend**
- Framework: Next.js 14 with React 18
- Styling: TailwindCSS for utility-first styling
- State Management: React Query for server state, Zustand for client state
- Forms: React Hook Form with Zod validation

**Backend**
- Runtime: Node.js 20 with Express (alternative: Python 3.11 with FastAPI)
- API: RESTful with OpenAPI/Swagger documentation
- Authentication: JWT tokens with refresh token rotation
- Validation: Zod (Node.js) or Pydantic (Python)

**Database**
- Primary: PostgreSQL 15 for relational data
- Vector: Pinecone or Weaviate for semantic search and brand voice embeddings
- Cache: Redis 7 for session management, job queues, and rate limiting
- Storage: AWS S3 (or compatible) for media files

**AI Services**
- Text Generation: OpenAI GPT-4 or Anthropic Claude 3
- Image Generation: Nano Banana
- Video Generation: Runway Gen-2 (Phase 2+)

**Social Media APIs**
- Facebook/Instagram: Meta Graph API
- Additional platforms in Phase 2+

**Infrastructure**
- Hosting: AWS (primary), GCP or Azure (alternatives)
- Container Orchestration: Docker + Kubernetes or AWS ECS
- CI/CD: GitHub Actions
- Monitoring: DataDog or New Relic

### Component Interaction Flow

1. **Onboarding Flow**
   - User creates account → Authentication Service issues JWT
   - User provides business URL → Business Analyzer queues scraping job
   - Worker scrapes website → Extracts business data → Stores in PostgreSQL
   - Worker generates embeddings → Stores in Vector DB for brand voice
   - Strategy Engine generates initial recommendations → Presents to user

2. **Content Generation Flow**
   - Schedule Manager creates monthly calendar → Stores schedule in PostgreSQL
   - For each calendar entry → Content Generator queues generation job
   - Worker calls GPT-4 for text → Validates against platform requirements
   - Worker calls DALL-E for image → Optimizes dimensions for platform
   - Generated content stored in PostgreSQL → Media files in S3
   - Approval Workflow presents content to user

3. **Publishing Flow**
   - User approves content → Status updated in PostgreSQL
   - Scheduler monitors approved content → At scheduled time, queues publish job
   - Worker retrieves OAuth tokens → Calls platform API
   - On success → Records post URL and timestamp
   - On failure → Retries with exponential backoff → Notifies user if all retries fail

4. **Analytics Flow**
   - Background job runs every 6 hours → Fetches metrics from platform APIs
   - Stores metrics in PostgreSQL with timestamps
   - API aggregates metrics for dashboard → Caches results in Redis
   - Frontend displays real-time analytics

## Components and Interfaces

### Business Analyzer

**Responsibility**: Extract business information from websites, social media, and product catalogs to build comprehensive business profiles.

**Key Operations**:
- `analyzeWebsite(url: string): Promise<BusinessProfile>`
- `analyzeSocialMedia(platform: string, accountId: string): Promise<SocialProfile>`
- `parseProductCatalog(file: File): Promise<Product[]>`
- `generateBusinessProfile(inputs: AnalysisInputs): Promise<BusinessProfile>`

**Implementation Details**:
- Web scraping using Puppeteer or Playwright for JavaScript-heavy sites
- HTML parsing with Cheerio for static content extraction
- Social media analysis via platform APIs (read-only permissions)
- Product catalog parsing supports CSV, JSON, and Excel formats
- Generates embeddings of brand voice using OpenAI embeddings API
- Stores embeddings in Vector DB for semantic similarity matching

**Error Handling**:
- Timeout after 5 minutes for website analysis
- Fallback to manual input if scraping fails
- Validates extracted data against schema before storage

### Strategy Engine

**Responsibility**: Generate marketing strategies, recommend budget allocations, and select optimal platforms based on business profile and user goals.

**Key Operations**:
- `generateStrategy(profile: BusinessProfile, goals: MarketingGoal[]): Promise<Strategy>`
- `recommendBudgetAllocation(strategy: Strategy, totalBudget: number): Promise<BudgetAllocation>`
- `selectPlatforms(profile: BusinessProfile, goals: MarketingGoal[]): Promise<PlatformRecommendation[]>`
- `regenerateStrategy(strategyId: string, modifications: StrategyModifications): Promise<Strategy>`

**Implementation Details**:
- Uses GPT-4 with structured output for strategy generation
- Prompt engineering includes business profile, industry benchmarks, and goal alignment
- Platform selection algorithm considers: audience demographics, content type fit, competition level
- Budget allocation uses weighted scoring based on platform ROI potential
- Caches strategy recommendations in Redis for 30-day TTL

**Decision Rationale**:
- GPT-4 chosen over rule-based system for flexibility and natural language justifications
- Structured output ensures consistent JSON format for downstream processing

### Content Generator

**Responsibility**: Create platform-optimized marketing content including text, images, and videos using AI APIs.

**Key Operations**:
- `generateTextContent(prompt: ContentPrompt, platform: Platform): Promise<TextContent>`
- `generateImage(description: string, platform: Platform, brandStyle: BrandStyle): Promise<ImageContent>`
- `generateVideo(script: string, platform: Platform): Promise<VideoContent>`
- `regenerateContent(contentId: string, feedback: string): Promise<Content>`

**Implementation Details**:

**Text Generation**:
- Uses GPT-4 with platform-specific system prompts
- Includes brand voice embeddings in context for consistency
- Validates output length against platform limits (280 chars for Threads, 2200 for Facebook)
- Generates hashtags using trending analysis and brand relevance scoring
- Supports multi-language generation based on business profile language

**Image Generation**:
- Nano Banana for MVP (optimized for marketing content)
- Prompt engineering includes brand colors, style guidelines, and content context
- Post-processing: resize to platform dimensions, compress for web delivery
- Stores original and optimized versions in S3

**Video Generation** (Phase 2+):
- Runway Gen-2 API for text-to-video
- Template-based approach with customizable elements
- Generates 15-60 second videos based on platform requirements
- Includes captions using Whisper API for accessibility

**Retry Logic**:
- 3 retry attempts with exponential backoff (1s, 2s, 4s)
- Different error handling for rate limits vs. content policy violations
- Notifies user after all retries exhausted

### Schedule Manager

**Responsibility**: Generate monthly marketing calendars with optimized posting times and content distribution.

**Key Operations**:
- `generateMonthlySchedule(strategy: Strategy, month: Date): Promise<Schedule>`
- `optimizePostingTimes(platform: Platform, audienceData: AudienceData): Promise<TimeSlot[]>`
- `distributeContent(contentItems: ContentItem[], timeSlots: TimeSlot[]): Promise<ScheduledItem[]>`
- `updateSchedule(scheduleId: string, modifications: ScheduleModifications): Promise<Schedule>`

**Implementation Details**:
- Generates schedules 7 days before month start
- Posting frequency based on subscription tier and platform best practices
- Time optimization considers: platform algorithm preferences, audience timezone, historical engagement
- Content distribution balances content types (promotional, educational, engagement) across month
- Stores schedule in PostgreSQL with foreign keys to content items

**Optimization Algorithm**:
- Fetches historical engagement data from analytics
- Identifies peak engagement windows per platform
- Distributes posts to avoid clustering (minimum 4-hour spacing)
- Reserves high-traffic slots for priority content

### Publishing System

**Responsibility**: Authenticate with social media platforms and publish approved content at scheduled times.

**Key Operations**:
- `authenticatePlatform(platform: Platform, authCode: string): Promise<AuthToken>`
- `publishContent(contentId: string, platform: Platform): Promise<PublishResult>`
- `boostPost(postId: string, budget: number, targeting: AdTargeting): Promise<AdCampaign>`
- `retryFailedPublish(publishId: string): Promise<PublishResult>`

**Implementation Details**:

**Authentication**:
- OAuth 2.0 flow for Facebook/Instagram via Meta Graph API
- Stores access tokens encrypted with AES-256
- Refresh tokens automatically before expiration
- Minimum permission scopes: `pages_manage_posts`, `instagram_basic`, `instagram_content_publish`

**Publishing**:
- Monitors schedule table for approved content reaching scheduled time
- Retrieves OAuth tokens from encrypted storage
- Calls platform-specific API endpoints with retry logic
- Records post URL, platform post ID, and timestamp on success

**Platform-Specific Implementations**:
- Facebook: Graph API `/page/feed` endpoint
- Instagram: Graph API `/media` endpoint (requires Facebook Page connection)
- Future platforms: Abstract interface allows adding new implementations

**Ad Boosting**:
- Creates ad campaign via platform API
- Sets daily budget cap to prevent overspending
- Targeting parameters from strategy engine (demographics, interests, locations)
- Monitors spend and pauses campaign when budget reached

### Approval Workflow

**Responsibility**: Present generated content to users for review, editing, and approval before publishing.

**Key Operations**:
- `getContentForReview(userId: string, filters: ReviewFilters): Promise<ContentItem[]>`
- `updateContent(contentId: string, edits: ContentEdits): Promise<ContentItem>`
- `approveContent(contentIds: string[]): Promise<ApprovalResult>`
- `rejectContent(contentId: string, reason: string): Promise<RegenerationJob>`

**Implementation Details**:
- Real-time UI updates using WebSocket or Server-Sent Events
- Preserves original AI-generated version for comparison (stores both in database)
- Bulk operations support selecting multiple items for approval
- Notifications sent 24 hours before scheduled publish time if content unapproved
- Edit history tracked for audit trail

**UI Components**:
- Calendar view showing all scheduled content
- Card view with preview of text, image, and platform
- Side-by-side comparison of original vs. edited versions
- Inline editing for text with character count validation
- Image replacement via upload or regeneration

### Analytics Service

**Responsibility**: Collect, aggregate, and present performance metrics from social media platforms.

**Key Operations**:
- `fetchPlatformMetrics(platform: Platform, postIds: string[]): Promise<Metrics[]>`
- `aggregateMetrics(brandId: string, dateRange: DateRange): Promise<AggregatedMetrics>`
- `generateReport(brandId: string, period: ReportPeriod): Promise<Report>`
- `calculateTrends(current: Metrics, previous: Metrics): Promise<Trends>`

**Implementation Details**:
- Background job runs every 6 hours to fetch latest metrics
- Stores time-series data in PostgreSQL with indexes on timestamp and post_id
- Metrics collected: reach, impressions, clicks, likes, comments, shares, saves
- Aggregation queries cached in Redis for 1-hour TTL
- Trend calculation compares current period to previous period (week-over-week, month-over-month)

**Report Generation**:
- Monthly reports generated automatically on 1st of each month
- PDF export using Puppeteer to render HTML report
- Includes: top-performing posts, engagement trends, platform comparison, ROI analysis
- Stored in S3 and linked in user dashboard

## Data Models

### Core Entities

**User**
```typescript
interface User {
  id: string;
  email: string;
  passwordHash: string;
  subscriptionTier: 'starter' | 'professional' | 'enterprise';
  subscriptionStatus: 'active' | 'cancelled' | 'past_due';
  createdAt: Date;
  updatedAt: Date;
}
```

**Brand**
```typescript
interface Brand {
  id: string;
  userId: string;
  name: string;
  websiteUrl: string;
  industry: string;
  targetAudience: string;
  brandVoice: string;
  brandColors: string[];
  logoUrl: string;
  createdAt: Date;
  updatedAt: Date;
}
```

**BusinessProfile**
```typescript
interface BusinessProfile {
  id: string;
  brandId: string;
  products: Product[];
  services: Service[];
  valueProposition: string;
  competitors: string[];
  uniqueSellingPoints: string[];
  voiceEmbedding: number[]; // Vector for semantic similarity
  analysisCompletedAt: Date;
}
```

**Strategy**
```typescript
interface Strategy {
  id: string;
  brandId: string;
  goals: MarketingGoal[];
  platforms: PlatformRecommendation[];
  budgetAllocation: BudgetAllocation;
  contentMix: ContentMix;
  justification: string;
  createdAt: Date;
  validUntil: Date;
}
```

**MarketingGoal**
```typescript
interface MarketingGoal {
  type: 'traffic_growth' | 'brand_awareness' | 'sales_conversion' | 'product_highlight';
  priority: number; // 1-5
  targetMetric: string;
  targetValue: number;
}
```

**Schedule**
```typescript
interface Schedule {
  id: string;
  brandId: string;
  month: Date;
  items: ScheduledItem[];
  status: 'draft' | 'active' | 'completed';
  createdAt: Date;
}
```

**ScheduledItem**
```typescript
interface ScheduledItem {
  id: string;
  scheduleId: string;
  contentId: string;
  platform: Platform;
  scheduledTime: Date;
  status: 'pending_generation' | 'pending_approval' | 'approved' | 'published' | 'failed';
  publishedAt?: Date;
  publishedUrl?: string;
}
```

**ContentItem**
```typescript
interface ContentItem {
  id: string;
  brandId: string;
  platform: Platform;
  type: 'text' | 'image' | 'video' | 'carousel';
  textContent: TextContent;
  mediaContent: MediaContent[];
  originalVersion?: ContentItem; // Reference to AI-generated version before edits
  status: 'generated' | 'edited' | 'approved' | 'rejected';
  createdAt: Date;
  updatedAt: Date;
}
```

**TextContent**
```typescript
interface TextContent {
  body: string;
  hashtags: string[];
  mentions: string[];
  links: string[];
  characterCount: number;
}
```

**MediaContent**
```typescript
interface MediaContent {
  id: string;
  type: 'image' | 'video';
  url: string;
  thumbnailUrl?: string;
  dimensions: { width: number; height: number };
  fileSize: number;
  generationPrompt: string;
  platform: Platform;
}
```

**PlatformConnection**
```typescript
interface PlatformConnection {
  id: string;
  brandId: string;
  platform: Platform;
  platformAccountId: string;
  platformAccountName: string;
  accessToken: string; // Encrypted
  refreshToken: string; // Encrypted
  tokenExpiresAt: Date;
  permissions: string[];
  connectedAt: Date;
  lastUsedAt: Date;
}
```

**PublishResult**
```typescript
interface PublishResult {
  id: string;
  scheduledItemId: string;
  platform: Platform;
  success: boolean;
  platformPostId?: string;
  platformPostUrl?: string;
  errorMessage?: string;
  retryCount: number;
  publishedAt?: Date;
}
```

**Metrics**
```typescript
interface Metrics {
  id: string;
  publishResultId: string;
  platform: Platform;
  reach: number;
  impressions: number;
  clicks: number;
  likes: number;
  comments: number;
  shares: number;
  saves: number;
  engagementRate: number;
  fetchedAt: Date;
}
```

**AdCampaign**
```typescript
interface AdCampaign {
  id: string;
  publishResultId: string;
  platform: Platform;
  platformCampaignId: string;
  budget: number;
  spent: number;
  targeting: AdTargeting;
  status: 'active' | 'paused' | 'completed' | 'failed';
  startedAt: Date;
  endedAt?: Date;
}
```

### Database Schema Considerations

**Indexes**:
- `users.email` (unique)
- `brands.userId` (for multi-brand queries)
- `scheduled_items.scheduledTime` (for publishing queue)
- `scheduled_items.status` (for filtering pending approvals)
- `metrics.publishResultId` (for analytics queries)
- `metrics.fetchedAt` (for time-series queries)

**Relationships**:
- User → Brand (one-to-many, cascade delete)
- Brand → BusinessProfile (one-to-one)
- Brand → Strategy (one-to-many)
- Brand → Schedule (one-to-many)
- Schedule → ScheduledItem (one-to-many, cascade delete)
- ScheduledItem → ContentItem (many-to-one)
- ScheduledItem → PublishResult (one-to-one)
- PublishResult → Metrics (one-to-many)
- PublishResult → AdCampaign (one-to-one, optional)

**Partitioning**:
- Metrics table partitioned by month for efficient time-range queries
- Archived schedules moved to cold storage after 6 months


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, I identified several areas of redundancy:

1. **Image dimension properties (5.1 and 5.3)**: Both test that images match platform aspect ratios. These can be combined into a single comprehensive property.

2. **Budget allocation properties (2.2 and 10.2)**: Both relate to budget allocation, but 2.2 is about strategy-level allocation while 10.2 is about ad campaign budget matching strategy. These are distinct and both valuable.

3. **Data isolation properties (15.2 and 15.4)**: Both test that brand data doesn't mix. 15.4 is more specific about query isolation, which subsumes the general separation in 15.2.

4. **Authentication and token properties (11.2, 11.3, 18.2)**: These test different aspects (encryption, expiration, at-rest encryption) and are all valuable for security.

5. **Retry properties (5.4, 9.3, 9.5)**: These test retry logic in different contexts (image generation vs. publishing). Both are valuable as they test different components.

After reflection, I'm consolidating 5.1 and 5.3 into a single property, and 15.2 into 15.4. All other properties provide unique validation value.

### Property 1: Business Information Extraction

*For any* valid HTML document containing business information, the Business_Analyzer should extract all present fields (products, services, brand identity) into the corresponding BusinessProfile fields.

**Validates: Requirements 1.1**

### Property 2: Social Media Analysis Completeness

*For any* social media API response containing content and engagement data, the Business_Analyzer should extract both content patterns and audience engagement metrics into the SocialProfile.

**Validates: Requirements 1.2**

### Property 3: Product Catalog Parsing

*For any* valid product catalog file (CSV, JSON, or Excel format), the Business_Analyzer should parse all product records with their details, pricing, and categories.

**Validates: Requirements 1.3**

### Property 4: Extraction Failure Fallback

*For any* website URL where required information cannot be extracted, the system should prompt for manual input rather than failing or proceeding with incomplete data.

**Validates: Requirements 1.5**

### Property 5: Strategy Goal Alignment

*For any* business profile and set of marketing goals, the generated strategy should reference all specified goals in its recommendations.

**Validates: Requirements 2.1**

### Property 6: Budget Allocation Completeness

*For any* total budget and set of selected platforms, the sum of individual platform budget allocations should equal the total budget.

**Validates: Requirements 2.2**

### Property 7: Platform Selection Validity

*For any* generated strategy, all selected platforms should be from the valid set of supported platforms (Facebook, Instagram, Threads, TikTok, RedNote).

**Validates: Requirements 2.3**

### Property 8: Platform Justification Completeness

*For any* generated strategy with selected platforms, each platform selection should have an associated non-empty justification string.

**Validates: Requirements 2.4**

### Property 9: Calendar Date Validity

*For any* generated monthly schedule for a target month, all scheduled dates should fall within that target month.

**Validates: Requirements 3.1**

### Property 10: Post Distribution Spacing

*For any* generated schedule, no two posts should be scheduled within 4 hours of each other on the same platform.

**Validates: Requirements 3.2**

### Property 11: Optimal Time Window Selection

*For any* scheduled post, the posting time should fall within the platform-specific optimal engagement windows.

**Validates: Requirements 3.3**

### Property 12: Multi-Goal Content Balance

*For any* schedule generated with multiple marketing goals, the calendar should include at least one content item for each goal type.

**Validates: Requirements 3.4**

### Property 13: Schedule Generation Timing

*For any* generated schedule for month M, the schedule creation date should be at least 7 days before the first day of month M.

**Validates: Requirements 3.5**

### Property 14: Platform-Appropriate Content

*For any* generated text content for a specific platform, the content should meet that platform's content requirements (format, style, conventions).

**Validates: Requirements 4.1**

### Property 15: Content Length Constraints

*For any* platform and generated text content, the content length should not exceed the platform's maximum character limit.

**Validates: Requirements 4.2**

### Property 16: Hashtag Inclusion

*For any* generated text content, the content should include at least one hashtag.

**Validates: Requirements 4.3**

### Property 17: Brand Voice Consistency

*For any* two pieces of content generated for the same brand, their semantic similarity (measured by embedding cosine similarity) should exceed a minimum threshold (e.g., 0.7).

**Validates: Requirements 4.4**

### Property 18: Content Language Consistency

*For any* generated content and its associated business profile, the content language should match the business profile's detected language.

**Validates: Requirements 4.5**

### Property 19: Image Aspect Ratio Compliance

*For any* platform and generated image, the image aspect ratio should match the platform's required aspect ratio within a tolerance (e.g., 1:1 for Instagram, 9:16 for TikTok).

**Validates: Requirements 5.1, 5.3**

### Property 20: Image Generation Retry Logic

*For any* image generation request that fails, the system should retry exactly 3 times before notifying the user.

**Validates: Requirements 5.4**

### Property 21: Video Generation Tier Gating

*For any* subscription tier and video generation request, video generation should only succeed if the tier includes video generation capability.

**Validates: Requirements 6.1**

### Property 22: Video Duration Constraints

*For any* platform and generated video, the video duration should be between 15 and 60 seconds and within the platform's specific requirements.

**Validates: Requirements 6.2**

### Property 23: Video Caption Inclusion

*For any* generated video, the video metadata should include caption data for accessibility.

**Validates: Requirements 6.3**

### Property 24: Video Format Compliance

*For any* platform and generated video, the video format and resolution should match the platform's specifications.

**Validates: Requirements 6.4**

### Property 25: Content Approval Status

*For any* content item after generation completes, the status should be set to 'pending_approval'.

**Validates: Requirements 7.1**

### Property 26: Edit Persistence

*For any* content item and edit operation, the edited content should reflect the changes when retrieved.

**Validates: Requirements 7.2**

### Property 27: Original Version Preservation

*For any* content item that has been edited, the original AI-generated version should remain accessible via the originalVersion reference.

**Validates: Requirements 7.3**

### Property 28: Approval Deadline Identification

*For any* content item with scheduled time within 24 hours and status not 'approved', the item should be identified as requiring urgent approval.

**Validates: Requirements 7.4**

### Property 29: Approval Requirement Enforcement

*For any* content item, publishing should only be possible if the item status is 'approved'.

**Validates: Requirements 8.1**

### Property 30: Bulk Approval Operation

*For any* set of content items and bulk approval operation, all items in the set should have their status updated to 'approved'.

**Validates: Requirements 8.2**

### Property 31: Approval Deadline Notification

*For any* content item scheduled within 24 hours without approval, a notification should be sent to the user.

**Validates: Requirements 8.3**

### Property 32: Rejection Triggers Regeneration

*For any* content item that is rejected, a regeneration job should be created for that item.

**Validates: Requirements 8.4**

### Property 33: Scheduled Publishing Trigger

*For any* approved content item that reaches its scheduled time, a publish operation should be triggered for the designated platform.

**Validates: Requirements 9.1**

### Property 34: Authenticated Publishing

*For any* publish request to a platform, the request should include a valid authentication token for that platform.

**Validates: Requirements 9.2**

### Property 35: Publishing Retry with Exponential Backoff

*For any* publishing operation that fails, the system should retry exactly 3 times with exponentially increasing delays (e.g., 1s, 2s, 4s).

**Validates: Requirements 9.3**

### Property 36: Publish Result Recording

*For any* successful publishing operation, a PublishResult record should be created with the platform post URL and timestamp.

**Validates: Requirements 9.4**

### Property 37: Publish Failure Handling

*For any* publishing operation where all 3 retry attempts fail, the content item status should be set to 'failed' and a user notification should be sent.

**Validates: Requirements 9.5**

### Property 38: Ad Boosting Triggers Campaign Creation

*For any* content item with ad boosting enabled, publishing should trigger creation of a paid ad campaign on the target platform.

**Validates: Requirements 10.1**

### Property 39: Ad Budget Matches Strategy

*For any* created ad campaign, the campaign budget should match the budget allocated for that platform in the strategy.

**Validates: Requirements 10.2**

### Property 40: Ad Targeting from Business Profile

*For any* created ad campaign, the targeting parameters should be derived from the business profile and marketing goals.

**Validates: Requirements 10.3**

### Property 41: Ad Budget Enforcement

*For any* active ad campaign, when the spent amount reaches the allocated budget, the campaign should be paused.

**Validates: Requirements 10.4**

### Property 42: Ad Campaign Performance Reporting

*For any* completed ad campaign, performance metrics should be recorded and available to the user.

**Validates: Requirements 10.5**

### Property 43: OAuth 2.0 Authentication

*For any* platform that supports OAuth 2.0, the authentication flow should follow the OAuth 2.0 specification.

**Validates: Requirements 11.1**

### Property 44: Token Encryption at Rest

*For any* stored authentication token, the token should be encrypted (not stored in plaintext).

**Validates: Requirements 11.2**

### Property 45: Token Expiration Handling

*For any* authentication token that has expired, attempting to use it should trigger a re-authentication prompt to the user.

**Validates: Requirements 11.3**

### Property 46: Minimum Permission Scopes

*For any* OAuth authentication request, the requested permission scopes should be limited to the minimum required set for that platform.

**Validates: Requirements 11.4**

### Property 47: Platform Access Revocation

*For any* platform connection, when the user revokes access, the stored tokens should be deleted and further API calls should be prevented.

**Validates: Requirements 11.5**

### Property 48: Platform Support Completeness

*For any* platform from the set {Facebook, Instagram, Threads, TikTok, RedNote}, the system should recognize and support operations for that platform.

**Validates: Requirements 12.1**

### Property 49: Multi-Platform Content Variations

*For any* content item where multiple platforms are connected, platform-specific variations should be generated for each connected platform.

**Validates: Requirements 12.2**

### Property 50: Cross-Platform Posting Coordination

*For any* content scheduled across multiple platforms, the posting times should be coordinated with appropriate spacing to maximize reach.

**Validates: Requirements 12.3**

### Property 51: Unified Analytics Aggregation

*For any* analytics query for a brand with multiple connected platforms, the results should include data from all connected platforms.

**Validates: Requirements 12.4**

### Property 52: Platform Limit Enforcement

*For any* user with a subscription tier that limits platform count, the system should prevent connecting more platforms than the tier allows.

**Validates: Requirements 12.5**

### Property 53: Subscription Tier Recognition

*For any* subscription tier from the set {Starter, Professional, Enterprise}, the system should recognize and handle that tier type.

**Validates: Requirements 13.1**

### Property 54: Feature Gating by Tier

*For any* feature with tier restrictions, the feature should only be accessible to users with appropriate subscription tiers.

**Validates: Requirements 13.2**

### Property 55: Immediate Upgrade Feature Access

*For any* user who upgrades their subscription tier, previously restricted features should become immediately accessible.

**Validates: Requirements 13.3**

### Property 56: Downgrade Feature Retention

*For any* user who downgrades their subscription tier, premium features should remain accessible until the end of the current billing period.

**Validates: Requirements 13.4**

### Property 57: Tier Feature Comparison Data

*For any* subscription tier, feature comparison data should exist and be retrievable for display.

**Validates: Requirements 13.5**

### Property 58: Metrics Collection on Publish

*For any* published content item, engagement metrics should be collected from the platform and stored.

**Validates: Requirements 14.1**

### Property 59: Metrics Completeness

*For any* metrics record, it should include all required fields: reach, impressions, clicks, likes, comments, and shares.

**Validates: Requirements 14.2**

### Property 60: Trend Calculation Accuracy

*For any* two time periods (current and previous), trend calculations should correctly compare the metrics between the periods.

**Validates: Requirements 14.3**

### Property 61: Monthly Report Generation

*For any* completed month with published content, a performance report should be generated summarizing the campaign results.

**Validates: Requirements 14.4**

### Property 62: Analytics Refresh Frequency

*For any* published content, metrics should be refreshed at intervals of 6 hours or less.

**Validates: Requirements 14.5**

### Property 63: Multi-Brand Creation by Tier

*For any* subscription tier that includes multi-brand support, users should be able to create multiple brand profiles.

**Validates: Requirements 15.1**

### Property 64: Brand Data Isolation

*For any* query for brand A's data, the results should never include data belonging to brand B.

**Validates: Requirements 15.2, 15.4**

### Property 65: Brand Context Switching

*For any* user switching from brand A to brand B, the switch should succeed without requiring re-authentication.

**Validates: Requirements 15.3**

### Property 66: Cross-Brand Analytics Aggregation

*For any* user managing multiple brands, aggregate analytics queries should include data from all of the user's brands.

**Validates: Requirements 15.5**

### Property 67: Content Validation Against Platform Requirements

*For any* generated text content and target platform, the content should pass validation against the platform's requirements.

**Validates: Requirements 16.1**

### Property 68: Content Parsing Completeness

*For any* text content, parsing should extract all components: body text, hashtags, mentions, and links.

**Validates: Requirements 16.2**

### Property 69: Content Formatting Compliance

*For any* parsed content and target platform, formatting should produce output that meets the platform's specifications.

**Validates: Requirements 16.3**

### Property 70: Content Round-Trip Property

*For any* valid content item, parsing then formatting then parsing should produce an equivalent content structure: parse(format(parse(content))) ≡ parse(content).

**Validates: Requirements 16.4**

### Property 71: Content Length Error Reporting

*For any* content that exceeds the target platform's character limit, the parser should return an error with the actual character count.

**Validates: Requirements 16.5**

### Property 72: Error Logging Completeness

*For any* error encountered by any component, an error log entry should be created with timestamp and context information.

**Validates: Requirements 17.1**

### Property 73: API Failure Queuing

*For any* publishing operation where the platform API is unavailable, the content item should be queued for retry.

**Validates: Requirements 17.2**

### Property 74: Generation Failure Notification

*For any* content generation operation that fails, a notification should be sent to the user with retry and skip options.

**Validates: Requirements 17.3**

### Property 75: Platform Failure Isolation

*For any* platform that becomes unavailable, operations for other platforms should continue functioning normally.

**Validates: Requirements 17.4**

### Property 76: Automatic Recovery After Error Resolution

*For any* queued items waiting due to errors, when the error condition is resolved, the items should automatically be processed.

**Validates: Requirements 17.5**

### Property 77: TLS 1.3 Transport Encryption

*For any* data transmission between client and server, the connection should use TLS 1.3 or higher.

**Validates: Requirements 18.1**

### Property 78: Sensitive Data Encryption at Rest

*For any* sensitive data field (authentication tokens, payment information), the stored value should be encrypted.

**Validates: Requirements 18.2**

### Property 79: Data Export Completeness

*For any* user data export request, the exported data should include all user data in a machine-readable format (JSON or CSV).

**Validates: Requirements 18.4**

### Property 80: Account Deletion Data Removal

*For any* user account deletion request, all associated user data should be permanently deleted within 30 days.

**Validates: Requirements 18.5**

### Property 81: Onboarding Skip Functionality

*For any* onboarding step, users should be able to skip the step and still proceed to the main dashboard.

**Validates: Requirements 19.4**

### Property 82: Progress Indicator During Generation

*For any* long-running schedule generation operation, progress updates should be sent to the client at regular intervals.

**Validates: Requirements 20.3**


## Error Handling

### Error Categories

The system handles four primary categories of errors:

1. **User Input Errors**: Invalid data provided by users (malformed URLs, invalid file formats, missing required fields)
2. **External Service Errors**: Failures from third-party APIs (AI services, social media platforms, payment processors)
3. **System Errors**: Internal failures (database connection issues, out of memory, disk full)
4. **Business Logic Errors**: Violations of business rules (budget exceeded, tier limits reached, invalid state transitions)

### Error Handling Strategies

**User Input Errors**
- Validate all inputs at API boundary using Zod/Pydantic schemas
- Return 400 Bad Request with detailed error messages
- Frontend displays validation errors inline with form fields
- No retry logic (user must correct input)

**External Service Errors**
- Implement circuit breaker pattern for AI API calls (open after 5 consecutive failures)
- Exponential backoff for retries: 1s, 2s, 4s delays
- Maximum 3 retry attempts before marking operation as failed
- Fallback strategies:
  - AI text generation: Use cached similar content or prompt user for manual input
  - Image generation: Retry with simplified prompt or use stock images
  - Social media APIs: Queue for later retry when service recovers
- Log all external errors with request/response details for debugging

**System Errors**
- Database connection pool with automatic reconnection
- Graceful degradation: Read-only mode if database writes fail
- Health check endpoints for monitoring (liveness and readiness probes)
- Automatic alerting for critical errors (PagerDuty/Opsgenie integration)
- Transaction rollback for partial failures to maintain data consistency

**Business Logic Errors**
- Validate state transitions before executing operations
- Return 422 Unprocessable Entity for business rule violations
- Clear error messages explaining the constraint and how to resolve
- Audit log for all business rule violations

### Error Response Format

All API errors follow a consistent JSON structure:

```json
{
  "error": {
    "code": "CONTENT_TOO_LONG",
    "message": "Content exceeds platform character limit",
    "details": {
      "platform": "threads",
      "maxLength": 280,
      "actualLength": 342
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}
```

### Retry Logic Implementation

**Publishing Retry**
```typescript
async function publishWithRetry(
  content: ContentItem,
  platform: Platform,
  maxRetries: number = 3
): Promise<PublishResult> {
  let lastError: Error;
  
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      const result = await platformAPI.publish(content, platform);
      return { success: true, ...result };
    } catch (error) {
      lastError = error;
      
      // Don't retry on client errors (4xx)
      if (error.statusCode >= 400 && error.statusCode < 500) {
        break;
      }
      
      // Exponential backoff
      if (attempt < maxRetries - 1) {
        await sleep(Math.pow(2, attempt) * 1000);
      }
    }
  }
  
  // All retries failed
  await notifyUser(content.brandId, {
    type: 'PUBLISH_FAILED',
    contentId: content.id,
    error: lastError.message
  });
  
  return { success: false, error: lastError };
}
```

### Monitoring and Alerting

**Metrics to Track**:
- Error rate by category and component
- External API latency and failure rate
- Queue depth for background jobs
- Database connection pool utilization
- Memory and CPU usage per service

**Alert Thresholds**:
- Error rate > 5% for 5 minutes → Warning
- Error rate > 10% for 5 minutes → Critical
- Queue depth > 1000 items → Warning
- Database connection pool > 80% → Warning
- Any service health check failure → Critical

### Data Consistency

**Transaction Boundaries**:
- Content generation: Single transaction for content + media records
- Publishing: Separate transactions for publish attempt and result recording
- Analytics: Batch inserts with transaction per batch

**Idempotency**:
- All API endpoints support idempotency keys for safe retries
- Publishing operations check for existing platform post ID before creating new post
- Payment operations use Stripe's idempotency keys

**Eventual Consistency**:
- Analytics data may lag up to 6 hours (acceptable for reporting use case)
- Cross-brand aggregations computed asynchronously
- Cache invalidation uses TTL + event-based invalidation for critical paths

## Testing Strategy

### Testing Approach

The AI Marketer platform requires a comprehensive testing strategy that combines unit tests, property-based tests, integration tests, and end-to-end tests. Given the complexity of AI-generated content and multi-platform integrations, we emphasize property-based testing for core business logic and integration testing for external service interactions.

### Unit Testing

**Scope**: Individual functions and components in isolation

**Framework**: 
- Node.js: Jest or Vitest
- Python: pytest

**Coverage Targets**:
- Utility functions: 100%
- Business logic: 90%
- API handlers: 80%

**Focus Areas**:
- Input validation logic
- Data transformation functions
- Error handling paths
- Edge cases (empty inputs, boundary values, null handling)

**Example Unit Tests**:
- Content parser correctly extracts hashtags from text
- Budget allocation sums to total budget for specific examples
- Date validation rejects invalid date formats
- Platform-specific formatters produce correct output for known inputs

**Unit Test Balance**:
Unit tests are valuable for specific examples and edge cases, but we avoid writing too many unit tests for scenarios that property-based tests cover comprehensively. Unit tests should focus on:
- Concrete examples that demonstrate correct behavior
- Integration points between components
- Specific edge cases and error conditions
- Mocking external dependencies

### Property-Based Testing

**Scope**: Universal properties that should hold for all valid inputs

**Framework**:
- Node.js: fast-check
- Python: Hypothesis

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Seed-based reproducibility for failed test cases
- Shrinking enabled to find minimal failing examples

**Tag Format**:
Each property test must include a comment referencing the design document property:
```typescript
// Feature: ai-marketer, Property 70: Content Round-Trip Property
test('content parsing round-trip preserves structure', () => {
  fc.assert(
    fc.property(contentItemArbitrary, (content) => {
      const parsed1 = parseContent(content);
      const formatted = formatContent(parsed1);
      const parsed2 = parseContent(formatted);
      expect(parsed1).toEqual(parsed2);
    }),
    { numRuns: 100 }
  );
});
```

**Property Test Implementation**:
Each correctness property from the design document must be implemented as a single property-based test. The test should:
1. Generate random valid inputs using the PBT library's generators
2. Execute the operation under test
3. Assert the property holds for the generated inputs
4. Include the property reference tag in a comment

**Generators**:
Custom generators for domain objects:
- `businessProfileArbitrary`: Random business profiles with valid data
- `contentItemArbitrary`: Random content items for various platforms
- `scheduleArbitrary`: Random monthly schedules with valid dates
- `strategyArbitrary`: Random strategies with valid goals and budgets

**Priority Properties** (implement first):
1. Property 70: Content round-trip (parse → format → parse)
2. Property 6: Budget allocation completeness (sum equals total)
3. Property 29: Approval requirement enforcement (no publish without approval)
4. Property 15: Content length constraints (within platform limits)
5. Property 64: Brand data isolation (no cross-brand data leakage)

### Integration Testing

**Scope**: Interactions between components and external services

**Framework**: Same as unit tests, with test containers for dependencies

**Test Environment**:
- Docker Compose for local testing
- Test containers for PostgreSQL, Redis
- Mock servers for external APIs (Prism for OpenAPI mocks)

**Focus Areas**:
- Database operations (CRUD, transactions, rollbacks)
- Queue operations (enqueue, dequeue, retry)
- External API integrations (with mocked responses)
- Authentication flows (OAuth, JWT)

**Mock Strategy**:
- AI APIs: Pre-recorded responses for deterministic testing
- Social media APIs: Mock server with configurable responses
- Payment APIs: Stripe test mode with test cards

**Example Integration Tests**:
- Content generation flow: Strategy → Schedule → Content → Approval
- Publishing flow: Approved content → Queue → Publish → Record result
- Analytics flow: Fetch metrics → Store → Aggregate → Display
- Multi-brand isolation: Create brands → Verify data separation

### End-to-End Testing

**Scope**: Complete user workflows through the UI

**Framework**: Playwright or Cypress

**Test Scenarios**:
1. **Onboarding Flow**: Sign up → Connect platform → Analyze business → Generate strategy
2. **Content Creation**: View schedule → Review content → Edit → Approve → Publish
3. **Analytics Review**: View dashboard → Filter by date → Export report
4. **Multi-Brand Management**: Create brand → Switch context → Verify isolation

**Test Data**:
- Seed database with test accounts for each subscription tier
- Pre-generated content for consistent UI testing
- Mock external API responses for reliability

**Visual Regression**:
- Percy or Chromatic for screenshot comparison
- Test critical UI components (dashboard, content editor, analytics charts)

### Performance Testing

**Scope**: System behavior under load

**Framework**: k6 or Artillery

**Test Scenarios**:
1. **Load Test**: 100 concurrent users browsing and editing content
2. **Stress Test**: Gradually increase load until system degrades
3. **Spike Test**: Sudden traffic spike (10x normal load)
4. **Endurance Test**: Sustained load for 24 hours

**Performance Targets**:
- API response time: p95 < 500ms, p99 < 1s
- Dashboard load time: < 2s
- Content generation: < 3 minutes per item
- Publishing: < 10s per platform

**Monitoring During Tests**:
- CPU and memory usage
- Database query performance
- External API latency
- Queue depth and processing rate

### Security Testing

**Scope**: Vulnerability assessment and penetration testing

**Tools**:
- OWASP ZAP for automated scanning
- Snyk for dependency vulnerability scanning
- Manual penetration testing quarterly

**Focus Areas**:
- SQL injection prevention (parameterized queries)
- XSS prevention (input sanitization, CSP headers)
- CSRF protection (tokens for state-changing operations)
- Authentication bypass attempts
- Authorization checks (vertical and horizontal privilege escalation)
- Rate limiting effectiveness
- Token encryption verification

### Test Data Management

**Synthetic Data Generation**:
- Faker.js for realistic test data
- Custom generators for domain-specific data
- Anonymized production data for staging (with PII removed)

**Test Database**:
- Separate database per test suite for isolation
- Database migrations tested in CI/CD pipeline
- Seed scripts for common test scenarios

**Cleanup**:
- Automatic cleanup after each test
- Periodic cleanup of test accounts in staging
- No test data in production

### Continuous Integration

**CI Pipeline** (GitHub Actions):
1. Lint and format check
2. Unit tests (parallel execution)
3. Property-based tests (parallel execution)
4. Integration tests (sequential, with test containers)
5. Build Docker images
6. Security scanning
7. Deploy to staging

**Test Execution Time Targets**:
- Unit + property tests: < 5 minutes
- Integration tests: < 10 minutes
- E2E tests: < 15 minutes
- Total CI pipeline: < 30 minutes

**Quality Gates**:
- All tests must pass
- Code coverage > 80%
- No high-severity security vulnerabilities
- No linting errors

### Testing External Integrations

**AI API Testing**:
- Record real API responses for regression testing
- Test with various prompt types and edge cases
- Monitor API costs during testing (use cheaper models when possible)
- Validate response format and content quality

**Social Media API Testing**:
- Use platform test accounts and sandbox environments
- Test OAuth flow with mock authorization server
- Verify API request format and parameters
- Test rate limiting and error handling

**Payment API Testing**:
- Stripe test mode with test card numbers
- Test successful payments, failures, and refunds
- Verify webhook handling
- Test subscription lifecycle (create, upgrade, downgrade, cancel)

### Test Maintenance

**Regular Activities**:
- Review and update test data quarterly
- Remove obsolete tests when features change
- Update mocks when external APIs change
- Refactor tests to reduce duplication

**Test Documentation**:
- README in test directory explaining setup
- Comments explaining complex test scenarios
- Property test tags linking to design document
- Integration test diagrams showing component interactions

