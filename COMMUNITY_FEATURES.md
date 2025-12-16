# Community Features

This document provides a detailed overview of the community features available in the application.

## 1. Discussions and Topics

This feature allows users to engage in forum-style conversations, ask questions, and share knowledge with the community.

### Key Functionality

-   **Create Topics**: Users can start a new discussion by creating a topic with a title and detailed content. This is accessible via the "Start a Topic" or "New Topic" buttons.
-   **Browse and Search**: The main community page displays a list of recent discussions. Users can search for topics by keywords and apply filters to sort by recent activity or popularity.
-   **View and Reply**: Clicking on a topic takes the user to a detail page (`TopicDetailPage.tsx`) where they can read the full conversation and post replies.
-   **Engagement Metrics**: Each topic displays the number of replies and likes, allowing users to quickly see which discussions are trending.
-   **User Avatars and Profiles**: Replies show the author's avatar, and users can click through to view their public profiles.

## 2. Live Events

This feature enables community members to host and attend virtual events like workshops, webinars, and meetups, fostering real-time interaction.

### Key Functionality

-   **Host an Event**: Users can create and manage their own events through the "Host Event" page (`HostEventPage.tsx`), providing details such as title, description, date, and event type.
-   **Browse and Discover**: A dedicated "Browse Events" tab on the community page lists all upcoming events. Users can search for events and view key information at a glance.
-   **Filtering**: The filter panel allows users to narrow down the event list by type (e.g., Workshop, Webinar, Meetup) to find events that match their interests.
-   **Event Details**: Clicking on an event opens a detailed view (`EventDetailModal`) with comprehensive information, including the host, schedule, and a full description.
-   **One-Click Registration**: Users can easily register for events they wish to attend. The system tracks their registration status, showing them which events they've joined.

## 3. Content Sharing (Insights)

This feature allows users to share valuable content, such as articles, tutorials, news, and best practices, with the community.

### Key Functionality

-   **Share an Insight**: The "Share Insight" button navigates users to a dedicated page (`ShareInsightPage.tsx`) where they can compose their content, assign a category, and add a cover image.
-   **Content Discovery**: Insights are showcased on their own tab in a card-based layout (`InsightCard.tsx`). Users can browse the latest shared content, search for specific topics, and filter by category.
-   **Detailed View**: Clicking on an insight opens a modal (`InsightDetailModal.tsx`), allowing users to read the full content without navigating away from the community page.
-   **Community Engagement**: Users can "like" insights to show appreciation and help surface popular content. The system tracks views and likes to recommend relevant insights to users.

## 4. Networking and Messaging

This feature provides tools for users to connect with one another, view profiles, and communicate through a private messaging system.

### Key Functionality

-   **Find Members**: A dedicated "Find Members" page (`FindMembersPage.tsx`) allows users to search for other community members by name, interests, or skills.
-   **Public Profiles**: Each user has a public profile (`PublicProfilePage.tsx`) that showcases their activity, contributions, and areas of expertise.
-   **Private Messaging**: The "Inbox" (`InboxPage.tsx`) provides a secure and private way for users to send and receive direct messages, facilitating one-on-one conversations.
-   **My Activity**: Users can track their own contributions and interactions within the community through the "My Activity" page (`MyActivityPage.tsx`).

## 5. Short-Form Video (Reels)

This feature brings a modern, engaging video experience to the community, allowing users to share and discover content in a short-form, vertical format.

### Key Functionality

-   **Watch Reels**: A dedicated "Reels" page (`ReelsPage.tsx`) provides an immersive viewing experience where users can swipe through a feed of short videos.
-   **Content Creation**: Users can upload their own video content, share quick tips, showcase projects, or post updates in a visually appealing format.
-   **Engagement**: The interface allows for quick engagement through likes, comments, and shares, fostering a dynamic and interactive content stream.
-   **Discovery**: The Reels feed is likely powered by a recommendation algorithm that surfaces content based on a user's interests and past interactions.
