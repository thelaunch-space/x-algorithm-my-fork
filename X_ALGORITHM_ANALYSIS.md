# Complete X Algorithm Analysis: How to Write Posts That Get Picked Up

This document provides a complete reverse-engineering analysis of the X (Twitter) "For You" feed algorithm, based on the open-source release. The goal is to help you understand exactly what the algorithm optimizes for so you can write content that resonates while maintaining your authentic voice.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [How Your Post Gets Scored](#how-your-post-gets-scored)
3. [The 18 Engagement Signals](#the-18-engagement-signals)
4. [The Scoring Formula](#the-scoring-formula)
5. [How The Algorithm "Sees" You](#how-the-algorithm-sees-you)
6. [In-Network vs Out-of-Network](#in-network-vs-out-of-network)
7. [What Gets Your Post Filtered Out](#what-gets-your-post-filtered-out)
8. [Actionable Writing Strategies](#actionable-writing-strategies)
9. [Technical Deep Dive](#technical-deep-dive)
10. [Key Insights for Content Creators](#key-insights-for-content-creators)

---

## Executive Summary

**The Core Truth**: The X algorithm uses a Grok-based transformer model to predict the probability that a specific user will engage with your post in 18 different ways. Your post's final score is a weighted combination of these predicted engagement probabilities.

**Key Insight**: The algorithm has **no hand-engineered features**. It learns entirely from user engagement patterns. This means the algorithm rewards content that genuinely drives engagement, not content that games specific metrics.

**The Formula**:
```
Final Score = Σ (weight × P(engagement_type))
```

Where engagement types include likes, replies, reposts, clicks, shares, video views, profile clicks, and more.

---

## How Your Post Gets Scored

### The Two-Stage Pipeline

Your post goes through two stages:

```
Stage 1: RETRIEVAL (Millions → Thousands)
├── In-Network (Thunder): Posts from accounts the user follows
└── Out-of-Network (Phoenix Retrieval): ML-discovered posts from global corpus

Stage 2: RANKING (Thousands → Feed)
└── Phoenix Transformer: Predicts engagement probabilities for each post
```

### The Scoring Pipeline

```
1. Candidate Sourcing
   └── Your post enters the candidate pool

2. Candidate Hydration
   └── Metadata enrichment (author info, video duration, etc.)

3. Pre-Scoring Filtering
   └── Remove posts that violate rules (blocked authors, muted keywords, etc.)

4. ML Scoring (Phoenix)
   └── Predict 18 engagement probabilities

5. Weighted Combination
   └── Combine predictions into single score

6. Diversity Adjustment
   └── Attenuate repeated author scores

7. Selection
   └── Top K posts make it to the feed
```

---

## The 18 Engagement Signals

The Phoenix model predicts the probability of each of these actions:

### Positive Signals (Boost Your Score)

| Signal | Description | Impact |
|--------|-------------|--------|
| **Favorite (Like)** | User likes the post | HIGH |
| **Reply** | User replies to the post | HIGH |
| **Repost** | User reposts without comment | HIGH |
| **Quote** | User quote-posts with their own comment | HIGH |
| **Click** | User clicks to expand the post | MEDIUM |
| **Profile Click** | User clicks to view the author's profile | MEDIUM |
| **Video Quality View (VQV)** | User watches video with quality engagement | HIGH (video only) |
| **Photo Expand** | User expands photos | MEDIUM |
| **Share** | User uses share functionality | HIGH |
| **Share via DM** | User shares post in direct messages | HIGH |
| **Share via Copy Link** | User copies the link to share | HIGH |
| **Dwell** | User spends time on the post | MEDIUM |
| **Dwell Time** | Continuous measure of time spent | MEDIUM |
| **Follow Author** | User follows the author after seeing post | VERY HIGH |

### Negative Signals (Tank Your Score)

| Signal | Description | Impact |
|--------|-------------|--------|
| **Not Interested** | User marks as "not interested" | NEGATIVE |
| **Block Author** | User blocks the author | VERY NEGATIVE |
| **Mute Author** | User mutes the author | VERY NEGATIVE |
| **Report** | User reports the post | VERY NEGATIVE |

**Critical Insight**: Negative signals have negative weights. Posts that the model predicts will lead to blocks, mutes, or reports get actively penalized.

---

## The Scoring Formula

From `home-mixer/scorers/weighted_scorer.rs`:

```rust
Final Score =
    P(favorite) × FAVORITE_WEIGHT
  + P(reply) × REPLY_WEIGHT
  + P(repost) × RETWEET_WEIGHT
  + P(quote) × QUOTE_WEIGHT
  + P(click) × CLICK_WEIGHT
  + P(profile_click) × PROFILE_CLICK_WEIGHT
  + P(vqv) × VQV_WEIGHT (only if video > MIN_DURATION)
  + P(photo_expand) × PHOTO_EXPAND_WEIGHT
  + P(share) × SHARE_WEIGHT
  + P(share_via_dm) × SHARE_VIA_DM_WEIGHT
  + P(share_via_copy_link) × SHARE_VIA_COPY_LINK_WEIGHT
  + P(dwell) × DWELL_WEIGHT
  + dwell_time × CONT_DWELL_TIME_WEIGHT
  + P(quoted_click) × QUOTED_CLICK_WEIGHT
  + P(follow_author) × FOLLOW_AUTHOR_WEIGHT
  + P(not_interested) × NOT_INTERESTED_WEIGHT  // Negative
  + P(block_author) × BLOCK_AUTHOR_WEIGHT      // Negative
  + P(mute_author) × MUTE_AUTHOR_WEIGHT        // Negative
  + P(report) × REPORT_WEIGHT                   // Negative
```

### Video Scoring Special Case

Video posts get the VQV (Video Quality View) weight applied **only if** the video duration exceeds `MIN_VIDEO_DURATION_MS`. Short clips may not benefit from the video boost.

### Score Normalization

After the weighted combination, scores are normalized to handle negative values:
- If sum is negative: Special offset calculation
- If sum is positive: Add offset to ensure positive final score

---

## How The Algorithm "Sees" You

### User Representation

The algorithm builds a representation of each user based on:

1. **User Engagement History** (UserActionSequence)
   - Recent posts you've liked, replied to, reposted, clicked
   - Posts you've marked as "not interested"
   - Authors you've blocked or muted
   - Time spent on different posts

2. **User Features**
   - Who you follow (`followed_user_ids`)
   - Who you've blocked (`blocked_user_ids`)
   - Who you've muted (`muted_user_ids`)
   - Your subscriptions (`subscribed_user_ids`)
   - Keywords you've muted (`muted_keywords`)

### The Transformer's Attention Pattern

The Phoenix model uses a **candidate isolation** attention pattern:

```
                    What each position can attend to:

User Position:      [User] [History...] [Candidates...]
                      ✓       ✓              ✗

History Positions:  [User] [History...] [Candidates...]
                      ✓       ✓              ✗

Candidate Posts:    [User] [History...] [Self Only]
                      ✓       ✓           Only itself
```

**Key Insight**: Each candidate post is scored independently based on:
- The user's profile
- The user's engagement history
- The post's own characteristics

Posts **cannot** influence each other's scores. This makes scores consistent and cacheable.

---

## In-Network vs Out-of-Network

### In-Network (Thunder)

Posts from accounts the user follows:
- Stored in-memory for sub-millisecond lookups
- Recent posts only (retention period applies)
- Includes original posts, replies, and reposts

### Out-of-Network (Phoenix Retrieval)

Posts from accounts the user doesn't follow:
- Uses ML-based two-tower retrieval
- Your profile/engagement history → User embedding
- All posts → Post embeddings
- Similarity search via dot product

**OON Scoring Adjustment**: Out-of-network posts receive a score adjustment via `OON_WEIGHT_FACTOR`. This can either boost or dampen OON content relative to in-network content.

---

## What Gets Your Post Filtered Out

### Pre-Scoring Filters

Your post is removed BEFORE scoring if:

| Filter | Reason |
|--------|--------|
| `DropDuplicatesFilter` | Duplicate post ID |
| `AgeFilter` | Post is too old (exceeds max age threshold) |
| `SelfTweetFilter` | User's own posts (you don't see your own posts in For You) |
| `RetweetDeduplicationFilter` | Multiple reposts of the same content |
| `IneligibleSubscriptionFilter` | Paywalled content user can't access |
| `PreviouslySeenPostsFilter` | User has already viewed this post |
| `PreviouslyServedPostsFilter` | Already served in current session |
| `MutedKeywordFilter` | Contains user's muted keywords |
| `AuthorSocialgraphFilter` | Author is blocked or muted by user |

### Post-Scoring Filters

| Filter | Reason |
|--------|--------|
| `VFFilter` | Visibility filtering - deleted/spam/violence/gore |
| `DedupConversationFilter` | Deduplicates conversation threads |

### What This Means For You

1. **Freshness matters**: Posts have a maximum age threshold
2. **Avoid spammy patterns**: Spam detection will filter you out
3. **Respect user preferences**: Muted keywords = filtered
4. **Don't violate safety policies**: Violence/gore = filtered

---

## Actionable Writing Strategies

Based on the algorithm's scoring system, here are strategies to maximize your reach while staying authentic:

### 1. Optimize for High-Weight Positive Signals

**Replies & Conversation**
- Ask genuine questions that invite responses
- Leave hooks that encourage discussion
- Respond to replies to build threads
- *Why it works*: Reply probability has high weight

**Shareable Content**
- Write things people want to share with friends
- Create content worth DMing
- Make posts link-worthy
- *Why it works*: Share signals (share, DM share, copy link) are heavily weighted

**Follow-Worthy Posts**
- Demonstrate expertise or unique perspective
- Make people want to see more from you
- Create series or recurring content
- *Why it works*: Follow Author has very high weight

### 2. Avoid Negative Signal Triggers

**Don't Be Annoying**
- Avoid content that makes people want to mute you
- Don't spam or over-post
- Stay in your lane (topic consistency)
- *Why it works*: Mute/block predictions tank your score

**Don't Be Controversial for Controversy's Sake**
- Genuine opinions are fine
- Rage-bait that triggers "Not Interested" hurts you
- *Why it works*: Not Interested has negative weight

**Don't Violate Trust**
- No spam patterns
- No policy violations
- No misleading content
- *Why it works*: Report predictions have negative weight

### 3. Maximize Dwell Time

**Write Engaging Content**
- Use line breaks for readability
- Tell stories that keep people scrolling
- Add depth that rewards careful reading
- *Why it works*: Dwell and dwell_time both contribute to score

**Visual Content Strategy**
- Photos that invite expansion (photo_expand signal)
- Videos longer than minimum duration (for VQV bonus)
- *Why it works*: Media engagement signals boost score

### 4. Leverage the Retrieval Stage

**For Out-of-Network Discovery**
- Build a consistent engagement pattern (your past behavior trains your embedding)
- Engage authentically with content in your niche
- *Why it works*: The retrieval model finds you based on engagement similarity

**For In-Network Reach**
- Post consistently so you're in Thunder's cache
- Recency matters for in-network distribution
- *Why it works*: Thunder stores recent posts only

### 5. Understand Diversity Scoring

From `author_diversity_scorer.rs`:
```
multiplier = (1 - floor) × decay^position + floor
```

**What this means**:
- Your first post in a feed gets full score
- Subsequent posts from you get attenuated
- Posting a flood of content has diminishing returns

**Strategy**:
- Quality over quantity
- Space out your posts
- Make each post count

---

## Technical Deep Dive

### The Phoenix Transformer Architecture

Based on `phoenix/grok.py` and `phoenix/recsys_model.py`:

```
Input Sequence:
[User Embedding] [History Embeddings (S positions)] [Candidate Embeddings (C positions)]

Architecture:
- Transformer with RoPE (Rotary Position Embedding)
- Multi-head attention with grouped-query attention
- RMS normalization
- SwiGLU activation in FFN

Output:
- Logits: [Batch, Candidates, Actions]
- Actions = 18 engagement types
```

### Embedding System

Uses hash-based embeddings:
```python
HashConfig:
  num_user_hashes: 2
  num_item_hashes: 2
  num_author_hashes: 2
```

Multiple hash functions per entity type for robust representations.

### Candidate Isolation Attention Mask

From `phoenix/grok.py:make_recsys_attn_mask()`:

```python
# Causal mask for user+history
causal_mask = tril(ones((seq_len, seq_len)))

# Zero out candidate-to-candidate attention
attn_mask[candidate_start:, candidate_start:] = 0

# Add back self-attention for candidates (diagonal only)
attn_mask[candidates, candidates] = 1
```

This ensures each post is scored independently.

---

## Key Insights for Content Creators

### The Algorithm Rewards Genuine Engagement

The algorithm has eliminated hand-engineered features. It learns from actual user behavior. This means:

1. **You can't game it with tricks** - It learns what drives real engagement
2. **Authentic content wins** - Real engagement patterns train the model
3. **Consistency matters** - Your engagement history builds your user embedding

### The Multi-Action Prediction System

The algorithm doesn't optimize for a single metric. It predicts 18 engagement types and combines them. This means:

1. **Diverse engagement helps** - A post that gets likes AND replies AND shares does better than one that only gets likes
2. **Negative signals hurt more than positive signals help** - A post that gets likes but also mutes will underperform
3. **The weighted combination is complex** - No single engagement type dominates

### The User Context Is Everything

The algorithm scores your post differently for every user based on:
- Their engagement history
- Who they follow
- What they've blocked/muted

This means:
1. **Build your audience** - People who engage with you positively will see more of you
2. **Niche down** - The algorithm matches content to user preferences
3. **Consistency in topic** - Users who follow you for X will see more X content from you

### Freshness and Timing

1. Posts have a maximum age filter
2. In-network posts are served from a recent cache
3. The algorithm favors recent content

### The Bottom Line

**Write content that:**
1. Makes people want to reply and discuss
2. Is worth sharing with friends
3. Makes people want to follow you
4. Doesn't make people want to mute/block/report
5. Keeps people engaged (dwell time)
6. Uses media effectively (photos to expand, quality videos)

**Don't:**
1. Spam or over-post (diversity penalty)
2. Rage-bait or be deliberately annoying (negative signals)
3. Violate policies (safety filters)
4. Use muted keywords (content filters)
5. Be inconsistent (hurts your user embedding)

---

## Appendix: Source Code References

| Component | File | Purpose |
|-----------|------|---------|
| Weighted Scoring | `home-mixer/scorers/weighted_scorer.rs` | Combines ML predictions |
| Phoenix Scorer | `home-mixer/scorers/phoenix_scorer.rs` | Calls ML model |
| Diversity Scorer | `home-mixer/scorers/author_diversity_scorer.rs` | Attenuates repeated authors |
| OON Scorer | `home-mixer/scorers/oon_scorer.rs` | Adjusts out-of-network scores |
| Ranking Model | `phoenix/recsys_model.py` | Transformer ranking architecture |
| Retrieval Model | `phoenix/recsys_retrieval_model.py` | Two-tower retrieval |
| Transformer Base | `phoenix/grok.py` | Core transformer from Grok-1 |
| Candidate Structure | `home-mixer/candidate_pipeline/candidate.rs` | Post data structure |
| Query Structure | `home-mixer/candidate_pipeline/query.rs` | User context |
| User Features | `home-mixer/candidate_pipeline/query_features.rs` | User preferences |
| Filters | `home-mixer/filters/*.rs` | Content filtering |

---

*This analysis is based on the open-source X recommendation algorithm release. Actual production weights and parameters are not included in the open-source release.*
