<img src="assets/cover.png" width="100%" alt="Clipper: turns long streams into checked, captioned vertical clips">

# Clipper

Clipper takes a long stream or video, finds the moments worth posting, and turns them into captioned vertical clips that wait for my approval.

**Status:** working, and running on my PC. The source is private because I'm building a business on it. This page explains how it works.

## The problem

Clipping a stream by hand means watching hours of video, finding the good 30 seconds, reframing it for a phone, captioning it and posting it. Then doing it again for the next stream. A small streamer without an editor has to do all of that alone.

## How it works

```mermaid
flowchart TD
    A[Stream link or video file] --> B[Find loud moments<br>and replay peaks]
    B --> C[Transcribe with<br>word timestamps]
    C --> D[Cheap model filters<br>weak candidates]
    D --> E[Five scorers vote]
    E --> F[Top model ranks winners<br>and writes hooks]
    F --> G[Render vertical clip:<br>webcam, gameplay, captions]
    G --> H[Automatic checks]
    H --> I[I approve or reject]
    I -->|approved| J[Scheduled posting]
    I -->|rejected with a reason| K[New rule for<br>the scorers]
    K --> E
```

## The dashboard

<img src="assets/dashboard.png" width="100%" alt="Clipper dashboard with clips waiting for review">

*The real dashboard with invented data. The colored cards stand in for video, so no creator's footage appears here.*

## Design decisions

**Five opinions beat one.** Each scorer gets the same clip and a different role: a bored viewer scrolling at 1 a.m., a short-form editor, a fan of the game, a skeptic, and a judge who only cares about the first three seconds. A clip needs a majority. When only one scorer likes it, it's set aside as a wild card and never posts on its own.

**Expensive models only see finalists.** A cheap model filters, mid-tier models vote and the top model does the final ranking. Every call is logged with its cost. A run pauses and asks before it goes over budget, which is $1 per video by default. The check and the reservation share one lock, so parallel calls can't both spend the last dollar.

**Rejections teach it.** When I reject a clip I give a reason, and that reason becomes a written rule the scorers read on the next run.

**Some rules aren't up for a vote.** Checks like "no money promises in a trading clip" are plain code with a test for each known phrase. An AI score can't override them.

**It asks why I'm allowed to clip something.** A run won't start until I say the video is mine or covered by an agreement with the creator.

## What works today

| Step | State |
| --- | --- |
| Clips from YouTube, Twitch, Kick or a local file | Working |
| Scoring, vertical layout, captions, quality checks | Working |
| Review dashboard | Working |
| Watching a channel and clipping new uploads | Working, off by default |
| Finding small, growing streamers to work with | Built December 2026, still collecting data |
| Posting to Instagram | Working |
| Posting to TikTok and YouTube | Connected. Uploads stay private until each platform reviews the app |
| The clipping service itself | Early. No signed creators yet |

## Testing

1,219 automated tests pass as of December 22, 2026. They cover scoring, caption timing, compliance phrases, posting retries, budget limits and the dashboard API. There's also an evaluation command that compares the clips it picks with moments viewers replayed most.

## Known limits

- It's built for one person on one Windows PC.
- Loudness is a good signal for gaming streams and a weak one for calm talking, so those videos are searched by transcript first.
- Finding small streamers only works on Twitch for now.

## The business side

I also built a dashboard to run the service, with a leads board, clients, payments and production stages. It uses Next.js and Supabase.

<img src="assets/leads-board.png" width="100%" alt="Leads board with five stages">

*Every name and number here is invented.*

## Built with

Python, FFmpeg, faster-whisper, OpenCV, Claude, SQLite, HyperFrames, pytest

I built this with Claude Code. I wrote the requirements, reviewed the clips and made the product decisions. AI wrote most of the code.
