# UFC Viral Prediction App — Technical Implementation Plan

## Context

Building a **social prediction app for UFC fans** (not traditional fantasy). Users compete by predicting fight outcomes with real-time leaderboards, viral shareable cards, and identity-based engagement (Fight IQ ratings, tiers, accuracy stats).

**Core Loop**: Pick fighters → lock predictions → watch fights → see live leaderboard → share results on social media → build reputation.

---

## Product Vision (APPROVED) ✅

### Core Thesis

**"Will UFC fans share prediction receipts socially?"**

This app is **not a fantasy platform**—it's a **social conversation tool** where ego, identity, and accountability drive engagement.

### Primary Format

**Quick-entry prediction modes per UFC card**

- Users create lightweight picks for upcoming events
- Multiple contest formats (not just full-card)
- Predictions locked at walkout time (prevents prelim gaming)
- Immutable receipts (no deletion, accountability + memes)
- Confidence levels per pick (1-5 stars)
- Live scoring during events
- Public leaderboards + streak tracking
- Emotionally charged shareable cards

### Quick-Entry Prediction Modes (Low Friction Onboarding)

**MVP: ONLY launch with these 3 modes to avoid complexity:**

- **Lock of the Night** (pick 1 fight, high confidence)
- **Pick 3** (select any 3 fights from card)
- **Full Card Challenge** (all fights, high reward)

**NOT in MVP** (can add Phase 2):

- Biggest Upset (redundant with Pick 3)
- Main Event Only (niche, fragments users)
- Parlay Streaks (separate system, too complex)

**Why 3 modes?**

- Concentrated user participation (everyone on same leaderboards)
- Simpler UX for onboarding
- Easier scoring/validation logic
- Prevents user fragmentation
- Expand modes later once core loop is proven

### Real Competitors (NOT DraftKings)

**ACTUAL competitors**:

- Twitter/X fight discourse
- Reddit predictions
- Tapology comments
- Discord communities
- Group chats

**Insight**: Conversation IS the product. Build for reactions, arguments, flexing, reputation, receipts.

### Viral Mechanics

- **Receipts**: Predictions locked at walkout (immutable accountability + memes)
- **Public Identity**: Fight IQ tier, streak counters, accuracy stats
- **Emotionally Charged Cards**:
  - "ONLY 4% PICKED THIS UPSET"
  - "YOU CALLED THE ROUND 2 KO"
  - "PERFECT MAIN CARD"
  - "FRAUD WATCH 🚨"
  - "YOUR CARD COLLAPSED IN THE CO-MAIN"
- **Streak Addiction**: Upset streak, finish streak, perfect pick streak
- **Anti-Copying**: Hide other predictions until lock (prevent consensus cloning)
- **Live Event Energy**: Fight night page feels chaotic, reactive, alive
  - Green/red rank animations
  - Live rank jumps
  - "87% of users got this wrong"
  - Confidence collapses
- **Cold Start Content**:
  - Seeded community predictions (staff/analyst picks)
  - AI-generated hot takes
  - Featured "trending" picks
  - Fake-but-clearly-labeled analyst bots
  - App feels alive even with 20 users

---

## Scoring System (FINAL) ✅

### Base Points

**Correct Winner Pick = 10 points**

### Odds Multiplier (Softened Model)

Balances favorites and underdogs without breaking leaderboards.

#### Favorites Formula

```
Base × (100 / (abs(odds) + 100))
-300 odds → 10 × (100/400) = 2.5 pts
-150 odds → 10 × (100/250) = 4.0 pts
-110 odds → 10 × (100/210) = 4.8 pts
```

#### Underdogs Formula (Capped at 2.2x Max)

```
Base × MIN(2.2, 1 + odds/300)
+150 odds → 10 × 1.5 = 15.0 pts
+250 odds → 10 × 1.83 = 18.3 pts
+400 odds → 10 × 2.2 = 22.0 pts (capped, not 23.3)
```

**Why cap at 2.2x?**

- Prevents long-term leaderboard metagaming (reckless underdog spam)
- Sports prediction apps always hit this: underdogs dominate if uncapped
- Balances volatility: favorites still viable, underdogs lucrative but not dominant
- Maintains competitive integrity

### Finish Bonuses

- **KO/TKO**: +5 pts
- **Submission**: +6 pts (rarer, more predictive value)
- **Decision**: +2 pts
- **Correct Round Prediction**: +10 pts (high viral potential)
- **Fight of the Night**: +8 pts
- **Perfect Card (all correct)**: +25 pts (retention driver)

### Confidence Multiplier

Users assign **1-5 stars** per pick

- **Correct pick**: Points × (1 + confidence/5)
  - 1-star correct: 1.0x multiplier
  - 5-star correct: 1.5x multiplier
- **Wrong pick**: Penalty = -confidence
  - 1-star wrong: -1 pt
  - 5-star wrong: -5 pt

**Goal**: Create tension (big upside, real downside) without rage-quitting.

### Fight IQ Rating System

#### Replace raw ELO with public "Fight IQ Rating" (0-100)

Calculated based on:

- Overall event accuracy (% correct picks)
- Upset prediction success rate
- Confidence efficiency (correct high-confidence picks)
- Leaderboard placement percentile

**Public Tiers (Shareable):**

1. **Casual** (0-20)
2. **Prospect** (21-40)
3. **Contender** (41-60)
4. **Ranked** (61-75)
5. **Champion** (76-90)
6. **Hall of Fame** (91-100)

**Why tiers work better than raw ELO**: Users defend their tier publicly, brag about promotions, engage more frequently to maintain rank.

---

## Technical Stack (FINAL) ✅

### Frontend

- **Next.js 16** (App Router, React Server Components by default)
- **Tailwind CSS v4**
- **shadcn/ui** (components)
- **React hooks + Context API** (client state only when needed)
- **Optional**: Zustand (if state complexity grows)

### Backend

