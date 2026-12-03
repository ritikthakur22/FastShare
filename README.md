# FastShare

**Fast, private peer-to-peer file, text, link, and live collaborative code sharing — directly between devices, with no account and no cloud storage.**

[![Live Web App](https://img.shields.io/badge/Web%20App-fastshare.ritikthakur.com.np-0A7F62?style=for-the-badge)](https://fastshare.ritikthakur.com.np)
[![Live CodeShare](https://img.shields.io/badge/CodeShare-/code-6366F1?style=for-the-badge&logo=codemirror&logoColor=white)](https://fastshare.ritikthakur.com.np/code)
[![Google Play](https://img.shields.io/badge/Google%20Play-FastShare-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.crdy.fastshare)
[![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)](LICENSE)

---

## Preview

![FastShare Web Interface](screenshots/web-preview.png)

---

## Overview

FastShare lets you send files, photos, videos, text, and links across devices in seconds—whether you're on the same Wi-Fi network or across the internet.

- **Zero-Install Browser Client:** Open [fastshare.ritikthakur.com.np](https://fastshare.ritikthakur.com.np) on any device with a modern browser.
- **Live Collaborative CodeShare (`/code`):** Share and co-edit code snippets in real time over WebSockets using **CodeMirror 6** and **Yjs CRDT** with 11 languages, QR codes, and 24-hour sliding TTL.
- **Direct Peer-to-Peer Transfers:** Files stream directly between devices over **WebRTC DataChannels**—never stored on or routed through a cloud server.
- **Cross-Platform Ecosystem:** Works seamlessly between browsers and the [FastShare Android App](https://play.google.com/store/apps/details?id=com.crdy.fastshare).
- **Flexible Discovery:**
  - **Same Network:** Automatic discovery for devices behind the same public IP.
  - **Device Pairing:** Persistent 6-digit pairing codes / QR codes for trusted devices.
  - **Public Rooms:** Instant 5-letter room codes for cross-network sharing.
- **Privacy First:** No accounts, no tracking, no analytics, and no server-side file storage.

---

## Live Collaborative CodeShare (`/code`)

Need to send a code snippet or pair-program across devices without logging into anything?

1. Open **[https://fastshare.ritikthakur.com.np/code](https://fastshare.ritikthakur.com.np/code)** to start a private draft.
2. Paste or write your code and pick a language (`JavaScript`, `TypeScript`, `Python`, `HTML`, `CSS`, `JSON`, `SQL`, `Markdown`, `C / C++`, `Java`, or `Plain Text`).
3. Click **Share** to generate a live room link & QR code — for example:
   ```text
   https://fastshare.ritikthakur.com.np/code/my-snippet
   ```
4. Open the link on any phone or laptop to edit together in real time (pads stay active for 24 hours of inactivity, up to 200 KB).

---

## Links

- **Live Website:** https://fastshare.ritikthakur.com.np
- **Live CodeShare Editor:** https://fastshare.ritikthakur.com.np/code
- **Android App (Google Play):** https://play.google.com/store/apps/details?id=com.crdy.fastshare
- **Author & Portfolio:** https://www.ritikthakur.com.np

---

## License

Copyright (c) 2026 Ritik Thakur. All rights reserved.  
This repository is a public showcase. See [LICENSE](LICENSE) for full terms.
