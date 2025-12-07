# Music Ownership Platform - Project Scope

## Project Purpose

A mobile-first music platform that empowers users to build, curate, and enjoy their personal music collections without algorithmic interference. The platform champions media ownership over streaming, creating a purposeful and intentional listening experience. By providing tools for music management, playlist curation, and social discovery (similar to Letterboxd's film-tracking model), the platform transforms music consumption from passive streaming to active collection and curation.

## Core Objectives

1. **Ownership First**: Enable users to own and control their music library
2. **Purposeful Listening**: Create an intentional, distraction-free listening experience
3. **Social Curation**: Build community around music discovery through user profiles and collections
4. **Seamless Management**: Make uploading, organizing, and listening to personal music effortless
5. **Quality Experience**: Deliver high-fidelity playback with intuitive controls

---

## Roadmap & Features

### Short-term Goals (MVP - 3-4 months)

**Core Features:**
- ✅ User authentication and profile creation
- ✅ Music file upload (MP3, FLAC, M4A support)
- ✅ Local music library with metadata display (artist, album, artwork)
- ✅ Basic music player with essential controls:
  - Play/pause, skip, seek
  - Volume control
  - Shuffle and repeat modes
- ✅ Simple playlist creation and management
- ✅ Search functionality (songs, artists, albums)
- ✅ Clean, intuitive homepage with quick access to:
  - Recently played
  - Playlists
  - Full library

**Technical Goals:**
- Establish core architecture
- Set up cloud storage for music files
- Implement secure file transfer
- Basic offline playback support

### Medium-term Goals (6-9 months)

**Enhanced Features:**
- 📱 Advanced music player features:
  - Equalizer settings
  - Sleep timer
  - Crossfade between tracks
  - Queue management
- 📱 Enhanced library organization:
  - Album view
  - Artist pages
  - Genre filtering
  - Smart collections
- 📱 Profile enhancement (Letterboxd-style):
  - Favorite albums/songs display
  - Listening statistics
  - "Recently played" history
  - Personal bios and profile customization
- 💻 **Web companion app launch**:
  - Bulk music upload interface
  - Drag-and-drop file management
  - Automatic metadata editing
  - CD ripping guide/integration
  - Secure device pairing for file transfer
- 🎨 Advanced playlist features:
  - Collaborative playlists
  - Playlist covers
  - Playlist descriptions and notes

**Technical Goals:**
- Implement web app infrastructure
- Build secure file sync between web and mobile
- Enhanced audio processing pipeline
- Background playback optimization

### Long-term Goals (12+ months)

**Social & Discovery Features:**
- 👥 Social profiles:
  - Follow other users
  - Share playlists publicly
  - Music "reviews" or notes (Letterboxd-style)
  - Activity feed of friends' listening
- 🎵 Discovery tools (non-algorithmic):
  - Curated playlists by community members
  - Genre-based exploration
  - Decade/era browsing
  - Community charts (most saved songs, popular albums)
- 📊 Advanced statistics:
  - Listening trends over time
  - Top artists/albums/genres
  - Listening milestones
  - Year-in-review features

**Platform Expansion:**
- 🖥️ Desktop applications (macOS, Windows)
- 🔄 Advanced sync across all devices
- 🎨 Theming and customization options
- 🔌 Integration with music metadata services (MusicBrainz, Last.fm)
- 📻 Import tools for various sources (Bandcamp, personal CD collections)

---

## Recommended Tech Stack

### Option 1: Native iOS + Modern Web Stack (RECOMMENDED)

**iOS App:**
- **Swift + SwiftUI**
  - *Why*: Native performance, best iOS experience, access to all Apple frameworks
  - *Why*: SwiftUI provides modern declarative UI with minimal code
  - *Why*: Deep integration with iOS media APIs (AVFoundation)
  - *Why*: Excellent audio playback capabilities
  - *Cons*: iOS-only (would need separate Android app later)

**Backend:**
- **Node.js + Express** or **Python + FastAPI**
  - *Why*: Fast development, excellent for file handling
  - *Why*: Large ecosystem for music metadata processing
  - *Why*: Good WebSocket support for real-time sync

**Database:**
- **PostgreSQL**
  - *Why*: Robust relational data for user accounts, playlists, metadata
  - *Why*: Excellent querying capabilities for music library
  - *Why*: JSON support for flexible metadata storage

**File Storage:**
- **AWS S3** or **Backblaze B2**
  - *Why*: Scalable, reliable object storage
  - *Why*: Cost-effective for large files
  - *Why*: CDN integration for fast downloads
  - *Alternative*: Backblaze B2 is ~80% cheaper than S3

**Web App:**
- **React + TypeScript**
  - *Why*: Industry standard, great for file upload interfaces
  - *Why*: Rich ecosystem for drag-and-drop, file management
  - *Why*: Can share types with backend

**Authentication:**
- **Firebase Auth** or **Auth0**
  - *Why*: Secure, battle-tested auth flows
  - *Why*: Multi-device session management
  - *Why*: Social login options for future

---

### Option 2: Cross-Platform Approach

**Mobile App:**
- **React Native** or **Flutter**
  - *Why*: Write once, deploy to iOS and Android
  - *Why*: Faster development if Android is planned
  - *Cons*: Less native feel, potential performance issues with audio
  - *Cons*: More complex audio processing setup

**Backend/Web:** (Same as Option 1)

---

### Option 3: Serverless Architecture

**iOS App:** Swift + SwiftUI (same)

**Backend:**
- **Firebase** (Auth, Firestore, Cloud Storage, Cloud Functions)
  - *Why*: Minimal backend code, focus on app features
  - *Why*: Real-time sync built-in
  - *Why*: Generous free tier
  - *Cons*: Vendor lock-in, costs can scale unpredictably
  - *Cons*: Less control over infrastructure

---

## Recommended Stack: **Option 1**

**Rationale:**
1. **Native iOS** provides the best user experience for your core audience
2. **PostgreSQL** gives you flexibility and power for complex queries
3. **S3/B2** are industry standards for file storage
4. **React web app** allows for feature-rich upload experience
5. This stack is **proven, scalable, and maintainable**

---

## Architecture Overview

```
┌─────────────────┐         ┌──────────────────┐
│   iOS App       │◄────────►│  Web Upload App  │
│  (Swift/UI)     │          │  (React)         │
└────────┬────────┘          └────────┬─────────┘
         │                            │
         │        ┌───────────────────┘
         │        │
         ▼        ▼
    ┌─────────────────────┐
    │   REST API Backend  │
    │   (Node/Python)     │
    └──────────┬──────────┘
               │
       ┌───────┴────────┐
       │                │
       ▼                ▼
┌─────────────┐  ┌─────────────┐
│ PostgreSQL  │  │   S3/B2     │
│  (Metadata) │  │ (Audio Files)│
└─────────────┘  └─────────────┘
```

---

## Core Values & Design Principles

### Clear Navigation and Interface
Your users should feel comfortable intuitively navigating through the app. It should be easy for users to find what they are looking for, whether they are searching for a specific song, browsing a playlist, or accessing their profile.

### Natural Listening Experience
Listening to music should feel easy and natural. Build shuffle, timing, and tuning options in the player. Users should be able to feature favorite songs or arrange them into personal playlists. The music player should be easy to use, with options to adjust volume, repeat, and shuffle while providing a high-quality listening experience.

### Homepage First
The homepage is the first screen that people see when they open the application. Ensure that the main music app features are easy to access straight from the homepage.

### De-Algorithmed Experience
Promote purposeful, intentional music consumption by avoiding algorithmic recommendations. Discovery should be human-curated and community-driven.

---

## Next Steps

To move forward, we can:

1. **Set up the iOS project structure** with SwiftUI
2. **Design the data models** (User, Song, Album, Playlist)
3. **Create wireframes** for key screens (homepage, player, library)
4. **Set up a basic backend** with file upload endpoints
5. **Define the API contract** between mobile and web apps