- **Supabase** (PostgreSQL, auth, realtime, storage)
- **Supabase Auth** (simpler, cheaper, better RLS, easier SSR)
- **Supabase Edge Functions** (cron jobs, data fetches)

### Realtime Strategy

- **Supabase realtime subscriptions** (primary)
- **Event-driven payloads** (NOT direct leaderboard table subscriptions)
  - Broadcast compact events: `{type: "fight_scored", fightId, updatedUsers: [...]}`
  - Client recomputes local leaderboard state
  - Prevents DDOS-ing your own realtime during large events
- **Polling every 15-30s during events** (simpler than Pusher)

### External APIs

- **The Odds API** ✅ (UFC odds, free/low-tier)
- **RapidAPI UFC endpoints** ✅ (events, fighter stats)
- **ufcstats.com** (scraping/cache layer for stats)

### Storage

- **Supabase Storage** (user avatars, fighter photos)
- **Cloudflare R2** (pre-generated OG images at scale)
  - Pre-generate popular cards after events (top 100 predictions)
  - Cache PNG URLs in database
  - Prevents edge rendering DDOS during viral spikes

### Infrastructure

- **Vercel** (frontend deployment)
- **Supabase** (database, auth, realtime)
- **Cloudflare R2** (generated card storage, CDN)

### Mobile

- **PWA-first** approach
  - Web app manifest
  - Service worker (offline support)
  - App icon & splash screen
  - Install prompts

---

## Data Model (Supabase Schema) - UPDATED

### Core Tables

#### `users` (MVP - Simplified)

- `id` (UUID, primary key)
- `email` (text)
- `username` (text, unique)
- `avatar_url` (text)
- `bio` (text)
- **Public Stats:**
  - `fight_iq_rating` (integer, 0-100)
  - `fight_iq_tier` (text)
  - `total_predictions` (integer)
  - `accuracy_percentage` (float)
  - `lifetime_points` (integer)
  - `current_upset_streak` (integer)
  - `current_finish_streak` (integer)
  - `best_upset_streak` (integer)
  - `best_finish_streak` (integer)
- `created_at` (timestamp)
- `updated_at` (timestamp)

**Schema supports adding hidden MMR later (NOT in MVP).**

#### `events`

- `id` (UUID)
- `external_id` (text, from The Odds API)
- `name` (text, e.g., "UFC 309")
- `date` (timestamp)
- `location` (text)
- `status` (enum: upcoming/live/completed)
- `image_url` (text)
- `lock_time` (timestamp, when predictions lock - walkout time)
- `created_at` (timestamp)
- `updated_at` (timestamp)

#### `fights`

- `id` (UUID)
- `event_id` (UUID, foreign key)
- `fighter_a_id` (UUID, foreign key)
- `fighter_b_id` (UUID, foreign key)
- `odds_a` (integer, American odds)
- `odds_b` (integer, American odds)
- `position` (text: "main_event", "co_main", "prelim_1", etc.)
- `result` (enum: fighter_a_wins/fighter_b_wins/draw/nc/null)
- `result_method` (text: decision/ko/tko/submission/null)
- `result_round` (integer, 1-5 or null)
- `fotn` (boolean)
- `updated_at` (timestamp)

#### `fighters`

- `id` (UUID)
- `external_id` (text, from API)
- `name` (text)
- `record` (text, e.g., "15-3")
- `ranking` (integer or null)
- `weight_class` (text)
- `image_url` (text)
- `stats_json` (JSONB: strikes, takedowns, etc.)
- `updated_at` (timestamp)

#### `predictions`

- `id` (UUID)
- `user_id` (UUID, foreign key)
- `event_id` (UUID, foreign key)
- `mode` (enum: "lock_of_night", "pick_3", "biggest_upset", "main_event", "full_card", "streak")
- `locked_at` (timestamp, when user locked)
- `locked` (boolean)
- `status` (enum: pending/scored)
- `total_points` (integer, calculated)
- `rank_on_event` (integer, leaderboard position)
- `created_at` (timestamp)
- `updated_at` (timestamp)

#### `prediction_picks` (CRITICAL: SEPARATE TABLE, NOT JSONB)

#### Allows efficient querying, stat aggregation, and social feed building

- `id` (UUID)
- `prediction_id` (UUID, foreign key)
- `fight_id` (UUID, foreign key)
- `fighter_id` (UUID, foreign key)
- `confidence` (integer, 1-5)
- `predicted_method` (text: "ko/tko/sub/decision" or null)
- `predicted_round` (integer, 1-5 or null)
- `points_earned` (integer, null until fight result)
- `base_points` (integer, for debugging)
- `odds_multiplier_applied` (float, for debugging)
- `confidence_multiplier_applied` (float, for debugging)
- `bonus_points` (integer, for debugging)

#### `community_predictions` (COLD START CONTENT)

#### Pre-seeded content to avoid empty feeds at launch

- `id` (UUID)
- `event_id` (UUID, foreign key)
- `author_name` (text, e.g., "UFC Analyst Bot")
- `author_type` (enum: "analyst_bot", "staff_pick", "trending", "ai_narrative")
- `author_avatar` (text)
- `picks` (JSONB: `[{fight_id, fighter_id, confidence}]`)
- `narrative` (text, engaging copy)
- `visibility` (boolean, show on feed)
- `created_at` (timestamp)

#### `leaderboard` (Global Materialized View)

- `user_id` (UUID)
- `username` (text)
- `avatar_url` (text)
- `fight_iq_rating` (integer)
- `fight_iq_tier` (text)
- `lifetime_points` (integer)
- `accuracy_percentage` (float)
- `current_upset_streak` (integer)
- `best_upset_streak` (integer)
- `total_predictions` (integer)
- `last_updated` (timestamp)

#### `event_leaderboard` (Event-Specific View)

- `event_id` (UUID)
- `user_id` (UUID)
- `username` (text)
- `avatar_url` (text)
- `fight_iq_tier` (text)
- `event_points` (integer)
- `rank` (integer)
- `updated_at` (timestamp)

