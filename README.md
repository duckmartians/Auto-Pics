<h1 align="center">Auto Pics: Google Pics AI Image Automation</h1>

<p align="center"><b>Batch AI images on Google Pics - paste a prompt list, press Start, and every image lands on your computer.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/auto-pics-google-pics-ai/cdncaaeihmpgijggpnebbmccgahjonig"><img alt="Get it on the Chrome Web Store" src="https://img.shields.io/badge/Chrome%20Web%20Store-Add%20to%20Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://duckspace.net/en/auto-pics/"><img alt="Website" src="https://img.shields.io/badge/Website-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/auto-pics/"><img alt="Auto Pics: Google Pics AI Image Automation for Chrome" src="docs/screenshots/en/cover.webp" width="860"></a></p>

Chrome extension to batch-generate images on Google Pics with your own Google account: prompt lists, up to 14 reference images, run queue, auto-download.

**Full guide, screenshots and videos: [duckspace.net/en/auto-pics](https://duckspace.net/en/auto-pics/)**

---

## Get started

1. **Install &amp; open the panel** - Add Auto Pics from the Chrome Web Store and click its toolbar icon (or the floating button on the Google Pics page) - it opens its own control window.
2. **Sign in** - Sign in with Google in the Licence box to load your plan, then sign in to a Google account that has Google Pics on the docs.google.com/images tab - the top bar shows your Pics runs left.
3. **Paste prompts &amp; press Start** - Pick Text → Image or Image → Image, paste prompts or import a .txt, choose the aspect ratio and how many images to keep, click Add to queue, then Start. Images go to Downloads.

[Get it on the Chrome Web Store](https://chromewebstore.google.com/detail/auto-pics-google-pics-ai/cdncaaeihmpgijggpnebbmccgahjonig) · [Watch the video tutorial](https://www.youtube.com/watch?v=a9RmQQar8Lg)

---

## Features

Two image modes - Text → Image and Image → Image - sharing one control panel, one queue and one reference library.

### Text → Image - one row per prompt

Paste prompts or import a .txt, one prompt per line or split on blank lines for multi-line prompts. Pick one of 10 aspect ratios (16:9, 9:16, 1:1, 4:3, 3:4, 3:2, 2:3, 5:4, 4:5, 21:9), the wait between rows and how many rows run at once. Each row shows its results, status and generation time.

<img alt="Auto Pics: Text → Image - one row per prompt" src="docs/screenshots/en/board.webp" width="760">

### Image → Image - up to 14 references

Each prompt can carry up to 14 reference images (characters, objects, settings, styles). Add them with Add images (one file per row), drag and drop onto a cell, click a cell to pick a file, or let the extension attach them from the library by a name in the prompt. A row without images runs as Text → Image.

<img alt="Auto Pics: Image → Image - up to 14 references" src="docs/screenshots/en/i2i.webp" width="760">

### Kept images, Pics runs &amp; the two modes

Each Google Pics run returns several images (usually 3-9); keep 1, 2, 3, 4 or all of them. Every prompt costs 1 Pics run of your account whatever the number of images; a prompt refused by the content policy costs nothing. The top bar always shows the runs left and when they reset.

<img alt="Auto Pics: Kept images, Pics runs &amp; the two modes" src="docs/screenshots/en/modehelp.webp" width="760">

### Reference library - auto-match by name

Drag images into the library, name them, and let the extension attach them to rows by prompt: By keyword (the first 3 letters of a word in the name match) or Exact (the full name). Naming check and How to call columns suggest what to type; auto-matched images are marked on the row.

<img alt="Auto Pics: Reference library - auto-match by name" src="docs/screenshots/en/library.webp" width="760">

### Multi-task queue

Every Add to queue creates a task with its own settings (mode, aspect ratio, images kept) and its own folder. Rename, edit, reset, skip or delete tasks; pause, resume, retry failed rows, run only selected rows, filter by status. Export prompts to a file, edit them and import them back to regenerate only the rows you changed.

<img alt="Auto Pics: Multi-task queue" src="docs/screenshots/en/queue.webp" width="760">

### Large preview, open the file

Click a result to view it large and step through every image on the board with the arrow keys. Show the saved file in its folder, or open the original on Google.

<img alt="Auto Pics: Large preview, open the file" src="docs/screenshots/en/preview.webp" width="760">

### File naming &amp; folders

Save straight to Downloads or one subfolder per task. Pick a naming style (row number, prompt, image slot, time, date, prefix) or build your own, set the separator and length, and preview the file name. A check button reclaims file naming when another download extension renames your files.

<img alt="Auto Pics: File naming &amp; folders" src="docs/screenshots/en/settings.webp" width="760">

### Gemini logo removal &amp; log

Show Gemini logo switch: leave it off (the default) and the extension removes the Gemini logo from each image before saving. The log records every step - reference uploads, requests, runs left, saved files - with plain-language error hints; copy it or save it as TXT.

<img alt="Auto Pics: Gemini logo removal &amp; log" src="docs/screenshots/en/log.webp" width="760">

---

## Plans

Plans pay for the automation tool only - you still need a Google account with Google Pics, and how many images you can make depends on that account’s monthly Pics runs. No auto-renewal. Prices are shown inside the extension, and you pay there too.

| Plan | What you get |
|---|---|
| **Basic** | 1 thread, 5 prompt lines, 1 task · Text → Image and Image → Image · Reference library, Gemini logo removal |
| **Lite** | Several rows at once, unlimited prompts, 10 tasks · Auto retry on temporary errors · Covers the Auto Pics, [Auto Flow](https://duckspace.net/en/auto-flow/), [Auto Vibes](https://duckspace.net/en/auto-vibes/), [ChatGPT Image Auto](https://duckspace.net/en/chatgpt-image-auto/) and [Auto Vids](https://duckspace.net/en/auto-vids/) extensions · Does not include the G-Labs Studio desktop app |
| **Plus** | Everything in Lite · Also [G-Labs Studio](https://duckspace.net/en/g-labs-studio/) Plus: Grok, Meta AI, GPT Image 2, workflow, video editing |
| **Max** | Everything in Plus · Unlimited queue · [G-Labs Studio](https://duckspace.net/en/g-labs-studio/) Max, including the MCP &amp; REST API server |

---

## Requirements and details

| | |
|---|---|
| **Requires** | Google Chrome |
| **Accounts** | A Google account that can use Google Pics + Google sign-in to load your plan |
| **Permissions** | Storage, downloads, Google sign-in; only accesses docs.google.com, Google’s image and image-generation servers, the license server and googleapis.com (to read your email) |
| **Languages** | 11 languages, including English and Vietnamese |
| **Version** | [See the latest version on the Chrome Web Store](https://chromewebstore.google.com/detail/auto-pics-google-pics-ai/cdncaaeihmpgijggpnebbmccgahjonig) · Chrome updates it automatically |

---

## FAQ

**Can I use it for free?**<br>
Yes - the Basic plan: 1 thread, 5 prompt lines, 1 task, with both Text → Image and Image → Image. Batch runs need Lite, Plus or Max.

**How many Pics runs does a prompt use?**<br>
Each prompt is 1 Google Pics run of your account, however many images Google returns; a prompt refused by the content policy costs nothing. Runs left and the reset time are shown in the top bar.

**Does a plan add Pics runs?**<br>
No. Plans pay for the automation tool only. Images are made by your own Google account on Google Pics, within that account’s monthly runs.

**Does the extension generate images itself?**<br>
No. Auto Pics runs no AI models; it sends your prompts to Google Pics through your own signed-in session, just as if you did it by hand, so there is no captcha. It never collects passwords.

**It says "This account cannot use Google Pics"?**<br>
Not every Google account has Google Pics: without it, Google sends the page to workspace.google.com/products/pics. Sign in to an account that has Google Pics on the docs.google.com/images tab, then press Retry.

**Can I use several Google accounts?**<br>
The extension runs on one Google account: the one signed in on your browser’s Google Pics tab. To run several accounts in parallel, use [G-Labs Studio](https://duckspace.net/en/g-labs-studio/) (included in Plus/Max).

**Does closing the control panel stop the batch?**<br>
No. The batch runs inside the Google Pics tab, so it keeps going and your session is restored when you reopen the panel. Don’t close the docs.google.com/images tab while it runs.

**Where are results saved?**<br>
In Chrome’s Downloads folder - directly or one subfolder per task, with file names from the pattern you choose. If Chrome asks where to save each file, turn that option off in Chrome’s download settings.

**Do I have to start over to fix a prompt?**<br>
No. Click the icon in the Prompt column to export your prompts to a file, edit it and import it back: only the rows whose text changed go back to waiting and are generated again.

**Where does my data go?**<br>
Prompts, images, queue, library and settings stay in your browser and go straight to Google Pics. The license server only receives your Google email, a sign-in token and a random install ID. See the [Privacy Policy](https://duckspace.net/privacy.html#en).

**Where do I see prices and pay?**<br>
See prices and pay inside the extension (click Upgrade). The plan activates on the account you signed in with; press Refresh status after 1-3 minutes.

**How many devices per account?**<br>
One device at a time - signing in elsewhere signs the old session out.

**What happens when my plan ends?**<br>
Plans never auto-renew. When one ends the extension returns to Basic; your data in the browser stays as it is.

**Can I get a refund?**<br>
Yes, within the first 24 hours after payment - try the free Basic plan first. Details in the [Refund Policy](https://duckspace.net/refunds.html#en).

---

## More tools

- [Auto Vids](https://duckspace.net/en/auto-vids/)
- [Auto Flow](https://duckspace.net/en/auto-flow/)
- [ChatGPT Image Auto](https://duckspace.net/en/chatgpt-image-auto/)
- [G-Labs Studio](https://duckspace.net/en/g-labs-studio/)
- [See every app](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Auto Pics is an independent tool, not affiliated with, sponsored or endorsed by Google. Google, Google Pics and Gemini are trademarks of Google LLC. You are responsible for complying with Google’s terms.</sub>
