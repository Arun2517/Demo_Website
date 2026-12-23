# ReelMint

**Created by:** G Arun  
**Purpose:** Demo / demonstration project only

> This project is provided for demonstration purposes only. It is not a production-ready video editing, AI processing, authentication, or payment service.

ReelMint is a browser-based prototype for turning long-form YouTube
content into short-form vertical clips. It presents an AI-assisted
clipping workflow with editable moments, caption styles, layout
controls, clip management, and INR pricing/checkout screens.

> **Project status:** This repository currently contains a single-page
> front-end prototype (`create_viral_clips_reelmint.html`). Video
> analysis, rendering, authentication, and payment flows are simulated
> in the browser. A production backend and integrations are not
> included.

## Features

-   **YouTube link entry:** Accepts common YouTube URL formats,
    including `youtube.com`, `youtu.be`, and Shorts links.
-   **Sample projects:** Load built-in sample videos to explore the
    studio without providing a video.
-   **Clip discovery interface:** Shows suggested moments with editable
    titles and transcripts.
-   **Clip editor controls:**
    -   Vertical (9:16), square (1:1), and portrait (4:5) aspect ratios
    -   Caption templates: Hormozi Bold, Minimal, Neon, Podcast, and
        Cinematic
    -   Caption position and highlight color
    -   Full vertical, dual-speaker split, and split-plus-gameplay
        layouts
    -   Auto-reframe and filler-word removal controls
-   **Clip library:** Save, review, and delete rendered-clip entries in
    **My Clips**.
-   **Caption export:** Download subtitle text in SRT format.
-   **Pricing UI:** Free preview, Creator and Pro Studio subscriptions,
    and one-time credit packs.
-   **Checkout UI:** UPI, card, and net-banking screens, promo-code
    field, and receipt download interface.
-   **Local workspace persistence:** Stores the prototype's workspace
    state in browser `localStorage`.

## Project structure

``` text
.
└── create_viral_clips_reelmint.html   # Complete single-page application
```

## Run locally

No build step or package installation is required.

1.  Download or clone the project files.
2.  Open `create_viral_clips_reelmint.html` in a modern browser.

For a local HTTP server (optional), run this command from the project
directory:

``` bash
python3 -m http.server 8000
```

Then open:

``` text
http://localhost:8000/create_viral_clips_reelmint.html
```

An internet connection is required for the externally hosted Tailwind
CSS, Inter font, and Lucide icon assets to load.

## How to explore the prototype

1.  Open the page and choose one of the sample videos, or paste a
    YouTube URL.
2.  Wait for the simulated analysis sequence to finish.
3.  Select suggested moments and edit their titles or transcript text.
4.  Choose a caption template, aspect ratio, caption position, highlight
    color, and layout.
5.  Adjust the auto-reframe and filler-word options.
6.  Start the simulated render flow.
7.  Visit **My Clips** to review saved entries and export SRT captions
    or the prototype's clip configuration.

## Important implementation notes

The current HTML is a **front-end demonstration**, not a complete
video-processing service:

-   Submitting a valid YouTube URL extracts its video ID, but does not
    download or analyze the actual YouTube video. The interface uses
    built-in sample moment data.
-   The analysis and render progress indicators are timed browser
    animations; they do not run AI inference or encode video.
-   The "Export HD Clip" action downloads a JSON clip configuration, not
    an MP4 video.
-   SRT files are generated from the available sample/editable
    transcript. Their timing is estimated across text chunks rather than
    derived from word-level speech timestamps.
-   Sign-in is a mock email-based UI flow. It does not authenticate an
    account or verify an email address.
-   Checkout is simulated in the browser. It does not contact a payment
    gateway, charge a payment method, or verify a UPI transaction. The
    success screen and transaction reference are demo behavior.
-   Workspace data is stored in the current browser's `localStorage`; it
    is not synchronized to a cloud account or shared between devices.
-   Pricing and promotional amounts are values displayed by this
    prototype and should be reviewed before any real commercial launch.

Do not enter real payment-card details or sensitive personal information
into this demo.

## External front-end assets

The page loads these assets from CDNs:

-   [Tailwind CSS](https://tailwindcss.com/) --- utility styling
-   [Inter](https://fonts.google.com/specimen/Inter) --- typography
-   [Lucide](https://lucide.dev/) --- interface icons

## Production work still required

To turn the prototype into a working service, the following components
need to be implemented and securely integrated:

1.  **Backend/API:** user accounts, authorization, project storage, job
    orchestration, and usage tracking.
2.  **Video ingestion:** validate source URLs, handle permitted media
    ingestion, and manage source availability and rights.
3.  **Transcription:** speech-to-text with word-level timestamps and
    speaker diarization.
4.  **Moment detection:** scoring and ranking candidate hooks using
    configurable retention/engagement signals.
5.  **Video rendering:** crop/reframe, speaker tracking, caption
    burn-in, audio handling, and MP4 encoding.
6.  **Storage and delivery:** secure media storage, job status,
    downloads, retention policies, and cleanup.
7.  **Authentication:** replace mock sign-in with a trusted identity
    provider and server-side sessions.
8.  **Payments:** integrate a compliant payment provider; verify payment
    status server-side using signed webhooks before granting credits.
9.  **Security and operations:** input validation, rate limiting,
    secrets management, logging, monitoring, privacy controls, and
    automated tests.

## Browser support

Use a recent version of Chrome, Edge, Firefox, or Safari. JavaScript and
`localStorage` must be enabled.

## License

No license is specified in the supplied project file. Add a `LICENSE`
file before distributing or accepting external contributions.