**Realtime Subscriptions**:

- Listen to `event_leaderboard` for live rank changes during fights
- Listen to `prediction_picks` for scoring updates
- Listen to `fights` for result updates

### Row Level Security (RLS) Policies

#### Critical for security - all tables must have RLS enabled

#### `users` table RLS

```sql
-- Enable RLS
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- Users can read their own profile
CREATE POLICY "Users can view own profile"
  ON users FOR SELECT
  USING (auth.uid() = id);

-- Users can update their own profile (username, bio, avatar)
CREATE POLICY "Users can update own profile"
  ON users FOR UPDATE
  USING (auth.uid() = id)
  WITH CHECK (auth.uid() = id);

-- Public can read public stats (Fight IQ, tier, etc.)
CREATE POLICY "Public can read user stats"
  ON users FOR SELECT
  USING (true);

-- Auth system can insert new users (via trigger)
CREATE POLICY "Auth can insert users"
  ON users FOR INSERT
  WITH CHECK (auth.uid() = id);
```

#### `predictions` table RLS

```sql
ALTER TABLE predictions ENABLE ROW LEVEL SECURITY;

-- Users can read their own predictions
CREATE POLICY "Users can view own predictions"
  ON predictions FOR SELECT
  USING (auth.uid() = user_id);

-- Users can create their own predictions
CREATE POLICY "Users can create own predictions"
  ON predictions FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- Users cannot update locked predictions
CREATE POLICY "Users can update unlocked predictions"
  ON predictions FOR UPDATE
  USING (auth.uid() = user_id AND locked = false)
  WITH CHECK (auth.uid() = user_id AND locked = false);

-- Public can read locked predictions (for social feed)
CREATE POLICY "Public can read locked predictions"
  ON predictions FOR SELECT
  USING (locked = true);
```

#### `prediction_picks` table RLS

```sql
ALTER TABLE prediction_picks ENABLE ROW LEVEL SECURITY;

-- Users can read their own picks
CREATE POLICY "Users can view own picks"
  ON prediction_picks FOR SELECT
  USING (
    prediction_id IN (
      SELECT id FROM predictions WHERE user_id = auth.uid()
    )
  );

-- Users can create picks for their own predictions
CREATE POLICY "Users can create own picks"
  ON prediction_picks FOR INSERT
  WITH CHECK (
    prediction_id IN (
      SELECT id FROM predictions WHERE user_id = auth.uid()
    )
  );

-- Picks are immutable once prediction is locked
CREATE POLICY "Picks are immutable"
  ON prediction_picks FOR UPDATE
  USING (false);

-- Public can read picks from locked predictions
CREATE POLICY "Public can read locked prediction picks"
  ON prediction_picks FOR SELECT
  USING (
    prediction_id IN (
      SELECT id FROM predictions WHERE locked = true
    )
  );
```

#### `events` and `fights` tables RLS

```sql
-- Public read-only access
ALTER TABLE events ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Public can read events" ON events FOR SELECT USING (true);

ALTER TABLE fights ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Public can read fights" ON fights FOR SELECT USING (true);
```

#### `leaderboard` and `event_leaderboard` views

```sql
-- Materialized views are read-only for all users
CREATE POLICY "Public can read global leaderboard"
  ON leaderboard FOR SELECT
  USING (true);

CREATE POLICY "Public can read event leaderboard"
  ON event_leaderboard FOR SELECT
  USING (true);
```

### Database Indexes

#### Critical for performance - add these indexes in migrations

```sql
-- users table
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_fight_iq_rating ON users(fight_iq_rating DESC);
CREATE INDEX idx_users_lifetime_points ON users(lifetime_points DESC);

-- predictions table
CREATE INDEX idx_predictions_user_id ON predictions(user_id);
CREATE INDEX idx_predictions_event_id ON predictions(event_id);
CREATE INDEX idx_predictions_status ON predictions(status);
CREATE INDEX idx_predictions_locked ON predictions(locked);
CREATE INDEX idx_predictions_user_event ON predictions(user_id, event_id);

-- prediction_picks table
CREATE INDEX idx_prediction_picks_prediction_id ON prediction_picks(prediction_id);
CREATE INDEX idx_prediction_picks_fight_id ON prediction_picks(fight_id);
CREATE INDEX idx_prediction_picks_fighter_id ON prediction_picks(fighter_id);

-- events table
CREATE INDEX idx_events_date ON events(date);
CREATE INDEX idx_events_status ON events(status);
CREATE INDEX idx_events_lock_time ON events(lock_time);

-- fights table
CREATE INDEX idx_fights_event_id ON fights(event_id);
CREATE INDEX idx_fights_result ON fights(result) WHERE result IS NOT NULL;

-- fighters table
CREATE INDEX idx_fighters_name ON fighters(name);
CREATE INDEX idx_fighters_weight_class ON fighters(weight_class);
```

### Materialized View Refresh Strategy

#### Leaderboard materialized views need regular refreshes

```sql
-- Global leaderboard: Refresh every 5 minutes during events, hourly otherwise
-- Trigger refresh after scoring updates
CREATE OR REPLACE FUNCTION refresh_global_leaderboard()
RETURNS void AS $$
BEGIN
  REFRESH MATERIALIZED VIEW CONCURRENTLY leaderboard;
END;
$$ LANGUAGE plpgsql;

-- Event leaderboard: Refresh every 30 seconds during live events
CREATE OR REPLACE FUNCTION refresh_event_leaderboard(event_uuid UUID)
RETURNS void AS $$
BEGIN
  REFRESH MATERIALIZED VIEW CONCURRENTLY event_leaderboard
  WHERE event_id = event_uuid;
END;
$$ LANGUAGE plpgsql;

-- Call these functions from:
-- 1. Supabase Edge Functions after scoring updates
-- 2. Database triggers on prediction_picks updates
-- 3. Cron jobs during live events
```

### Migration Strategy

#### Use Supabase migrations with version control

