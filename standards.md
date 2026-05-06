# Standards & API Reference

> Project: Video Production Publishing · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

- **ISO/IEC 14496-10 — H.264 / AVC (Advanced Video Coding)** — The universal video codec; supported by virtually every device, browser, and media player; baseline for MP4 video publishing; the safest default codec for maximum compatibility in 2026. URL: https://www.iso.org/standard/75400.html

- **ISO/IEC 23008-2 — H.265 / HEVC (High Efficiency Video Coding)** — 50% better compression than H.264; used for 4K/HDR content delivery; licensing complexity makes it less preferable than AV1 for new platform deployments; widely used in Apple-centric workflows. URL: https://www.iso.org/standard/67660.html

- **ISO/IEC 23090-3 — AV1** — Royalty-free next-generation video codec from the Alliance for Open Media; 30-50% better compression than H.264; hardware encoder support maturing in 2026; primary codec for bandwidth-sensitive delivery, especially mobile-first audiences; replacing H.265/HEVC for web delivery. URL: https://www.iso.org/standard/80065.html

- **ISO/IEC 14496-12 — ISO Base Media File Format (ISOBMFF)** — The foundation for MP4, M4V, and M4A container formats; the universal container for video publishing; also the basis for CMAF (fragmented MP4) delivery in HLS and DASH. URL: https://www.iso.org/standard/83102.html

- **ISO/IEC 23000-19 — CMAF (Common Media Application Format)** — Unifies fragmented MP4 packaging for both HLS and DASH streams, eliminating duplicate packaging workflows; enables a single encoded stream delivered via either protocol. URL: https://www.iso.org/standard/71975.html

- **ISO/IEC 23009-1 — MPEG-DASH** — International standard for adaptive bitrate video streaming; codec-independent ABR streaming via MPD manifests; widely adopted for premium OTT video delivery alongside HLS. URL: https://www.iso.org/standard/83314.html

- **ISO/IEC 27001:2022** — Information security management; governs access controls, DRM, and content protection for video production platforms managing proprietary pre-release video content. URL: https://www.iso.org/standard/82875.html

### W3C & IETF Standards

- **RFC 8216 — HLS: HTTP Live Streaming** — Apple's IETF-standardised adaptive bitrate streaming protocol; the most widely supported video delivery protocol; required for iOS, tvOS, and macOS delivery; used by YouTube, Netflix, and virtually all major video platforms; fMP4 (CMAF) segments with M3U8 manifests. URL: https://datatracker.ietf.org/doc/html/rfc8216

- **W3C Media Source Extensions (MSE)** — W3C specification enabling JavaScript to feed media data to HTML5 `<video>` and `<audio>` elements; the browser API underlying HLS.js, dash.js, and all custom web video players for adaptive bitrate playback. URL: https://www.w3.org/TR/media-source/

- **W3C Encrypted Media Extensions (EME)** — W3C specification for DRM-protected video playback in browsers; integrates with CDM (Content Decryption Module) implementations (Widevine, PlayReady, FairPlay); required for premium video content protection in browser-based publishing platforms. URL: https://www.w3.org/TR/encrypted-media/

- **W3C WebCodecs API** — W3C specification providing low-level access to video and audio encoding/decoding in browsers without round-tripping to native code; enables efficient client-side video processing, transcoding previews, and thumbnail generation in browser-based video production tools. URL: https://www.w3.org/TR/webcodecs/

- **W3C MediaStream Recording API** — W3C specification for browser-based video capture (`MediaRecorder`); used for in-browser screen recording, webcam capture, and recording-to-publish workflows. URL: https://www.w3.org/TR/mediastream-recording/

- **RFC 6749 — OAuth 2.0** — Authorization framework used by all major video publishing platforms (YouTube, Vimeo, Brightcove, Wistia) for third-party app authorisation and programmatic video upload/management workflows. URL: https://datatracker.ietf.org/doc/html/rfc6749

