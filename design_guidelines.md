# Design Guidelines: Live Streaming Social Platform

## Design Approach
**Reference-Based Approach** drawing from BIGO.tv, Tango.me, and TikTok Live patterns. These platforms prioritize visual engagement, social interaction, and gamified experiences with vibrant, mobile-first designs.

## Typography System

**Font Families:**
- Primary: Inter or Poppins (modern, clean sans-serif)
- Accent: Montserrat Bold for CTAs and highlights

**Hierarchy:**
- Page Titles: 2xl-3xl, font-bold
- Stream Titles: lg-xl, font-semibold
- Usernames: base-lg, font-medium
- Body Text: sm-base, font-normal
- Metadata (viewers, time): xs-sm, font-normal
- Gift Values/Coins: lg, font-bold

## Layout System

**Spacing Primitives:** Tailwind units of 2, 4, 6, and 8 for consistency
- Component padding: p-4 to p-6
- Section gaps: gap-4 to gap-6
- Vertical spacing: space-y-6 to space-y-8

**Grid Structures:**
- Mobile: Single column (grid-cols-1)
- Tablet: 2 columns (md:grid-cols-2)
- Desktop: 3-4 columns for stream cards (lg:grid-cols-3, xl:grid-cols-4)

## Core Component Library

### Navigation
**Top Navigation Bar:**
- Fixed header with logo, search bar, user profile, and coin balance
- Mobile: Bottom navigation with icons (Home, Discover, Go Live, Following, Profile)
- Height: h-16, with shadow and backdrop blur

### Stream Cards (Primary Content Unit)
- Aspect ratio: 9:16 portrait for mobile feel
- Rounded corners (rounded-xl)
- Overlay gradient on thumbnails for text readability
- Live badge: Absolute positioned top-left with red indicator
- Viewer count with eye icon: Top-right
- Streamer avatar: Small circular overlay at bottom-left
- Username and title: Below thumbnail
- Interactive hover state: Slight scale transform

### Video Player Interface
**Full-Screen Stream View:**
- Video container fills viewport
- Floating UI elements overlay video:
  - Top bar: Back button, streamer info, follow button, share
  - Side panel: Live chat (scrollable, semi-transparent background with blur)
  - Bottom bar: Gift tray, message input, viewer list
- Chat messages: Speech bubble style with user avatars
- Gift animations: Floating SVG graphics with counters

### User Profiles
- Cover photo area (h-32 to h-48)
- Avatar: Large circular (-mt-16 overlap with cover)
- Stats row: Followers, Following, Total Viewers (grid-cols-3)
- Action buttons: Follow/Unfollow, Gift, Share (horizontal flex)
- Stream grid: Past broadcasts in 2-3 column grid
- Bio section: max-w-prose for readability

### Gifting System
**Gift Panel:**
- Horizontal scrollable gift categories
- Grid of gift items (grid-cols-4 to grid-cols-6)
- Each gift card: Icon, name, coin value
- Selected state: Border highlight
- Send button: Large, prominent at bottom

### Discovery Feed
- Category tabs: Horizontal scroll (Gaming, Music, Talk Shows, etc.)
- Featured streams: Larger cards at top (2:3 aspect ratio)
- Trending section: Badge-decorated cards
- Infinite scroll pattern

### Forms & Inputs
**Message Input (Chat):**
- Rounded-full input field
- Icon buttons for emojis and gifts inline
- Send button integrated into input
- Floating above video player with backdrop blur

**Profile Edit:**
- Standard form layout with clear labels
- Avatar upload with preview
- Bio textarea with character count
- Save button: Full-width on mobile

## Interaction Patterns

**Live Indicators:**
- Pulsing animation on "LIVE" badges
- Real-time viewer count updates
- Smooth scroll for chat messages

**Engagement Actions:**
- Heart/like button with animation on tap
- Gift sending with flying animation to streamer
- Follow button state change with haptic feedback feel

**Navigation Flow:**
- Swipe gestures between streams (mobile)
- Pull-to-refresh on feed pages
- Modal overlays for profiles and gifts (slide up from bottom on mobile)

## Images

**Profile Avatars:** Circular, consistent sizes (w-10 h-10 for small, w-20 h-20 for medium, w-24 h-24 for large)

**Stream Thumbnails:** Auto-generated from live stream or uploaded preview images, portrait orientation

**Cover Photos:** Wide banners for user profiles (16:9 or 21:9 aspect ratio)

**Gift Icons:** Colorful SVG illustrations (diamonds, roses, cars, crowns), sized 48x48 to 64x64

**No large hero image** - Content feed starts immediately after top navigation

## Responsive Strategy

**Mobile-First Priority:**
- Single column layouts dominate
- Bottom navigation for thumb-friendly access
- Full-screen video viewing
- Swipe-based interactions

**Desktop Enhancements:**
- Multi-column stream grids
- Persistent side chat panel during streams
- Hover previews on stream cards
- Larger gift selection interface

## Accessibility

- Sufficient contrast for text overlays on video
- Keyboard navigation for all interactive elements
- Screen reader labels for icon-only buttons
- Focus indicators on all interactive components
- Alternative text for user avatars and gift icons