```bash
# Create new migration
supabase migration new add_rls_policies

# Apply migrations locally
supabase db reset

# Apply migrations to production
supabase db push

# Generate TypeScript types from schema
supabase gen types typescript --local > lib/supabase-types.ts
```

**Migration workflow:**

1. All schema changes go through migrations
2. Never manually modify production database
3. Test migrations locally first
4. Use `CONCURRENTLY` for materialized view refreshes to avoid locking
5. Back up production before major schema changes

---

## Implementation Phases

### Phase 1: MVP Core (Weeks 1-2)

**Goal**: Users can predict on upcoming event, lock picks, see leaderboard

- [ ] **Project Setup**
  - Next.js 16 scaffold + shadcn/ui
  - Supabase project + database schema
  - Supabase Auth setup + RLS policies
  - Next.js middleware for route protection
  - Server Actions for mutations (not API routes)

- [ ] **Data Integration**
  - The Odds API / Octagon API / UFCStats.com wrapper (fetch events, fights, odds)
  - RapidAPI UFC fighters endpoint
  - Supabase Edge Function: daily event/fighter sync
  - Supabase Edge Function: hourly odds refresh (fight week)

- [ ] **Core Features**
  - User sign-up/login (Supabase Auth + Next.js Auth helpers)
  - Public user profiles (Fight IQ rating, tier, accuracy, predictions)
  - Event browser (upcoming/live/completed)
  - Fighter cards (odds, stats, image)
  - **Prediction Builder**
    - Pick fighter per fight on a card
    - Assign confidence (1-5 stars)
    - Preview total possible points
    - Lock predictions button (immutable after)
  - Saved predictions view (locked receipt)

- [ ] **Scoring Engine**
  - Supabase SQL function: calculate points for a pick
  - Supabase SQL function: aggregate event scores
  - Supabase SQL function: update Fight IQ rating
  - Manual trigger to score predictions when fights complete (or cron)

- [ ] **Leaderboards**
  - Global leaderboard (lifetime points, Fight IQ rating)
  - Event-specific leaderboard (points this event, rank)
  - Live leaderboard updates via Supabase subscriptions
  - User profile leaderboard rank badge

- [ ] **Shareable Cards**
  - Generate prediction card (vertical 1080×1920 SVG)
    - Fighter images, odds, picks, confidence
    - User avatar, Fight IQ tier
  - Download card as image
  - Social share buttons (Twitter intent URL)

- [ ] **UI Polish**
  - Mobile responsive design
  - Dark mode support
  - Loading states, error handling
  - Empty states

### Phase 2: Viral & Live Events (Weeks 3-4)

**Goal**: Live event scoring, AI narratives, social engagement

- [ ] **Live Scoring During Events**
  - Supabase Edge Function: every 5 min during live event, fetch results
  - Trigger scoring calculation on fight result
  - Broadcast score updates via leaderboard subscription
  - Show "LIVE" badge on leaderboard, green highlight on rank changes

- [ ] **AI-Generated Narratives** (Backend logic)
  - "You were the ONLY person who picked this upset"
  - "Your card collapsed after the co-main event"
  - "You called 3 straight finishes"
  - "Perfect Card! 💯"
  - "You successfully hedged with 5-star confidence"
  - Generate from prediction patterns + results

- [ ] **Confidence Analysis UI**
  - Show "Confidence Efficiency" stat (% of high-confidence picks correct)
  - Highlight best/worst confidence calls
  - Suggest confidence strategy

- [ ] **Hot Takes Feed**
  - Community feed of predictions (upcoming event)
  - Show top upset picks, controversial picks, bold round predictions
  - Like/comment system (optional Phase 3)

- [ ] **Fight IQ Tier Promotions**
  - Celebrate tier-ups with toast notification
  - Generate shareable "I'm now Ranked!" card
  - Tier history view

- [ ] **Horizontal Shareable Cards**
  - Twitter/Discord format (900×500)
  - Embed into tweets, Discord embeds

- [ ] **PWA Setup**
  - Web app manifest
  - Service worker
  - Install prompts
  - Offline fallback page

### Phase 3: Scale & Community (Post-Launch)

- [ ] Friends/private leagues
- [ ] Creator contests
- [ ] Notifications (live updates, leaderboard movement)
- [ ] Prediction history/stats dashboard
- [ ] Badges/achievements
- [ ] Native mobile app (if traction)
- [ ] Seasonal rankings/Hall of Fame
- [ ] AI vs User predictions page

---

## Data Fetching Strategy

### Cron Jobs (Supabase Edge Functions)

**Daily (6 AM UTC)**:

```
fetch_upcoming_events() → store in Supabase
fetch_fighter_directory() → update cache
```

**Hourly (during fight week, defined by event date)**:

```
refresh_betting_odds() → update `fights` table
```

**Every 5 minutes (during live event, ~6 hours)**:

```
fetch_fight_results() → update `fights.result` + trigger scoring
```

### API Calls (Server-side only, never from client)

**The Odds API**:

- Endpoint: `GET /v4/sports/mma_mixed_martial_arts/events` (or similar)
- Fetch: Event list, fight matchups, betting odds
- Rate limit: Free tier (varies), cache aggressively

**RapidAPI UFC Endpoints**:

- Fighter stats, rankings, records
- Fallback if primary source fails

**ufcstats.com**:

- Scrape (lightweight) or API if available
- Fighter images, detailed stats

### Caching Strategy

- Cache events/fighters for 24 hours (unless manual refresh)
- Cache odds for 5-10 min (during fight week)
- Cache results only after official confirmation
- No client-side API calls (all server-side)

---

## Launch Scope (MVP)

### Supported Events

- **Current upcoming UFC event** (main focus)
- **Recently completed event** (if available, for demo)
- **Next scheduled event** (if multiple events this week)

**NOT included in MVP**:

- Historical archives
- Multiple-year stats
- Fighter deep stats (can add later)
- Season-long rankings (add in Phase 3)

