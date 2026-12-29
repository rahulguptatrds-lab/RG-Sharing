# RG Sharing

A peer-to-peer file transfer page. Host the `outputs` folder on a public HTTPS static site. The sender selects one or more files, creates a one-time invite, and shares it using the device share menu or **Copy link**. The recipient opens the invite, reviews file names and sizes, and chooses **Receive files**.

## Privacy and security

WebRTC encrypts the direct browser connection. An optional passphrase adds AES-GCM encryption to each file chunk in the browser; use at least 12 characters and share the passphrase separately from the invite. The recipient must enter the matching passphrase before data is sent. Invite links expire after 10 minutes if no recipient connects and accept the transfer. The first connecting recipient claims the invite.

PeerJS Cloud handles signaling so the browsers can find each other. File bytes are sent directly between browsers and are not uploaded to the signaling service. The page needs a public HTTPS address and an internet connection to load the PeerJS client from unpkg.

## Limits

The receiver buffers each file in browser memory before download, so the practical file size depends on memory, browser limits, and the network. Keep the sender page open until all files arrive. Browsers may suspend background tabs even when a screen wake lock is requested. Some network combinations block direct peer connections; this demo has no TURN relay fallback.
