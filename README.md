# Kiber.Chat iOS

Secure Matrix messenger by [Kiberos](https://kiberos.ai).

This is a fork of [Element X iOS](https://github.com/element-hq/element-x-ios) with Kiberos branding.

## About

Kiber.Chat is a Matrix client that provides:
- End-to-end encrypted messaging
- Voice and video calls
- Group chats and spaces
- File sharing
- Cross-device sync

The app connects to the Kiberos Matrix homeserver at `matrix.kiber.chat`.

## Building

```bash
# Clone the repository
git clone https://github.com/Kiberos-ai/kiber-chat-ios.git
cd kiber-chat-ios

# Generate Xcode project
xcodegen generate

# Open in Xcode
open ElementX.xcodeproj
```

**Note:** You need to update `DEVELOPMENT_TEAM` in `app.yml` with your Apple Developer Team ID before building.

## License

AGPL-3.0 - See [LICENSE](LICENSE)

This project is based on Element X iOS by Element (https://element.io).
Original copyright notices are preserved as required by AGPL.

## Source Code

The source code for this application is available at:
https://github.com/Kiberos-ai/kiber-chat-ios

## Original Project

Element X iOS is developed by Element. Visit the original project:
- Repository: https://github.com/element-hq/element-x-ios
- Website: https://element.io