### Why narrow scope?

- Users care about **upcoming hype** and **live events**, not archives
- Faster MVP iteration
- Easier to polish UX
- Simpler data integration

---

## Verification & Testing Checklist

### MVP Testing (Week 2 end)

**Auth & Profiles**:

- [ ] User can sign up via Supabase Auth
- [ ] User profile displays Fight IQ tier, accuracy, lifetime points
- [ ] Public profile page accessible by share link

**Events & Data**:

- [ ] Upcoming UFC events display
- [ ] Event details (date, fighters, odds)
- [ ] Odds reflect American odds correctly
- [ ] Fighter images load

**Prediction Creation**:

- [ ] User can create prediction (select fighters per fight)
- [ ] Can assign confidence 1-5 stars per pick
- [ ] UI shows estimated points for each pick
- [ ] "Lock Prediction" button works
- [ ] Locked prediction is immutable (no edits)
- [ ] Prediction appears on user profile as receipt

**Scoring**:

- [ ] Manually trigger fight result → scores calculate
- [ ] Correct favorite pick (-300 odds) scores ~2.5 pts ✓
- [ ] Correct underdog pick (+250 odds) scores ~18.3 pts ✓
- [ ] 5-star correct pick multiplier applies (1.5x) ✓
- [ ] 5-star wrong pick penalty applied (-5 pts) ✓
- [ ] Bonuses apply (KO +5, submission +6, etc.)

**Leaderboards**:

- [ ] Global leaderboard sorts by lifetime points
- [ ] Event leaderboard sorts by event points
- [ ] User appears on both leaderboards with correct rank
- [ ] Realtime subscription updates leaderboard (not just refresh)
- [ ] Rank badges display correctly

**Shareable Cards**:

- [ ] Vertical card (1080×1920) generates for prediction
- [ ] Card shows fighters, odds, picks, confidence, user tier
- [ ] Download card as PNG
- [ ] Twitter share intent pre-fills prediction link
- [ ] Card looks good on mobile (vertical format)

### Live Event Testing (Week 4)

**Real-time Scoring**:

- [ ] Run cron job to fetch live results
- [ ] Scores update within 30 seconds
- [ ] Leaderboard updates in real-time (no page refresh)
- [ ] Green highlight on rank promotions

**Performance**:

- [ ] Leaderboard query < 500ms
- [ ] Realtime subscription latency < 1 second
- [ ] No N+1 queries
- [ ] Edge Function cold start < 5s

**Error Handling**:

- [ ] If The Odds API down, app shows fallback message
- [ ] If Supabase down, auth still works (cached)
- [ ] Prediction lock succeeds even if leaderboard slow

---

## Product Positioning

**NOT**: "Fantasy UFC" or "DraftKings UFC lite"

**Better Positioning**:

- "The social prediction app for UFC fans"
- "Prove your fight IQ"
- "Receipts for every UFC take"
- "Letterboxd for UFC predictions"

**Growth Loop**:

1. User predicts on upcoming event
2. Locks picks (immutable receipt)
3. Watches fights, sees live leaderboard
4. Shares prediction card + result on Twitter
5. Friends join to beat them
6. Repeat every UFC event

**Retention Driver**: Public identity (Fight IQ tier) + ego-based competition

---

## Key Files to Create

```
ufc-app/
├── app/
│   ├── layout.tsx
│   ├── page.tsx (home, event list)
│   ├── middleware.ts (auth protection)
│   ├── actions/
│   │   ├── predictions.ts (create/save Server Actions)
│   │   ├── scoring.ts (score trigger Server Actions)
│   │   └── cards.ts (generate shareable card Server Action)
│   ├── events/
│   │   ├── [id]/
│   │   │   ├── page.tsx (event detail)
│   │   │   └── predict/page.tsx (prediction builder)
│   ├── predictions/
│   │   └── [id]/page.tsx (locked receipt)
│   ├── profile/
│   │   └── [username]/page.tsx (public profile)
│   ├── leaderboard/
│   │   └── page.tsx (global leaderboard)
│   └── api/
│       └── og/[id]/route.ts (OG image generation for external requests)
├── components/
│   ├── prediction-builder.tsx
│   ├── leaderboard-table.tsx
│   ├── prediction-card.tsx
│   ├── fighter-card.tsx
│   ├── fight-iq-badge.tsx
│   └── ...shadcn components
├── lib/
│   ├── supabase.ts (client)
│   ├── supabase-server.ts (server client for Server Components)
│   ├── api-clients/
│   │   ├── odds-api.ts
│   │   └── rapid-api.ts
│   ├── scoring.ts (scoring logic)
│   └── utils.ts
├── hooks/
│   ├── use-leaderboard.ts (realtime subscription)
│   ├── use-event.ts
│   └── use-predictions.ts
├── supabase/
│   ├── migrations/ (schema with RLS policies)
│   └── functions/ (edge functions for crons)
├── public/
│   ├── manifest.json (PWA)
│   └── icons/ (app icons)
└── env.local (API keys)
```

---

## Rivalry System (Phase 2 - Most Important Social Feature)

**This is the emotional multiplier for long-term engagement.**

Generic "following" is weak. **Rivalries** drive obsessive competition.

### Why Rivalries Beat Following

- Creates **personal stakes** ("I'm 7-3 against Jake")
- Drives **repeated engagement** ("I need to beat my rival this event")
- Enables **callout culture** ("Beat Jake on this card")
- Builds **memorable competition** (seasons, rematches)
- Creates **meme-able moments** ("Jake's 0-5 streak against me")

### Rivalry Mechanics

**Head-to-Head Record:**

- Track user A vs user B across all events
- Display: "You're 7-3 against Jake" on profiles
- Show record in pre-event hints ("Beat your rival this Saturday")

**Rivalry Cards:**

- "You went 5-1 vs Jake" (shareable)
- "3-event winning streak against your rival"
- "Rivalry Season: 8 events, You lead 5-3"

**Callout Challenge:**