- **RFC 7519 — JSON Web Token (JWT)** — Used for signed video access tokens providing time-limited playback access to private or paid video content in hosting platforms. URL: https://datatracker.ietf.org/doc/html/rfc7519

### Data Model & API Specifications

- **OpenAPI 3.1** — Used by Vimeo, Brightcove, Mux, and Cloudinary to describe their REST management APIs; enables SDK code generation and automated video workflow testing. URL: https://spec.openapis.org/oas/latest.html

- **WebVTT — Web Video Text Tracks** — W3C standard for timed text tracks (subtitles, captions, chapters, metadata) in HTML5 video; used for closed captions, translated subtitles, and interactive chapter navigation in published videos. URL: https://www.w3.org/TR/webvtt1/

- **tus Protocol (Resumable Upload)** — Open protocol for resumable file uploads over HTTP; used by Vimeo, Mux, and Cloudinary for reliable large video file uploads; supports pause/resume and upload progress tracking. URL: https://tus.io/

- **oEmbed** — Open standard for embedding video content from hosting platforms in third-party applications (Notion, Confluence, CMS platforms); YouTube, Vimeo, and Wistia all expose oEmbed endpoints for rich link previews. URL: https://oembed.com/

- **Schema.org VideoObject** — Structured data vocabulary for marking up video content to improve Google search visibility, rich results (video carousels), and knowledge graph understanding. URL: https://schema.org/VideoObject

### Security & Authentication Standards

- **Widevine DRM (Google)** — Google's Digital Rights Management system; the primary DRM for Android, Chrome, and non-Apple browsers; supports L1 (hardware), L2, and L3 security levels; required for Netflix/Disney+ level premium content protection. URL: https://widevine.com/

- **FairPlay Streaming (Apple DRM)** — Apple's DRM for iOS, iPadOS, macOS, and Apple TV content; required for premium content on HLS streams delivered to Apple devices. URL: https://developer.apple.com/streaming/fps/

- **PlayReady (Microsoft DRM)** — Microsoft's DRM for Windows, Xbox, and Edge browser; used alongside Widevine for comprehensive cross-platform premium content protection. URL: https://www.microsoft.com/playready/

- **GDPR Article 9 — Biometric Data** — AI facial recognition, speaker identification, and emotion recognition features in video production platforms require explicit consent; automatic speaker diarisation of recorded interviews is subject to GDPR biometric data requirements. URL: https://gdpr-info.eu/art-9-gdpr/

- **GDPR Article 32 — Security of Processing** — Video platforms must encrypt unreleased content at rest and in transit; access controls must prevent unauthorised access to pre-release videos and editorial drafts. URL: https://gdpr-info.eu/art-32-gdpr/

- **WCAG 2.2 — Web Content Accessibility Guidelines** — Success Criterion 1.2.2 (Captions Prerecorded) and 1.2.5 (Audio Description) govern accessibility requirements for published video content; platforms must support caption/subtitle upload and display. URL: https://www.w3.org/TR/WCAG22/

- **ADA / Section 508 (US)** — Requires video captions for content shared in public or government contexts; drives caption generation requirements in video publishing platforms. URL: https://www.access-board.gov/ict/

- **SOC 2 Type II** — Required enterprise compliance certification for SaaS video hosting and publishing platforms; Vimeo, Brightcove, Wistia, and Mux maintain SOC 2 Type II compliance. URL: https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2

- **OWASP API Security Top 10 (2023)** — Governs REST API security for video management APIs; API1 (Broken Object Level Authorization) is critical for ensuring creators can only access their own video assets. URL: https://owasp.org/API-Security/

### MCP Server Specifications

Video production and publishing platforms are developing MCP integrations for AI-assisted workflows:

- **Cloudinary MCP Server (Beta, 2026)** — Cloudinary has released AI agent tools and MCP server support in beta; enables AI agents to manage media assets, apply video transformations, and query the Cloudinary media library via MCP. URL: https://cloudinary.com/documentation

