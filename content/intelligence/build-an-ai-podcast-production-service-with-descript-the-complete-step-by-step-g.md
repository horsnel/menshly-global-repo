---
title: "Build an AI Podcast Production Service with Descript: The Complete Step-by-Step Guide"
date: 2026-12-02
category: "Implementation"
difficulty: "ADVANCED"
readTime: "25 MIN"
excerpt: "*Section content pending review.*"
image: "/images/articles/intelligence/record-edit-and-produce-high-quality-podcasts-with-ai-and-descript.png"
heroImage: "/images/heroes/intelligence/record-edit-and-produce-high-quality-podcasts-with-ai-and-descript.png"
relatedOpportunity: "/opportunities/how-to-build-an-ai-podcast-production-agency-3k-15kmonth/"
---



## Prerequisites

*Section content pending review.*


## Step 1: Setup and Configuration

*Section content pending review.*


## Step 2: Build the Core System

Build a repeatable Descript workflow that accepts a client’s raw recording, produces an edited episode, and exports deliverables consistently. Use separate project folders for each client and episode; do not edit directly from the original upload.

### 2.1 Create the project and import the recording

1. Open [**Descript**](https://www.descript.com/) and select **New project**.
2. Name the project using this format: `CLIENTNAME_YYYY-MM-DD_EPISODE`. For example: `NORTHSTAR_2025-03-08_EP12`.
3. Select **Add files** and import the client’s original audio or video file. Keep an untouched copy in a folder named `01_ORIGINALS` and do all editing in Descript.
4. If the client supplied a separate microphone track for each speaker, import each track into the same project. Confirm that each file begins at the correct time before editing; if the recordings were made separately, align them using a shared clap or spoken count-in.

This naming and file structure make it possible to identify the source recording and recover it if an edit needs to be reversed. The original file should remain unchanged throughout production.

**Check-in:** Do you see the imported recording on the Descript timeline and a transcript panel? You should see one media item for a single-track recording, or separate items for individual speaker tracks. If you do not, return to **Add files** and verify that the file format is supported and that the upload completed.

### 2.2 Generate and correct the transcript

1. Allow Descript to transcribe the recording. When prompted, select the recording language and choose **Transcribe**.
2. Review the transcript from beginning to end while listening. Correct speaker names, product names, acronyms, and numbers manually; transcription errors can otherwise become editorial errors.
3. Assign a speaker label to each voice. Select the speaker label in the transcript and enter a consistent name, such as `HOST` and `GUEST`.
4. Correct punctuation and paragraph breaks. Do not remove a phrase solely because the transcript looks awkward; listen to the audio first.

The transcript becomes the main editing surface: deleting a verified sentence from the text also removes its corresponding audio. Speaker labels improve navigation and make it easier to review dialogue and export captions.

**Check-in:** Do speaker labels appear beside the correct transcript passages, and does selecting a sentence play the matching audio? If not, check the speaker assignments and replay the affected passage before editing.

### 2.3 Edit the episode and apply audio cleanup

1. Remove false starts, repeated phrases, and long pauses by selecting the corresponding transcript text and pressing **Delete**. Preserve natural pauses between thoughts; do not cut every silence.
2. Find the start and end of the episode by listening to each transition. Remove setup chatter and recording checks, but keep the host introduction and any client-approved opening.
3. Open **Studio Sound** in the audio effects controls and enable it for the dialogue track. Preview a representative section before processing the full episode; strong noise reduction can make voices sound artificial.
4. Use **Remove filler words** only after reviewing the detected words in context. Keep filler words that support emphasis or conversational tone.
5. Listen to the first minute, the middle, and the final minute with headphones. Check for clipped words, abrupt edits, background noise, and inconsistent speaker volume. Fix each issue at the relevant transcript passage or timeline location.

Descript’s text-based editing speeds up routine cuts, while careful playback catches problems that automated processing cannot judge reliably. If this podcast service also uses ChatGPT to draft show notes or [Make.com](https://www.make.com/en/register?pc=menshly) to route client intake, keep those steps separate from audio edits and require human approval before delivery.

**Check-in:** Do the edited passages sound natural when played across each cut? If you hear a click, clipped consonant, or abrupt change in room tone, undo the cut and adjust its boundary on the timeline.

### Key settings

| Setting | Value |
|---|---|
| Project name | `CLIENTNAME_YYYY-MM-DD_EPISODE` |
| Source handling | Keep an untouched copy in `01_ORIGINALS` |
| Speaker labels | Consistent names, such as `HOST` and `GUEST` |
| Transcript language | Match the language spoken in the recording |
| Studio Sound | Enabled for dialogue; preview before full processing |
| Filler-word removal | Review each detected removal in context |
| Final review | Headphones; beginning, middle, and ending |

### 2.4 Export and verify the deliverables

1. Select **Publish** or **Export** in the project, then choose the audio export option.
2. Export the final episode as **WAV**, **44.1 kHz**, **16-bit**, **stereo** when the client requests an uncompressed master. For a smaller distribution file, export an **MP3** at **192 kbps**. Use the client’s delivery specification if it differs.
3. Export the transcript or captions if included in the service scope. Name files with the same episode identifier, for example `NORTHSTAR_2025-03-08_EP12_MASTER.wav` and `NORTHSTAR_2025-03-08_EP12_TRANSCRIPT.txt`.
4. Play the exported file from beginning to end, or at minimum check the opening, a middle section, and the ending. Confirm that the file opens, both channels play, and no edits are missing.

**Check-in:** Do the exported files appear in the selected destination with the expected names and formats? If an export is silent, incomplete, or in the wrong format, return to **Export**, verify the selected composition and format, then export again.

## Step 3: Test and Validate

*Section content pending review.*


## Step 4: Add Advanced Features

Add a controlled AI review pipeline so each episode leaves Descript with consistent transcripts, clean audio, and a client-ready approval package. Keep the original recording untouched: create a separate production sequence for edits and exports.

1. **Create a review sequence in Descript.** Open the podcast project, duplicate the completed edit, and rename the duplicate `REVIEW — [Episode Name] — v1`. In the duplicate, select the transcript and run Descript’s **Underlord** tools for filler-word removal and audio cleanup. Review every proposed deletion before applying it; do not automatically remove pauses that change meaning. Use **Studio Sound** on dialogue tracks, starting at 50% intensity, then listen to the loudest and quietest sections with headphones. If Studio Sound creates metallic or watery artifacts, reduce the intensity to 25% and recheck those sections.

   **Expected result:** the review sequence contains the edited transcript and processed dialogue, while the original remains available for comparison. Do you see both sequences in the project? You should see the original and the renamed `REVIEW` copy. If you do not, undo the edit and duplicate the original sequence before processing.

2. **Generate and verify AI enrichment.** In Descript, regenerate the transcript after the final audio edits. Set the transcript language to the language spoken in the episode, then inspect speaker labels and proper nouns against the recording. Export the transcript as a `.docx` file and save it alongside the episode assets. Use ChatGPT to draft show notes from the verified transcript—not from an unreviewed AI summary. Give it this prompt:

   ```text
   Using only the transcript below, produce:
   1) a 120–180 word episode description,
   2) five factual bullet-point takeaways,
   3) three possible episode titles.
   Do not invent names, claims, timestamps, or links. Mark uncertain details [VERIFY].
   ```

   Fact-check every generated item against the transcript before delivery. If ChatGPT returns an unsupported claim, remove it or confirm it from the audio.

3. **Standardize exports.** In Descript, open **Publish** or **Export** (label varies by workspace version), choose audio export, and set **WAV**, **48 kHz**, **24-bit**, and **Stereo** for the master. Create a second distribution file as **MP3, 128 kbps, Stereo**. Export a separate video only if the client ordered one. Use filenames such as `Client_Episode01_MASTER_48k24.wav` and `Client_Episode01_DISTRIBUTION.mp3`. Confirm both files play from start to finish; a successful export dialog alone does not verify the files.

4. **Add delivery routing and recovery.** Store the WAV, MP3, verified `.docx`, and approved show notes in a client-specific folder in [Notion](https://notion.so/) or the client’s agreed storage location. Use Make.com to send a delivery notification only after all four assets are present; route failed or incomplete deliveries to an internal review task instead. Do not send private audio or transcripts to a third-party AI service unless the client has approved that processing.

   **Configuration check:** verify the export settings, filenames, and delivery checklist before marking the episode complete. Do you see all four approved assets in the client folder, and does the MP3 play without clipping? You should see the master WAV, distribution MP3, verified transcript, and show notes. If an export is missing, clipped, or mislabeled, return to the review sequence, correct it, and export again. Use Loom for a brief client handoff video if the service includes walkthroughs; use Calendly only when the client needs a scheduled review.

## Step 5: Deploy to Production

*Section content pending review.*


## Step 6: Scale and Grow

*Section content pending review.*


## Cost Breakdown

Use a separate client workspace or project for every show. Track subscriptions and labor against that show; do not treat a “free” plan as suitable for commercial delivery without checking its current usage and licensing terms. Prices below are typical US list prices and can change—verify the checkout total before subscribing.

| Item | Free Tier | Paid Tier | When to Upgrade |
|---|---|---|---|
| Descript (editing and transcription) | Free plan; limited transcription and export features | Hobbyist, about $24/month; Creator, about $35/month | Upgrade when you need more transcription hours, watermark-free exports, or team collaboration. |
| Audio recording platform | Audacity: free local recording and editing | Riverside Standard, about $19/month | Pay when remote guests need separate high-quality audio/video tracks and browser-based recording. |
| ChatGPT (show notes and episode copy) | Free plan | Plus, about $20/month | Upgrade when you need higher usage limits or faster drafting; verify facts against the recording. |
| [ElevenLabs](https://elevenlabs.io/) (optional voice work) | Limited free usage | Starter, about $5/month | Add only when clients request licensed voiceovers or replacement narration; get written voice permission. |
| Make.com (delivery automation) | Free plan with monthly operation limits | Core, about $10.59/month | Upgrade when automations exceed the free operations allowance. |
| Hostinger (portfolio site) | No permanent free hosting plan | Shared hosting, commonly from about $2.99/month on introductory terms | Buy when you need a branded service page; check renewal pricing and domain fees. |
| [Canva](https://www.canva.com/) (client report and social graphics) | Free plan | Canva Pro, about $15/month | Upgrade when brand kits, premium assets, or resizing save measurable production time. |
| Cloud storage | Free storage varies by provider | Google One 100 GB, about $1.99/month | Upgrade when source audio, exports, and backups exceed available space. |

**Monthly operating estimates:** A solo operator can start at roughly **$25–$60/month**, using free tiers and one paid Descript plan. At **5 clients**, budget **$80–$160/month** for higher transcription capacity, storage, automation, and design. At **10+ clients**, expect **$200–$500+/month**, depending on seats, recording needs, and storage. These totals exclude equipment, payment processing, taxes, and labor. Do you see each client’s raw audio, edited master, transcript, and invoice in your tracking system? If not, create those records before accepting more work.

## Production Checklist

*Section content pending review.*


## What to Do Next

*Section content pending review.*


Ready to understand the full business opportunity? Read our [opportunity deep-dive]({< ref "/opportunities/how-to-build-an-ai-podcast-production-agency-3k-15kmonth.md" >}).


## Recommended Tools

These are the tools we recommend for building and scaling AI automation businesses:

- **[Make.com](https://www.make.com/en/register?pc=menshly)** — Visual automation platform — connect any app without code
- **[Descript](https://www.descript.com/)** — AI video and podcast editor — edit media like editing a doc