- "Challenge [User] to a Head-to-Head this card"
- User accepts/declines
- Both get notification during live event
- Shared leaderboard for just those two users
- Winner gets badge: "Beat [Rival]"

**Revenge Mechanics:**

- After losing, users can instantly "Request Rematch"
- Builds streak of consecutive rematches
- "4-event revenge tour against Jake"

### Database (Phase 2)

```sql
rivals
- id (UUID)
- user_a_id (UUID)
- user_b_id (UUID)
- wins_a (integer)
- wins_b (integer)
- current_streak_leader (UUID)
- streak_count (integer)
- last_match (timestamp)
- created_at (timestamp)

rivalry_challenges
- id (UUID)
- initiator_id (UUID)
- opponent_id (UUID)
- event_id (UUID)
- status (enum: pending/accepted/completed)
- winner_id (UUID, null until event ends)
- created_at (timestamp)
```

### Why This Works

- **Personalizes** competition (vs. anonymous leaderboards)
- **Creates narratives** ("The Jake Era of dominance")
- **Drives recurring engagement** (people check rivalries first)
- **Enables callout culture** (perfect for social sharing)
- **Is memeable** ("I'm undefeated against Mike - 12-0")

---

## Anti-Cheat & Gaming Prevention

### Prediction Locking Mechanism

**Lock predictions at walkout time, NOT event start.**

- Prelim fights start hours before main event
- Locking at event start allows users to see prelim results, then pick main card
- **Solution**: Lock at specific fight walkout time (calculate from event schedule)
- Prevent users from editing/viewing other picks during fight

### Hide Predictions Until Lock

**Do not show other users' picks before predictions lock.**

- If visible, users copy top players' picks → consensus cloning
- Social feeds show picks AFTER lock only
- "Trending picks" feed shows anonymized stats ("45% picked this fighter"), not specific users
- Preserve prediction integrity

### Late Prediction Prevention

- Check `locked` boolean before allowing submission
- If lock_time has passed, reject new predictions
- Return error: "Event is locked, picks are closed"

### Duplicate Account Detection

- Monitor for multiple accounts from same IP during event
- Flag suspicious patterns for manual review
- Do NOT auto-ban (false positives possible)

### Editing Locked Picks Prevention

- Once `locked=true`, make `prediction_picks` read-only
- Database constraint: `prediction_picks.locked=true` cannot update

---

## Fight IQ Rating System (MVP - Simplified)

### Public "Fight IQ Rating" (0-100, Visible)

Displayed on profiles and leaderboards.

**Calculation factors:**

- Event accuracy percentage (50%)
- Upset prediction success rate (20%)
- Streak bonuses (15%)
- Leaderboard placement percentile (15%)

**Public Tiers:**

1. **Casual** (0-20)
2. **Prospect** (21-40)
3. **Contender** (41-60)
4. **Ranked** (61-75)
5. **Champion** (76-90)
6. **Hall of Fame** (91-100)

**MVP Focus**: Public rankings only. Do NOT build hidden MMR yet.

- Hidden MMR is premature optimization (premature solving of matchmaking before PMF)
- Database schema already supports adding it later
- Focus MVP on: Fight IQ score, streaks, accuracy %, upset success %
- If product-market fit proves users care about competitive integrity, add hidden MMR in Phase 3

---

## Most Important Screen: Live Event Page

**This screen must feel alive, reactive, emotionally charged.**

When fights are happening, this is the app's Super Bowl.

### Layout (Priority Order)

1. **Live Leaderboard** (top, scrollable)
   - User rank + points for this event
   - Green highlights on rank jumps (animated)
   - Red for rank drops
   - Next to your name: Fight IQ tier badge

2. **Fight-by-Fight Scoreboard** (middle)
   - Current fight status (walkout, round 1 rd:30, fight complete)
   - Fighter images + names + odds
   - Result (if complete)
   - Stat alerts: "87% of users got this wrong"
   - "Confidence Collapse Alert!" (if 5-star pickers failed)

3. **Your Picks Status** (side)
   - Which picks are complete, which pending
   - Points earned per pick (live updated)
   - Total event points (running)

4. **Trending Insights** (bottom)
   - "Most picked upset this round"
   - "Biggest surprise"
   - "Confidence killers" (high-confidence wrong picks)

### Animations & UX

- Leaderboard updates every 5-30 seconds (polling, not Pusher overkill)
- Green/red flash on rank changes
- Toast notifications:
  - "You jumped to 3rd!"
  - "Upset hit! +25 pts"
  - "Confidence collapse incoming..."

### NOT priority for this screen

- Detailed stats (save for post-event)
- Historical data
- Profile customization
- Social feed (secondary, Phase 3)

---

## Shareable Cards: Emotionally Charged Receipts

**Card design is NOT about stats. It is about ego and emotion.**

### Card Content (Examples)

Instead of boring stat cards, use:

**Victory Cards:**

- "ONLY 4% PICKED THIS UPSET" (big text)
- Fighter name, odds, result
- Your Fight IQ tier badge
- "You called it! Share the receipt."

**Perfect Card:**

- "PERFECT MAIN CARD 💯"
- All fights + results
- Points total (large)
- "Screenshot or it didn't happen"

**Collapse Card:**

- "YOUR CARD COLLAPSED IN THE CO-MAIN 💀"
- Which pick failed
- Where you ranked before/after
- "Next time..."

**Round Prediction:**

- "YOU CALLED THE ROUND 2 KO"
- Fighter image, odds, result
- Points earned

**Fraud Watch:**

- "FRAUD WATCH 🚨"
- Shows 5-star confidence pick that failed
- "Everyone has one..."

**Streak Card:**

- "3-FIGHT UPSET STREAK 🔥"
- Series of picks + results
- Fight IQ tier

### Card Formats

- **Vertical** (1080×1920): TikTok, Instagram Stories, Snapchat
- **Horizontal** (900×500): Twitter/X, Discord

### Technical Implementation

