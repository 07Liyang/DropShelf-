# DropShelf MVP

## Problem

Moving text, links, images, and files between temporary or unmanaged
devices can be inconvenient, especially when users do not want to install
software or sign in to a personal account.

## Target Users

People who need to quickly transfer small pieces of information between
a phone, laptop, tablet, test device, or shared computer.

## Product Positioning

DropShelf is a temporary multi-device collaboration space rather than a
one-time transfer tool or online clipboard.

Participants with access to the same active room can contribute content from
any device. Room content remains available until it is explicitly deleted or
the room expires.

A device does not need to remain continuously online. If it disconnects and
returns before the room expires, it retrieves items created while it was
offline and then continues receiving real-time updates.

## Core User Journey

1. Create a temporary room by entering a room name and selecting an
   expiration period, such as 1 hour, 24 hours, or 7 days.
2. Receive a shareable URL, QR code, and six-character alphanumeric
   access code.
3. Open or join the room on another device.
4. Contribute text, links, images, and files from any participating device.
5. See new items appear on currently connected devices in real time.
6. Disconnect a device and return before the room expires.
7. Retrieve items created while that device was offline, then continue
   receiving real-time updates.
8. Copy text and links, download files, or delete items.
9. The room and its contents are automatically deleted after the selected
   expiration period.

## MVP Features

- Anonymous temporary rooms
- Custom room name
- Configurable expiration period
- Six-character alphanumeric access code
- Shareable room URL
- QR-code invitation
- Bidirectional contribution from participating devices
- Durable room content until deletion or room expiration
- Offline catch-up when a device reconnects
- Text items
- Link items
- Image upload, preview, and download
- File upload, preview (when supported), and download
- Real-time synchronization
- Item deletion
- Automatic room expiration and cleanup
- Responsive support for mobile and desktop browsers

## Out of Scope for the MVP

- User accounts
- OAuth authentication
- Permanent rooms
- Browser extension
- AI-based classification
- Semantic search
- Collaborative roles and permissions
- Duplicate-content detection
- Smart cleanup suggestions
- Offline item creation and queued sending
- Push notifications to disconnected devices
- Access to room history after expiration
- End-to-end encryption
- Product data extraction or scraping

## Possible Post-MVP Features

- User registration and login
- Saving temporary rooms as permanent workspaces
- Search across saved items
- Browser extension and mobile share integration
- AI-assisted item classification
- Semantic search
- Duplicate-content detection
- Smart cleanup suggestions
- Optional client-side end-to-end encryption