- **Vimeo AI API (Enterprise, April 2026)** — Vimeo released nine new REST API endpoints (April 24, 2026) for AI-powered transcription, subtitle translation, audio dubbing, and AskAI video Q&A — programmatically accessible for Enterprise users; represents the AI-native publishing workflow direction.

- **FFmpeg MCP Pattern** — Emerging architecture: AI agents compose FFmpeg commands via MCP server tools for video processing tasks (trimming, transcoding, watermarking, thumbnail extraction); ffmpeg-mcp community servers enable natural-language video processing.

---

## Similar Products — Developer Documentation & APIs

### YouTube Data API v3

- **Description:** REST API for managing YouTube channels, videos, playlists, comments, and analytics; enables programmatic video upload, metadata management, and thumbnail setting; quota-limited (10,000 units/day free, additional quotas require application); the dominant video publishing distribution channel.
- **API Documentation:** https://developers.google.com/youtube/v3/docs
- **SDKs/Libraries:** Google API client libraries (Python, Java, .NET, Go, JavaScript, PHP, Ruby); google-auth for OAuth 2.0; youtube-dl / yt-dlp for download
- **Developer Guide:** https://developers.google.com/youtube/v3/getting-started
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, HTTPS-only, HLS/DASH (playback), WebVTT captions
- **Authentication:** OAuth 2.0 (user authorization for channel management); API key (public data read-only)

### Vimeo API

- **Description:** REST API for professional video hosting and publishing; video upload (tus protocol), playback management, DRM, analytics, and team collaboration; AI API (Enterprise, April 2026) adds transcription, subtitle translation, audio dubbing, and AskAI endpoints.
- **API Documentation:** https://developer.vimeo.com/api/reference
- **Vimeo OTT/VHX API:** https://dev.vhx.tv/docs/api/
- **SDKs/Libraries:** vimeo-python; vimeo.js; vimeo-ruby; vimeo-php
- **Developer Guide:** https://developer.vimeo.com/api/guides/start
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, tus (resumable upload), HLS/DASH (playback), Widevine/FairPlay DRM (Enterprise), WebVTT
- **Authentication:** OAuth 2.0 (authorization code flow); personal access tokens; app tokens

### Brightcove (Video Cloud API)

- **Description:** Enterprise video platform with Video Cloud APIs for content management and playback; Zencoder for high-volume cloud transcoding; Player API for customisable HTML5 video player; strong in broadcast, media, and enterprise OTT; CMS API, Playback API, Analytics API, Live API.
- **API Documentation:** https://apis.support.brightcove.com/
- **SDKs/Libraries:** brightcove-player-sdk-ios; brightcove-player-sdk-android; Brightcove Player SDK (JavaScript); Node.js CMS API samples
- **Developer Guide:** https://apis.support.brightcove.com/general/
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0 (client credentials), tus (upload), HLS/DASH, Widevine/FairPlay/PlayReady DRM, WebVTT, MRSS
- **Authentication:** OAuth 2.0 client credentials (BC_TOKEN + client ID/secret)

### Wistia

- **Description:** B2B marketing-focused video hosting with viewer analytics, heatmaps, lead capture, and CTA overlays; REST API (v2026.01, v2026.03) for media management, audience data, and embedding; strong in product demos and gated content.
- **API Documentation:** https://docs.wistia.com/
- **SDKs/Libraries:** REST API (JSON); wistia-js player API; embed code API; Zapier integration
- **Developer Guide:** https://docs.wistia.com/docs/making-api-requests
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, API tokens, oEmbed, HLS playback, WebVTT
- **Authentication:** API token (read token for public data, full-access token for management)

### Mux (Video Infrastructure API)