**Use Vercel OG Image Generation (NOT Puppeteer)**:

- Simpler, lighter, already integrated with Next.js
- Serverless edge-friendly
- No heavy dependencies
- Fast generation

Implementation:

- Create API route `/api/og/prediction-card`
- Use `@vercel/og` library
- Return PNG dynamically
- Cache results for 1 hour

Alternatives if Vercel OG insufficient:

- Satori (React to SVG)
- HTML-to-image lightweight library

**DO NOT use Puppeteer** (overkill, operational overhead).

Card design:

- Brand colors + fighter images
- User's Fight IQ tier determines visual theme
- Consensus % prominently displayed
- Large emotional copy
- Download as PNG

Pre-fill Twitter share text:

```
"ONLY 4% PICKED THIS UPSET 🔥 I called it with 5⭐ confidence.
My Fight IQ: Prospect. Can you beat my score? [link]"
```

---

## Cold Start Content Strategy

### Problem

Prediction apps with empty feeds/leaderboards die instantly.

### Solution

Seed fake-but-clearly-labeled content:

### Pre-Seeded Content (`community_predictions` table)

1. **Analyst Bots** (labeled)
   - "UFC Analyst Bot" makes full-card predictions
   - "Sports AI" makes upset predictions
   - Clearly marked as AI picks (badge/icon)
   - Update predictions with real results (transparency)

2. **Staff Picks** (labeled)
   - "Staff Pick from the UFC App team"
   - Show reasoning: "Underdog value at +250"

3. **Trending Picks Feed**
   - "45% of users picked [Fighter]" (anonymized)
   - "This upset has 87% confidence across all users"
   - No specific user attribution

4. **AI-Generated Hot Takes**
   - "Watch out: This underdog is a value play"
   - "The public is sleeping on this matchup"
   - Clearly labeled "AI Generated"

### Live Event Seeding

- When an event starts, populate live leaderboard with:
  - Real users (if any)
  - Analyst bots (filling gaps)
  - Trending community stats
  - Makes 5-user event feel like 50+ engaged fans

### Transparency

- Clear labels on all seeded content
- Real user picks always marked with username + avatar
- Analyst picks marked with bot icon
- Trending stats show as percentages, not fake users

### Why This Works

- App feels alive even with few real users
- Users see activity, engagement
- Analyst bots provide educational value (how to think about picks)
- Doesn't feel like ghost town
- Real users arrive to lively app, not empty feed

---

## Consensus % Mechanics (Engagement Driver)

**Display "What % picked this fighter?" everywhere.**

This creates viral engagement loops:

- Tribal behavior ("Everyone picked the favorite")
- Contrarian behavior ("I'm the only one picking the upset")
- Emotional validation ("We were all wrong together")

### Display Consensus in These Places

**1. Prediction Builder**

- As user picks, show: "82% of users picked Pereira"
- Encourages upset picking ("I'm going contrarian")

**2. Prediction Card (Shareable)**

- "ONLY 4% PICKED THIS UPSET" (if true)
- "83% ALSO PICKED THIS" (if mainstream)
- Powerful social signal

**3. Live Event Page**

- "87% of users got this wrong" (after fight result)
- "Everyone's confidence collapsed here" (on consensus failures)

**4. Leaderboard**

- Show "Consensus differential": how far user deviated from consensus
- High differential + correct = viral moment

### Database Implementation

- Calculate during scoring phase
- Store in `prediction_picks.consensus_percentage`
- Cache per event (% only changes during lock period)

---

## Auto-Generated Event Narratives

**After every event, generate templated narratives for sharing/retention.**

Do NOT build complex AI. Use simple templated generation.

### Narratives to Generate

1. **Biggest Upset Pick**
   - Template: "[User] was the ONLY person who picked [Underdog] at +[odds]. They called it!"

2. **Biggest Fraud Pick**
   - Template: "[User] assigned 5-star confidence to [Fighter] at +[odds]. That didn't age well."

3. **Most Accurate Predictor**
   - Template: "[User] went 7-for-8 this card. Their Fight IQ jumped to [Tier]!"

4. **Safest Casual**
   - Template: "[User] played it safe with favorites and went perfect. No risk, all reward."

5. **Confidence Disaster**
   - Template: "[User] locked in 3x 5-star picks. All three failed. Ouch."

6. **Top Contrarian**
   - Template: "[User] deviated 78% from consensus and still went 6-2. Impressive."

7. **Biggest Leaderboard Swing**
   - Template: "[User] jumped from 156th to 12th after the main event. Momentum shift!"

8. **Perfect Main Card**
   - Template: "[User] picked all main card fights correctly. Perfection."

### Implementation

- Run after event completion
- Query `prediction_picks`, `predictions`, `fights` tables
- Generate text narratives
- Store in `event_narratives` table
- Use in:
  - Email notifications
  - Push notifications
  - Homepage feed
  - Social media posts

### Why This Works

- Cheap to generate (no AI calls)
- Highly personalized
- Narrative-driven (humans share stories, not stats)
- Creates FOMO ("How did I do?")
- Drives return visits

---

## Snapshotted Odds (Critical for Scoring Integrity)

**Store the odds at prediction lock time. Never recalculate from live odds.**

### Problem

Odds move constantly. If you recalculate scoring using current odds:

- Historical scores become meaningless
- Disputes over fairness
- Players can't trust final scores

### Solution

Add fields to `prediction_picks`:

```sql
- locked_odds_a (int, American odds for fighter A at lock time)
- locked_odds_b (int, American odds for fighter B at lock time)
- implied_probability_a (float, calculated from locked odds)
- implied_probability_b (float, calculated from locked odds)
```

When prediction locks:

1. Query current odds from `fights` table
2. Store in `prediction_picks.locked_odds_*`
3. **Use locked odds FOREVER for scoring this prediction**
4. Never recalculate using current `fights.odds_*`

This ensures:

- Fair historical comparison
- No disputes
- Transparent scoring logic
- Audit trail

---

