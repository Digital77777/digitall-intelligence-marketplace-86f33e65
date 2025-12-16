# Community Recommendation Algorithm

This document provides a detailed overview of the recommendation algorithm used in the community feature.

The algorithm calculates a `recommendationScore` for each piece of content (both topics and insights) by combining five key factors:

### 1. Time Factor
Newer content is given a higher score, which then decays exponentially over time. This ensures the feed stays fresh and relevant.

### 2. Engagement Score
Content with a higher engagement rate (likes and replies relative to views) is ranked higher. Replies are weighted more heavily than likes, as they indicate deeper interaction.

### 3. User Preference Score
The algorithm tracks a user's interactions with different categories and tags. Content that aligns with a user's past engagement receives a higher score, personalizing the feed to their interests.

### 4. Diversity Score
To avoid showing repetitive content, a penalty is applied to items the user has seen recently. This encourages the discovery of new topics and insights.

### 5. Trending Score
Content that is rapidly gaining engagement in a short period is identified as "trending" and given a boost in its score. This helps surface viral and highly relevant content to a wider audience.

## Final Scoring and Sorting

These five factors are combined in a weighted average to produce a final `recommendationScore` for each piece of content. The weights are configured as follows:

-   **Time Factor**: 25%
-   **Engagement Score**: 25%
-   **User Preference Score**: 20%
-   **Diversity Score**: 15%
-   **Trending Score**: 15%

The content is then sorted in descending order based on this final score, ensuring that the most relevant, engaging, and personalized content is displayed at the top of the user's feed. All user preference data is stored locally in the browser's `localStorage`.