- **Description:** Developer-focused video API platform for building custom publishing applications; REST API for video upload, encoding (per-title encoding), delivery (HLS/DASH), and real-time quality analytics (Mux Data); open-source React player components.
- **API Documentation:** https://docs.mux.com/api-reference
- **SDKs/Libraries:** mux-node; mux-python; mux-go; mux-ruby; @mux/mux-player-react; @mux/mux-uploader-react
- **Developer Guide:** https://docs.mux.com/
- **Standards:** REST/JSON (OpenAPI 3.1), OAuth 2.0 (token-based), HLS (CMAF), MPEG-DASH, AV1/H.264/H.265, WebVTT, tus (upload)
- **Authentication:** API token (Basic Auth: Token ID + Secret); JWT signed playback tokens

### Cloudinary (Video API)

- **Description:** Cloud media platform with video transformation, optimization, and delivery APIs; URL-based video transformations (resize, transcode, trim, watermark, AI background removal); global CDN delivery; MCP server (beta 2026) for AI agent media management.
- **API Documentation:** https://cloudinary.com/documentation/cloudinary_video
- **SDKs/Libraries:** cloudinary-python; cloudinary-node; cloudinary-java; cloudinary-php; cloudinary-ruby; cloudinary-ios; cloudinary-android
- **Developer Guide:** https://cloudinary.com/documentation
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0 (API key auth), HLS (CMAF), MPEG-DASH, AV1/H.264/H.265, WebVTT, oEmbed
- **Authentication:** API key + API secret (Basic Auth or signed upload preset)

### FFmpeg (Open Source)

- **Description:** Open-source (LGPL/GPL) multimedia framework and library for video encoding, decoding, transcoding, muxing, demuxing, streaming, and processing; the foundation of the entire video production ecosystem; used by VLC, Chrome, Firefox, and virtually all video processing pipelines.
- **API Documentation:** https://ffmpeg.org/documentation.html
- **SDKs/Libraries:** libavcodec, libavformat, libavfilter (C libraries); fluent-ffmpeg (Node.js); ffmpeg-python; moviepy (Python, FFmpeg wrapper); PyAV (Python bindings)
- **Developer Guide:** https://ffmpeg.org/ffmpeg.html
- **Standards:** Supports 100+ video/audio codecs and container formats (H.264, H.265, AV1, VP9, MP4, WebM, MKV, HLS, DASH, etc.); LGPL/GPL licence
- **Authentication:** Not applicable (local processing library)

---

## Notes

- **AV1 reaching production maturity in 2026**: AV1's royalty-free status and 30-50% compression advantage over H.264 are driving adoption in new video platforms; hardware encoder support is maturing in 2026; Mux, Cloudinary, and Brightcove are all enabling AV1 encoding.

- **Vimeo AI API (April 2026)**: Vimeo's nine new AI REST endpoints (transcription, subtitle translation, audio dubbing, AskAI) represent the leading edge of AI-native video publishing workflows accessible via API; available to Enterprise tier.

- **Cloudinary MCP Server (Beta 2026)**: Cloudinary's MCP server beta enables AI agents to programmatically manage and transform video assets; the first major video platform to release a production-ready MCP integration.

- **tus resumable upload protocol**: All modern video platforms (Vimeo, Mux, Cloudinary) use the tus open protocol for reliable large file video uploads; platforms building their own upload infrastructure should implement tus rather than basic HTTP multipart.

- **WebVTT captions as accessibility baseline**: WCAG 2.2 SC 1.2.2 requires closed captions for all prerecorded video; all video publishing platforms must support WebVTT subtitle upload and display; AI-generated captions (Whisper or platform-native) are table stakes.

- **DRM landscape**: Widevine (Google, Android/Chrome), FairPlay (Apple, iOS/Safari), and PlayReady (Microsoft, Windows/Xbox) form the DRM triangle for premium content protection; multi-DRM platforms (BuyDRM, Pallycon, EzDRM) provide unified licensing servers.

- **Open-source landscape**: FFmpeg (LGPL/GPL) is the indispensable open-source video processing engine; HLS.js (Apache 2.0) and Video.js (Apache 2.0) are the leading open-source web video players; Remotion (Remotion licence) enables React-based programmatic video generation.