## Streak Mechanics (Retention Loop)

### Tracked Streaks

1. **Upset Streak**
   - Consecutive correct picks on underdog fighters (+150 or higher)
   - Display: "3-fight upset streak 🔥"
   - Reset on wrong upset or correct favorite pick

2. **Finish Streak**
   - Consecutive correct "finish" predictions (KO/TKO/submission)
   - Display: "2-finish streak 🎯"
   - Reset on decision or wrong method pick

3. **Perfect Pick Streak**
   - Consecutive correct picks on any fight
   - Display: "5-fight perfect 💯"
   - Reset on any wrong pick

4. **Confidence Streak**
   - Consecutive 5-star confidence picks that were correct
   - Display: "2-fight confidence lock ✨"
   - Reset on any 5-star wrong pick

### Streak Notifications

- "You're on a 3-fight upset streak! 🔥 Keep it going."
- "Streak Alert: One more perfect pick and you hit 5! 💪"
- Toast on streak reset: "Streak broken. Next event, next chance."

### Streak Display

- Profile: Show current + all-time best streaks
- Shareable card: Show if active streak (incentive to share)
- Leaderboard: Streak badge next to name

### Why Streaks Work

- Humans are addicted to streaks (fitness apps, Snapchat, etc.)
- Incentivize repeated engagement every event
- Competitive angle ("beat my streak")
- More interesting than total points alone

---

## Launch Strategy: Ride Major UFC Events

**CRITICAL: Do NOT launch between events. Launch around a big UFC card.**

### Why?

- Combat sports traffic is **event-driven**
- UFC hype cycles create organic interest
- Users want live companion app, not database
- Game loops align with fight nights

### Ideal Launch Events

- **Title fight** (automatic narrative)
- **McGregor return** (massive audience)
- **Pereira card** (high engagement fighter)
- **Jon Jones main event** (top draw)
- **Stacked PPV** (multiple marquee fights)

**NOT good for launch:**

- Between events (no traffic)
- Small Fight Night card (niche audience)
- No major names on card

### Pre-Launch Checklist (2 weeks before event)

- [ ] MVP all features deployed
- [ ] Database optimized
- [ ] Seeded community predictions loaded
- [ ] Analyst bots populated
- [ ] Social sharing pre-built
- [ ] Email notifications ready
- [ ] Mobile responsive tested
- [ ] Error handling solid
- [ ] Rate limiting configured
- [ ] Analytics tracking in place

### Launch Day

- Promote on Twitter/UFC subreddits 24 hours before lock
- Link from betting communities (where predictions already happen)
- Partner with MMA creators if possible
- Target fight fans already predicting elsewhere

### Live Event Strategy

- App is a **live second-screen experience**
- Users check between fights
- Live leaderboard feels alive
- Notifications for rank jumps, big upsets
- Screenshot/share culture during fights

---

## Critical KPI: Share Rate (Most Important Metric)

**The most important metrics are NOT signups or DAU. They are:**

### Primary KPI: Prediction Share Rate

```
prediction_share_rate = 
  (predictions_shared / total_predictions_submitted) × 100
```

**Why this matters most:**

- Signups are vanity metrics
- Actual engagement is from **social sharing loop**
- Shared card → friend joins → friend shares → exponential growth
- **If share rate is low (<20%), the core thesis is wrong**
- Determines whether this becomes "viral UFC culture" or "niche utility"

### Secondary KPI: Viral Conversion Rate

```
viral_conversion_rate = 
  (new_signups_from_shared_cards / total_shared_cards) × 100
```

**This is the real growth engine:**

- Measures if shares actually convert to new users
- 2-5% viral conversion is strong for social apps
- Below 1% means sharing is vanity with no growth loop
- Tracks "is this actually viral?"

### Additional Metrics to Track

- Per user: % of their predictions they share
- Per event: % of all predictions shared
- Per mode: which prediction types get shared most (Upset cards > Full Card)
- Per platform: Twitter vs Instagram vs copy-link
- Time to share: Do users share during live event or after?

### Target Metrics

- **Week 1**: 20% of users share ≥1 prediction
- **Week 2**: 35% share rate (some users share multiple)
- **Week 4**: 50%+ share rate (core prediction-sharing behavior)
- **Viral Conversion**: 2%+ (each share brings ~1 new user per 50 shares)
- **Threshold**: If share rate drops below 20% by week 4, consider product pivot

---

## Do NOT Overbuild (MVP Discipline)

**Resist the temptation to build these for MVP:**

- ❌ Chatbots or conversational AI
- ❌ AI coaches or prediction explainers
- ❌ Complex stat dashboards
- ❌ Deep fighter history/analytics
- ❌ Leagues or tournaments
- ❌ Push notifications
- ❌ Creator system with payments
- ❌ Advanced social features (comments, DMs)

**DO build instead:**

- ✅ Simple templated narratives (already in plan)
- ✅ Consensus % display
- ✅ Shareable cards
- ✅ Leaderboards
- ✅ Public profiles
- ✅ Core prediction loop
- ✅ Live scoring during events

**MVP focuses on the core thesis:**
**"Will UFC fans share prediction receipts socially?"**

Everything else is Phase 2 or later.

---

## Success Metrics (Post-Launch)

- **Week 1**: 100+ sign-ups, 50+ predictions submitted for first event
- **Week 2**: 30% prediction-to-share ratio (users share 30% of predictions)
- **Week 4**: 1,000+ predictions across multiple events
- **Month 2**: 10% weekly active user retention (DAU/sign-ups)
- **Month 3**: Organic growth (users inviting friends from social shares)

---

## Next Steps

1. **Submit this plan for approval**
2. Set up Supabase project + database schema
3. Set up Next.js 16 + shadcn scaffold
4. Build API wrappers (The Odds API, RapidAPI)
5. Build prediction builder UI
6. Implement scoring logic
7. Build leaderboards + realtime subscriptions
8. Generate shareable cards
9. Polish & launch MVP
