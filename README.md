# StarVibe

Live voice room and social vibe application concept.

## Core Features
- Free mode for joining rooms, listening/talking, chat, moments, and profile
- Theme-based live vibe rooms with interactive mic seats and live reactions
- Diamonds store for gifts, vibe boosts, and special in-app features
- VIP membership plans for extra perks and badges

## Build Size Target (35-40 MB)
- Target release package size around 35-40 MB
- Use Android App Bundle (.aab) and ABI split (arm64-v8a) when building
- Keep images in WebP and animations lightweight (Lottie where suitable)
- Load heavy media, gifts, and game assets from cloud/CDN rather than bundling everything locally
- Remove unused libraries and assets before release builds
