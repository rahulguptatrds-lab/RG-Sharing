# RG Sharing

A single-page peer-to-peer file transfer demo. Host the `outputs` folder on a public HTTPS static site. The sender chooses a file and creates a link; the receiver opens that link and the transfer starts automatically. Each link is intended for one recipient and expires after the transfer. The sender must keep their page open and online until the download finishes.

## How it works

PeerJS Cloud handles connection signaling so the recipient's browser can find the sender. File bytes travel directly between the two browsers and are not uploaded to the signaling service. A public HTTPS site address is required: a local `file://` page cannot be opened by someone else from WhatsApp. The PeerJS client library is loaded from unpkg, so users need internet access to load the app.

## Practical limits

There is no guaranteed unlimited size or speed. The receiver buffers the incoming file in browser memory before downloading, so practical size depends on available memory, browser limits, and network conditions. Sender upload speed and receiver download speed set the transfer rate. Some network combinations block direct peer connections; this demo has no TURN relay fallback. A production large-file service should stream to disk where supported and configure reliable signaling and optional TURN infrastructure.


