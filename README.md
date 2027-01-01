**[Zoom Scraper](https://apify.com/dz_omar/zoom-scraper?fpr=smcx63)** extracts **video download links, transcripts and metadata** from **Zoom cloud recordings**, **Zoom Clips** and **Zoom Events** sessions — on `zoom.us` and `zoomgov.com` alike. Paste a recording link and get its title, date, length and transcript (SRT, VTT, TXT or XML), and optionally the video file itself. **1,000 recordings cost $0.95, Apify usage included.**

Perfect for **educators**, **business teams** and **content creators** who need to archive, analyze or repurpose their Zoom content without coding.

## What does Zoom Scraper do?

- **Every Zoom surface** — cloud recordings on commercial, vanity and government (`zoomgov.com`) tenants, Zoom Clips and Zoom Events sessions. The surface is identified from the link; there is no mode to choose.
- **Subtitle files that work** — SRT, VTT, TXT and XML, each with correct start *and* end times on every cue, so subtitle files load in players without editing. Speaker labels are kept wherever Zoom provides them.
- **The right recording** — on a replay page that holds several recordings ("Total 2 Recordings"), the link you paste decides which one is extracted.
- **Video files on request** — the video is transferred into the run's storage and returned as a direct download link, with run resources sized from a measurement of the actual file.
- **Nothing disappears** — every extracted recording is one row; a link that could not be read is listed in the `FAILED_LINKS` record with a plain-language reason, and is not billed.
- **Smart link detection** — Loom, YouTube, Vimeo, Teams and other non-Zoom links are named, and pointed at the right Actor where one exists.

### What data can you extract from Zoom recordings?

| Category | Fields |
|---|---|
| Recording | `title`, `recordingType` (recordings, clips, events), `startTime` (ISO 8601), `duration`, `duration_seconds`, `source_size_mb` |
| Video file | `video_downloaded`, `video_url`, `video_name`, `video_size` |
| Transcript | `has_transcript`, `transcript_info.transcript`, `transcript_info.transcript_url`, `transcript_info.segment_count` |
| Outcome | `status` (success, partial_success), `error`, `url` |
| Links that could not be read | `FAILED_LINKS` record: `url`, `status` (failed, skipped), `error`, `error_code`, `recommended_actor` |

### Why use Zoom Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring** and **integrations** (Make, Zapier, n8n, webhooks) without managing infrastructure. A metadata-and-transcript run over a handful of links finishes in seconds and costs a few cents.

## How to scrape Zoom recordings

1. Open [Zoom Scraper](https://apify.com/dz_omar/zoom-scraper?fpr=smcx63) in Apify Console.
2. Paste one or more Zoom recording, clip or event links into **Zoom Recording URLs**. If a cloud recording asks for a passcode, enter it in **Recording Passcode**.
3. Choose whether to **Download Video Files** (turn it off when you only need transcripts and metadata — much faster).
4. Pick a **Transcript Format** (SRT by default) and, if you want subtitle files, turn on **Save Transcript Files**.
5. Click **Start** and wait for the run to finish.
6. Download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape Zoom recordings?

**1,000 recordings cost $0.95, Apify's platform usage included.** You pay per extracted recording, plus $0.00005 for each run.

| Price per 1,000 | No paid plan | Starter | Scale | Business and higher |
|---|---|---|---|---|
| Result (one row per extracted recording) | $0.95 | $0.95 | $0.855 | $0.76 |

- **100 extracted recordings** cost about **$0.095**.
- Links that failed or were skipped are not results: they are listed in the `FAILED_LINKS` record of the run's key-value store and are not billed. Check that your links open in a browser before a large run.
- **Video files:** with **Download Video Files** on, each transfer runs [Universal Downloader](https://apify.com/dz_omar/universal-downloader?fpr=smcx63) as a second Actor in your account, with its own charge. Turn it off for transcripts and metadata only.

## Input and output examples

### Input

```json
{
  "zoom_urls": [
    { "url": "https://zoom.us/rec/play/example" },
    { "url": "https://events.zoom.us/video/example" },
    { "url": "https://zoom.us/clips/share/example" }
  ],
  "download_videos": false,
  "downloadTranscript": true,
  "outputFormat": "srt"
}
```

| Input field | Default | What it does |
|---|---|---|
| `zoom_urls` | — | The Zoom links to process: cloud recordings, Zoom Clips and Zoom Events sessions |
| `passcode` | — | The passcode of protected cloud recordings: one for all links, or one line per recording (`<link> <passcode>`). Stored encrypted |
| `download_videos` | `true` | Transfer the video file into the run's storage (original MP4 quality) and return a download link |
| `downloadTranscript` | `false` | Also store each transcript as a downloadable subtitle file and return its link |
| `outputFormat` | `"srt"` | `srt` (most compatible), `vtt` (HTML5 video), `txt` (text grouped by speaker, no timestamps), `xml` (every field, per-segment speaker and timing) |

### Output

Every recording extracted is one row in the dataset. A link that could not be read never disappears without an explanation: it is listed, with the reason, in the `FAILED_LINKS` record of the run's key-value store (not billed).

### Cloud recording (`zoom.us` / `zoomgov.com`)

```json
{
  "_source": "zoom-scraper",
  "source_url": "https://usdot.zoomgov.com/rec/play/1BDKMjpmHZvv0u4iOzIJ...",
  "url": "https://usdot.zoomgov.com/rec/play/1BDKMjpmHZvv0u4iOzIJ...",
  "status": "success",
  "title": "FHWA Lighting Handbook Webinar - 12 December 2023",
  "recordingType": "recordings",
  "startTime": "2023-12-13T03:32:47.000Z",
  "duration": "1:54:21",
  "duration_seconds": 6861,
  "source_size_mb": 192,
  "video_downloaded": false,
  "video_url": null,
  "video_size": null,
  "has_transcript": true,
  "transcript_info": {
    "transcript": "1\n00:00:27,970 --> 00:00:34,649\nWelcome, welcome. We'll take a few more minutes...",
    "segment_count": 472
  },
  "error": null
}
```

### Zoom Clip

```json
{
  "_source": "zoom-scraper",
  "url": "https://www.zoom.us/clips/share/JPZkgJFuQnesSFxNMYeLaw",
  "status": "success",
  "title": "2025 Freedom to Read Award Winner Bänoo Zan",
  "recordingType": "clips",
  "startTime": "2025-03-03T22:07:35.777Z",
  "duration": "6:25",
  "duration_seconds": 385,
  "source_size_mb": 72,
  "has_transcript": true,
  "transcript_info": {
    "transcript": "1\n00:00:00,000 --> 00:00:08,450\nSo let's welcome this year's recipient...",
    "segment_count": 42
  }
}
```

### With downloads enabled

When `download_videos: true` and `downloadTranscript: true`:

```json
{
  "title": "PICO Meeting",
  "recordingType": "recordings",
  "duration": "34:12",
  "video_downloaded": true,
  "video_url": "https://api.apify.com/v2/key-value-stores/q6VQFhKFOBks7LCTT/records/PICO_Meeting.mp4?signature=...",
  "video_name": "PICO_Meeting.mp4",
  "video_size": "206 MB",
  "has_transcript": true,
  "transcript_info": {
    "transcript": "1\n00:01:03,300 --> 00:01:05,390\nMicah Tseng: Thank you.",
    "transcript_url": "https://api.apify.com/v2/key-value-stores/ySHfyw860qMzC74Zr/records/PICO_Meeting.srt",
    "segment_count": 318
  }
}
```

### A link that could not be read

Reported in the `FAILED_LINKS` record (a list, one entry per link), never silently dropped and never billed:

```json
[
  {
    "url": "https://zoom.us/j/1234567890",
    "status": "skipped",
    "error": "Not a recognised Zoom recording link. Supported: a cloud recording (/rec/play, /rec/share, /rec/component-page on zoom.us or zoomgov.com), a Zoom Clip (/clips/share, /clips/embed), or a Zoom Events session (events.zoom.us). Meeting join links (/j/, /w/, /my/) are not recordings.",
    "error_code": "INVALID_URL"
  }
]
```

`status` is one of:

| Value | Where | Meaning |
|---|---|---|
| `success` | Dataset | Everything requested was extracted |
| `partial_success` | Dataset | Metadata and transcript came back; the video file did not transfer |
| `failed` | `FAILED_LINKS` | Zoom would not serve this recording (private, sign-in required, expired, deleted) |
| `skipped` | `FAILED_LINKS` | Something you can fix: the link is not a Zoom recording link, or the recording needs a passcode that is missing or was not accepted |

### Dataset views

- **🎬 Recordings** — one row per extracted recording: title, type, date, length, download link, status. Links that could not be read are in `FAILED_LINKS`.
- **🔍 Detailed Recording Data** — complete recording information with the full transcript inline.
- **📥 Download Links Only** — just the video and transcript download links, for batch downloading.

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Universal Downloader](https://apify.com/dz_omar/universal-downloader?fpr=smcx63)** | Any File, Headers, Proxies & HLS to MP4 |
| **[YouTube Transcript & Metadata Extractor](https://apify.com/dz_omar/youtube-transcript-metadata-extractor?fpr=smcx63)** | Timestamped transcripts, full metadata & comments from any video or Short, also as a live API |
| **[Skool Scraper Pro](https://apify.com/dz_omar/skool-scraper-pro?fpr=smcx63)** | Skool communities by keyword: courses, lessons, posts, comments & video downloads |
| **[TikTok Transcript & Video Scraper](https://apify.com/dz_omar/tiktok-video-downloader?fpr=smcx63)** | SRT, Stats & No Watermark |
| **[Loom Scraper](https://apify.com/dz_omar/loom-video-scraper?fpr=smcx63)** | Downloader & Transcript |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Which Zoom links does Zoom Scraper accept?

**Cloud recordings** — commercial and government:

```
https://zoom.us/rec/play/[RECORDING_ID]
https://zoom.us/rec/share/[RECORDING_ID]
https://zoom.us/rec/component-page/[RECORDING_ID]
https://us02web.zoom.us/rec/play/[RECORDING_ID]
https://[company].zoom.us/rec/play/[RECORDING_ID]       ← vanity subdomain
https://www.zoomgov.com/rec/play/[RECORDING_ID]         ← US government
https://[agency].zoomgov.com/rec/share/[RECORDING_ID]   ← agency subdomain
```

**Zoom Events**:

```
https://events.zoom.us/video/[VIDEO_ID]
https://events.zoom.us/evj/[EVENT]?videoId=[VIDEO_ID]
https://events.zoom.us/ev/[EVENT_ID]
```

**Zoom Clips**:

```
https://zoom.us/clips/share/[CLIP_ID]
https://zoom.us/clips/embed/[CLIP_ID]
https://www.zoom.us/clips/share/[CLIP_ID]
https://zoomclips.zoom.us/clips/share/[CLIP_ID]
```

Meeting **join** links (`/j/`, `/w/`, `/my/`) are not recordings and are reported as `skipped` in `FAILED_LINKS`. On a replay page that holds several recordings, paste the link for the recording you actually want — you get that one, not the first on the page.

### Can it read passcode-protected Zoom recordings?

Yes, for cloud recordings (`/rec/` links), when you have the passcode. Enter it in **Recording Passcode**:

- **One passcode for all links:** type just the passcode.
- **Different passcodes:** one line per recording — the link, a space, then its passcode:

```
https://us02web.zoom.us/rec/share/[RECORDING_1] [PASSCODE_1]
https://us02web.zoom.us/rec/share/[RECORDING_2] [PASSCODE_2]
```

You can also paste the text Zoom copies for you (`[link] Passcode: [passcode]`).

- Capital letters, numbers and symbols all count.
- Each passcode is tried **once** per link, never guessed. If Zoom does not accept it, the link is listed as `skipped` with the reason and is not billed as a result.
- After several wrong tries Zoom may ask for a CAPTCHA. The Actor does not solve CAPTCHAs: check the passcode in your browser, wait a while, then run again.
- The **Recording Passcode** field is stored encrypted. The passcode is sent only to Zoom and never written to the log or the results.

Use only passcodes the host gave you. Recordings that ask you to **sign in**, **register** or **request access** cannot be opened: the Actor has no browser session of yours.

### Why is a link marked failed or skipped?

Failed and skipped links are listed in the `FAILED_LINKS` record of the run's key-value store (the **⚠️ Failed or Skipped Links** output tab), not in the dataset, and are not billed.

| Situation | What you see | What to do |
|---|---|---|
| Recording needs a passcode | `skipped`, `PASSCODE_NEEDED` | Enter it in **Recording Passcode** and run again |
| Zoom did not accept the passcode | `skipped`, `PASSCODE_WRONG` | Check capital letters, numbers and symbols |
| Several passcodes, no links next to them | `skipped`, `PASSCODE_UNCLEAR` | Write one line per recording: link, space, passcode |
| Zoom asks for a CAPTCHA | `skipped`, `PASSCODE_CAPTCHA` | Check the passcode in your browser, wait a while, run again |
| Sign-in, registration or private recording | `failed` with the reason | Ask the host for a link that opens without signing in |
| Expired or deleted recording | `failed` | Ask the organizer for a new link |
| Meeting join link (`/j/`, `/w/`, `/my/`) | `skipped`, `INVALID_URL` | Use the recording's replay link |
| Loom, YouTube, Vimeo, Teams or another platform | `skipped`, `UNSUPPORTED_PLATFORM` | Use the Actor named in `recommended_actor` (e.g. [Loom Scraper](https://apify.com/dz_omar/loom-video-scraper?fpr=smcx63)) |
| No transcript in the result | `has_transcript: false` | Transcripts exist only when the host enabled them |
| Video transfer did not complete | `partial_success` | Metadata and transcript are still returned; run the link again |

### How are video files downloaded?

When **Download Video Files** is on, the Actor measures each video before transferring it and hands the transfer to [Universal Downloader](https://apify.com/dz_omar/universal-downloader?fpr=smcx63), giving it just the memory and timeout that file needs — from 128 MB for a short clip up to 32 GB for a multi-hour recording — so large files don't fail with out-of-memory errors and small ones don't waste resources. The stored file's link appears in `video_url`. [Learn more about Apify usage and resources](https://docs.apify.com/platform/actors/running/usage-and-resources).

### What happens if a run is interrupted?

Progress is saved after every link. If the platform restarts the run, it resumes where it stopped instead of starting over.

### Is it legal to scrape Zoom recordings?

Zoom Scraper reads only recordings that open for anyone with the link, or with the passcode the host gave you — no login, no cookies. Transcripts can contain names and other personal data, so handle results in line with GDPR, CCPA and the terms that apply to you. This is not legal advice.

### Can I use Zoom Scraper in Make, Zapier, n8n or my own code?

Yes. Start runs and read results through the [Apify API](https://docs.apify.com/api/v2), the JavaScript and Python client libraries, or the Make, Zapier and n8n integrations.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Only what you may open** — reads recordings that open for anyone with the link, or with the passcode you enter: no login, no cookies, no passcode guessing.
- **Rate limiting** — one link at a time, with back-off between retries.
- **Data protection** — returns only what Zoom shows on the recording itself; no unauthorized data collection. Transcripts can contain speakers' names — treat them as personal data where that applies.
- **Commercial use** — suitable for archiving, research and business intelligence.
- No affiliation with or endorsement by Zoom is implied.

---

*Zoom Scraper — by FlowExtract API. Turn any website into structured data.*
