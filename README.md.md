# Veo Automation User Manual

**Version:** 1.0.2  
**Last Updated:** June 3, 2026  
**Website:** [https://veoautomation.com](https://veoautomation.com)

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Installation](#installation)
3. [First Launch - Welcome Guide](#first-launch---welcome-guide)
4. [Interface Overview](#interface-overview)
5. [Generation Modes](#generation-modes)
6. [Setting Up Your Prompts](#setting-up-your-prompts)
7. [Output Configuration](#output-configuration)
8. [Automation Settings](#automation-settings)
9. [Running Your First Batch](#running-your-first-batch)
10. [Monitoring Progress](#monitoring-progress)
11. [Tips & Best Practices](#tips--best-practices)
12. [Troubleshooting](#troubleshooting)
13. [FAQs](#faqs)
14. [Support](#support)

---

## Getting Started

### What is Veo Automation?

Veo Automation is a free Chrome and Edge browser extension that automates [Google Flow](https://labs.google/fx/tools/flow) — Google's powerful AI generation tool. Instead of manually generating videos and images one by one, Veo Automation lets you:

- 🎬 **Batch generate VEO 3.1 videos** in seconds
- 🖼️ **Create hundreds of images** with Nano Banana or Imagen 4
- ⚡ **Automate frame and ingredient workflows** for complex creative tasks
- ⬇️ **Auto-download outputs** in 720p, 1080p, 4K, or GIF
- 📊 **Monitor progress in real-time** with live status updates

### System Requirements

- **Browser:** Google Chrome or Microsoft Edge (latest version)
- **Account:** None required (works with your Google account on Google Flow)
- **Internet:** Stable connection to Google Flow
- **RAM:** Minimum 2GB, recommended 4GB+

### Key Features at a Glance

✅ **100% Free** — No hidden costs, no premium features  
✅ **No Account Required** — Works with your existing Google account  
✅ **No Data Collection** — Everything stays on your computer  
✅ **Unlimited Generations** — Process as many prompts as you want  
✅ **20 Languages** — Full UI support for 20 languages (including Arabic RTL)  
✅ **Works on Google Flow** — Automates Google's native AI platform

---

## Installation

### Step 1: Open the Chrome Web Store

Visit the [Veo Automation Chrome Web Store page](https://chromewebstore.google.com/detail/veo-automation-free-veo-n/lnadnaegfljibehcgclljdefggflfpkn).

### Step 2: Click "Add to Chrome"

Click the blue **"Add to Chrome"** button in the top-right corner of the page.

### Step 3: Confirm the Installation

A popup will appear asking for permission. Click **"Add extension"** to confirm.

### Step 4: Pin the Extension (Optional but Recommended)

1. Click the **puzzle icon** in the top-right of your browser toolbar
2. Find **Veo Automation**
3. Click the **pin icon** to add it to your toolbar for quick access

### Step 5: You're Ready!

The extension is now installed. Proceed to [First Launch](#first-launch---welcome-guide).

---

## First Launch - Welcome Guide

When you open the extension's side panel for the first time, you'll see a **Welcome Guide** with 5 important steps:

### The 5-Step Welcome Checklist

1. **🌐 Open Google Flow**  
   Click the one-button link to open [Google Flow](https://labs.google/fx/tools/flow) or navigate to `labs.google/fx/tools/flow` in your browser.

2. **💻 Keep Chrome Visible**  
   The extension simulates clicks on Google Flow using Chrome's Debugger API. Keep Chrome in focus during automation (you can minimize other windows, but don't close Chrome).

3. **🐛 Report Bugs Instantly**  
   Found an issue? Email [veosupport@devoveagency.com](mailto:veosupport@devoveagency.com) with details. Include:
   - What you were trying to do
   - What happened instead
   - Your browser version
   - Generation mode (Text to Video, Frame to Video, etc.)

4. **⭐ Contact Us Before Reviewing**  
   Before posting a public review, reach out to [veosupport@devoveagency.com](mailto:veosupport@devoveagency.com) with feedback. We want to know what you think and can help address any concerns.

5. **✨ 100% Free Unlimited Generations**  
   No account needed, no data collected, no hidden costs. Generate as much as you want.

### Getting Started

Click the glowing **"Get Started"** button to proceed. The extension will check if Google Flow is open and display the correct interface.

**Tip:** If you don't want to see this welcome screen on future sessions, check **"Don't show this again"** and your preference will be saved permanently.

---

## Interface Overview

### Main Panel Layout

```
┌─────────────────────────────────────────────┐
│  [⚙️ Settings] [🌐 Language] [❓ Help]     │ Tab Nav
├─────────────────────────────────────────────┤
│                                             │
│  Generation Mode: [Dropdown ▼]              │ Mode Selector
│                                             │
│  [Text to Video] [Frame to Video]           │ Mode Tabs
│  [Ingredients] [Text to Image] [Image...]   │
│                                             │
│  Prompt Input:                              │ Input Section
│  [Paste prompts or upload files]            │
│                                             │
│  [Quality] [Downloads] [Folder Name]        │ Output Config
│  [Delay] [Retries] [Concurrent]             │ Automation Settings
│                                             │
│  [▶ Run All] [⏹ Stop]                      │ Controls
│                                             │
│  Prompt Queue:                              │ Progress Monitoring
│  [Queued: 0] [Running: 0] [Done: 0]        │
│  [Prompt 1: ████░░░░ 40%]                   │
│  [Prompt 2: ✓ 100%]                         │
│  [Prompt 3: ✗ Error]                        │
│                                             │
└─────────────────────────────────────────────┘
```

### Key Controls

| Control | Purpose |
|---------|---------|
| **▶ Run All** | Start batch generation with current settings |
| **⏹ Stop** | Stop the current run (gracefully ends after current prompt) |
| **[⚙️ Settings]** | Access language, theme, and advanced options |
| **[🌐 Language]** | Switch between 20 supported languages |
| **[❓ Help]** | Open help documentation and FAQs |

---

## Generation Modes

Veo Automation supports five generation modes, each built for a different creative workflow.

### 1. Text to Video

**Perfect for:** Simple video generation from text prompts

**Steps:**
1. Select **Text to Video** mode
2. Choose a video model:
   - **Omni Flash** — Fastest, best for high-volume batches
   - **Veo 3.1 Lite** — Lightweight, balanced speed/quality
   - **Veo 3.1 Fast** — Fast with strong visual quality
   - **Veo 3.1 Quality** — Highest fidelity output
3. Paste or upload your prompts (see [Setting Up Your Prompts](#setting-up-your-prompts))
4. Configure output quality, folder name, and automation settings
5. Click **Run All**

**Example Workflow:**
```
Prompt 1: A cat jumping over a fence in slow motion
Prompt 2: A sunset over the ocean with waves crashing
Prompt 3: A robot walking through a futuristic city
```

---

### 2. Frame to Video

**Perfect for:** Video generation with reference images

**Steps:**
1. Select **Frame to Video** mode
2. Choose your reference approach:
   - **Start Frame Only** — Upload one image as the video's opening frame
   - **Start + End Frames** — Upload two images for visual anchors at beginning and end
3. Upload your reference image(s)
4. Select a video model (same options as Text to Video)
5. Paste your prompts
6. Configure output and run

**Use Cases:**
- **Product animations** — Use a product photo as the start frame
- **Character movements** — Guide motion with before/after character poses
- **Scene transitions** — Define the visual style with reference images

---

### 3. Ingredients to Video (Components to Video)

**Perfect for:** Creative remixing with multiple reference images

**Steps:**
1. Select **Ingredients to Video** mode
2. Upload up to 6 ingredient images
3. Choose how many ingredients per prompt (1–6):
   - The extension automatically distributes them across your prompt list
4. Example: If you have 3 ingredients and 9 prompts:
   - Prompts 1-3: Ingredient A
   - Prompts 4-6: Ingredient B
   - Prompts 7-9: Ingredient C
5. Paste your prompts and run

**Use Cases:**
- **Asset mixing** — Combine different visual elements
- **Batch variations** — Generate multiple videos with different ingredient combinations
- **Creative remixing** — Explore how different images interact with your prompts

---

### 4. Text to Image

**Perfect for:** Bulk image generation

**Steps:**
1. Select **Text to Image** mode
2. Choose an image model:
   - **Nano Banana 2** — Fast, high-quality
   - **Nano Banana Pro** — Enhanced quality
   - **Imagen 4** — Advanced, most flexible
3. Choose aspect ratio:
   - **16:9** — Landscape (widescreen)
   - **9:16** — Portrait (mobile)
   - **4:3** — Classic (print-friendly)
   - **3:4** — Portrait (tall)
   - **1:1** — Square (social media)
4. Paste your prompts and run

**Use Cases:**
- **Social media batches** — Generate 1:1 square images for Instagram/Twitter
- **Product shots** — Create multiple variations at the same aspect ratio
- **Bulk illustrations** — Generate hundreds of images from prompts

---

### 5. Image to Image

**Perfect for:** Guided image generation with style references

**Steps:**
1. Select **Image to Image** mode
2. Upload 1 or 2 reference images:
   - **One reference** — The model blends this style with your prompt
   - **Two references** — Use different images for different prompts
3. Select an image model (Nano Banana 2, Pro, or Imagen 4)
4. Choose aspect ratio
5. Paste your prompts and run

**Use Cases:**
- **Style matching** — Generate images in the style of a reference photo
- **Brand consistency** — Ensure all images follow the same visual style
- **Creative exploration** — See how different prompts interact with a reference image

---

## Setting Up Your Prompts

### Method 1: Paste Prompts Directly

1. Click the **prompt text area**
2. Type or paste your prompts
3. **Separate each prompt with a blank line** (press Enter twice):

```
Generate a professional headshot of a business person in an office

A cozy coffee shop with warm lighting and wooden furniture

A futuristic robot in a cyberpunk city
```

### Method 2: Upload a Text File

1. Click **"Upload File"** (or drag and drop)
2. Select a `.txt` file with one prompt per line or paragraph
3. The extension will automatically parse it

**Example .txt file:**
```
Prompt 1: A serene forest landscape with fog rolling through trees
Prompt 2: An underwater coral reef teeming with colorful fish
Prompt 3: A bustling Tokyo street at night with neon signs
```

### Method 3: Upload Excel or CSV

1. Click **"Upload File"** and select `.xlsx` or `.csv`
2. The extension reads the **first column** as prompts
3. Skips standard header rows automatically

**Example Excel:**
| Prompt | Notes |
|--------|-------|
| A dragon breathing fire | Fantasy scene |
| A spaceship landing on Mars | Sci-fi scene |
| A wedding ceremony | Documentary style |

### Prompt Tips

✅ **Be specific:**  
❌ "A cat"  
✅ "A tabby cat napping in a sunny windowsill, photorealistic, professional photography"

✅ **Include style/mood:**  
"A futuristic city, cyberpunk aesthetic, neon lights, cinematic, 4K"

✅ **Use modifiers:**  
"A portrait of a woman, oil painting style, Renaissance era, dramatic lighting"

✅ **Test one prompt first:**  
Before uploading 100 prompts, run one or two to verify the output quality.

---

## Output Configuration

### Quality Settings

**For Video:**
- **720p** — Original size, smallest file
- **1080p** — Upscaled, balanced
- **4K** — Upscaled, largest file, highest quality
- **GIF** — Animated GIF (smaller, lower quality)
- **No Download** — Generate only (don't save files)

**For Images:**
- **1K** — Original size
- **2K** — Upscaled
- **4K** — Upscaled to highest resolution
- **No Download** — Generate only

### Folder Organization

**Save to Folder:**  
Set a custom folder name to organize batches in your Downloads folder.

Example:
- `AI_Videos_June_2026`
- `Product_Shots_Campaign_A`
- `Social_Media_Batch_001`

**Auto-rename Files:**  
Enable to automatically name files as `[prompt_index]_[prompt_slug].mp4`

Example:
```
001_cat_napping_in_windowsill.mp4
002_dragon_breathing_fire.mp4
003_spaceship_landing_mars.mp4
```

This makes it easy to match files back to your prompts.

---

## Automation Settings

### Random Delay

**What it does:** Adds a random pause between prompts to mimic natural human behavior.

**Default:** 10–20 seconds

**When to adjust:**
- **Faster batches:** 0–5 seconds
- **Standard:** 10–20 seconds (recommended)
- **Slower (less suspicious):** 30–60 seconds

### Max Retries

**What it does:** Automatically re-attempts failed prompts (up to 10 times).

**Default:** 3 retries

**When to adjust:**
- **Quick runs:** 0–1 retry
- **Standard:** 3 retries (recommended)
- **Overnight batches:** 5–10 retries (handle timeouts)

### Concurrent Prompts

**What it does:** Number of prompts processing simultaneously.

**Default:** 1 (one at a time)

**When to adjust:**
- **Stable connection:** 2–3 concurrent
- **Fast completion:** 4–5 concurrent
- **System struggling:** Reduce to 1

---

## Running Your First Batch

### Quick Start (5 minutes)

1. **Open Google Flow** in a separate tab: [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)
2. **Open the Veo Automation extension** (click the icon in your toolbar)
3. **Select Text to Video** mode
4. **Paste 3 test prompts:**
   ```
   A dog playing fetch in a sunny park
   A sunset over mountains with purple sky
   A rainy city street with traffic lights
   ```
5. **Configure output:**
   - Quality: 1080p (good balance)
   - Folder: `TestBatch`
   - Delay: 10–15 seconds
   - Retries: 3
6. **Click ▶ Run All**
7. **Watch the Prompt Queue** for progress

### Expected Timeline

- **Per-prompt:** 30 seconds – 5 minutes (depending on model)
- **3-prompt batch:** 2–15 minutes total
- **50-prompt batch:** 30 minutes – 4 hours

---

## Monitoring Progress

### Live Status Updates

**Prompt Queue shows:**

| Status | Meaning |
|--------|---------|
| 🟡 **Queued** | Waiting to start |
| 🔵 **Generating** | AI is creating the output (progress bar: 0–100%) |
| ⬇️ **Downloading** | File is being saved |
| ✅ **Completed** | 100% done |
| ❌ **Failed** | Error occurred (auto-retry if retries remain) |

### Header Status Pill

Top-left of the panel shows overall state:
- **Queued** — Waiting to start
- **Running** — Currently processing
- **Done** — All prompts complete
- **Error** — Check individual prompt statuses

### Stop Run

Click **⏹ Stop** to cancel the current batch.

The extension will:
1. Finish the current prompt's generation
2. Stop before downloading or starting the next prompt
3. Keep all completed outputs

---

## Tips & Best Practices

### Before You Start

✅ **Test with 1 prompt first**  
Run one prompt to verify settings and output quality before doing 100.

✅ **Use descriptive folder names**  
`ProductShots_June` is better than `batch_1`.

✅ **Keep Chrome in focus**  
Don't Alt+Tab or minimize during generation — the extension needs to click on Google Flow.

✅ **Check your internet connection**  
Slow or unstable connections cause timeouts. Restart your router if needed.

### Prompt Writing

✅ **Include visual descriptors:**  
"A portrait of a woman, oil painting, Renaissance era, dramatic lighting" (not just "a woman")

✅ **Specify style if needed:**  
"Photorealistic," "anime," "watercolor," "3D render," etc.

✅ **Use aspect ratio hints:**  
"widescreen cinematic" for 16:9, "portrait orientation" for 9:16

✅ **Test variations:**  
If all outputs look similar, try changing model (Veo 3.1 Fast vs. Quality) or phrasing.

### Performance

✅ **Smaller batches for testing**  
5–10 prompts to find the right settings before going to 100.

✅ **Off-peak hours for large batches**  
Late night or early morning may have faster generation times.

✅ **Monitor the first 5 outputs**  
Stop if quality doesn't match expectations — adjust prompts and restart.

✅ **Use Concurrent Prompts wisely**  
2–3 is stable; 5+ may cause timeouts on slower connections.

---

## Troubleshooting

### Common Issues

#### 1. "Extension not responding"

**Cause:** Google Flow is closed or the extension lost connection.

**Fix:**
1. Make sure [Google Flow](https://labs.google/fx/tools/flow) is open in a tab
2. Refresh the Google Flow tab
3. Reload the extension (right-click → "Manage Extension" → Refresh)
4. Try again

#### 2. "Prompts failed with error"

**Cause:** Google Flow denied the request (rate limit, account issue, or feature unavailable).

**Fix:**
1. Check the error message in the prompt status
2. If rate-limited, wait 5–10 minutes and retry
3. Try 1 prompt manually on Google Flow to verify it works
4. Reduce Concurrent Prompts to 1
5. Increase Random Delay to 30 seconds

#### 3. "Files not downloading"

**Cause:** Download folder doesn't exist or permissions issue.

**Fix:**
1. Check your Downloads folder exists and is accessible
2. Disable "Auto-rename files" and try again
3. Choose a shorter folder name (avoid special characters)
4. Check browser download settings (Settings → Downloads)

#### 4. "Extension crashes during long batch"

**Cause:** Out of memory or browser instability with very large batches (200+ prompts).

**Fix:**
1. Break into smaller batches (50 prompts each)
2. Close other browser tabs to free memory
3. Restart Chrome completely
4. Disable extensions (especially adblockers)

#### 5. "Google Flow is slow/timing out"

**Cause:** High server load or network latency.

**Fix:**
1. Increase Max Retries to 5
2. Increase Random Delay to 30–60 seconds
3. Run during off-peak hours
4. Check your internet speed: [speedtest.net](https://www.speedtest.net)
5. Use a wired connection if possible

---

## FAQs

### General

**Q: Is Veo Automation safe?**  
A: Yes. The extension:
- Runs entirely on your computer (no data sent to external servers)
- Uses Chrome's Debugger API to simulate clicks on Google Flow
- Never reads your personal data, passwords, or account credentials
- Is 100% free with no hidden costs

**Q: Do I need a special account?**  
A: No. The extension works with your existing Google account on [Google Flow](https://labs.google/fx/tools/flow). No sign-up required.

**Q: Will Google Flow ban me for using this?**  
A: No. Veo Automation is an automation layer on top of Google Flow — it doesn't violate any terms. It's similar to using Google Chrome's built-in automation tools.

**Q: Can I use this on mobile?**  
A: No. This is a Chrome/Edge desktop extension. Mobile automation is not supported.

### Usage

**Q: How many prompts can I run at once?**  
A: Unlimited. Run 1 prompt or 10,000 — the extension will process them in order.

**Q: Can I use different models for different prompts?**  
A: No. All prompts in a batch must use the same model. Run separate batches for different models.

**Q: What if a prompt fails?**  
A: The extension will auto-retry up to your Max Retries setting. If it still fails, it's marked as ❌ Failed. You can inspect the error and retry manually.

**Q: Can I stop a batch and resume later?**  
A: No. You can stop a batch with ⏹ Stop, but you cannot resume from where you left off. You'd need to remove completed prompts and run the remaining ones in a new batch.

**Q: How long does a batch take?**  
A: Depends on:
- **Model:** Omni Flash is fastest (30s–1min per prompt), Veo 3.1 Quality is slowest (2–5 min)
- **Queue:** Google Flow's server load
- **Settings:** Random Delay and Concurrent Prompts

Example: 50 prompts with Veo 3.1 Fast = 1–3 hours.

### Features

**Q: Does this support GIFs?**  
A: Yes. Select **GIF** in the Quality dropdown for animated GIF output instead of video.

**Q: Can I upload reference images?**  
A: Yes. Use **Frame to Video** (for start/end frames) or **Image to Image** (for style guidance). Ingredients to Video supports up to 6 reference images.

**Q: What languages are supported?**  
A: 20 languages:
- English, Spanish, Portuguese, French, German
- Japanese, Chinese (Simplified), Hindi, Urdu, Korean
- Turkish, Russian, Italian, Vietnamese, Indonesian
- Bengali, Polish, Persian, Dutch, Arabic (with RTL support)

Switch via the 🌐 Language button.

---

## Support

### Need Help?

📧 **Email:** [veosupport@devoveagency.com](mailto:veosupport@devoveagency.com)

📖 **Website:** [https://veoautomation.com](https://veoautomation.com)

🎥 **YouTube:** [https://www.youtube.com/@Veoautomation1](https://www.youtube.com/@Veoautomation1)

💬 **TikTok:** [https://www.tiktok.com/@veoautomation](https://www.tiktok.com/@veoautomation)

🐦 **X (Twitter):** [https://x.com/veoautomation](https://x.com/veoautomation)

👥 **Facebook:** [https://www.facebook.com/veoautomation](https://www.facebook.com/veoautomation)

🔗 **Reddit:** [https://www.reddit.com/user/Aware-Cost-8674/](https://www.reddit.com/user/Aware-Cost-8674/)

### Reporting Bugs

When reporting a bug, please include:
1. What you were trying to do
2. What happened instead
3. Your browser version and OS
4. Generation mode (Text to Video, Frame to Video, etc.)
5. Any error messages from the Prompt Queue

### Feature Requests

Have an idea for a new feature? Email [veosupport@devoveagency.com](mailto:veosupport@devoveagency.com) with:
1. Feature description
2. Why it would be useful
3. Example use case

---

## Version History

### v1.0.2 (June 2026)
- Welcome intro screen with 5-step quick start guide
- UI expanded from 10 to 20 languages (added Urdu, Turkish, Russian, Italian, Vietnamese, Indonesian, Bengali, Polish, Persian, Dutch)
- All welcome text fully translated in all 20 languages
- "Don't show this again" preference saved permanently

### v1.0.1 (May 2026)
- Full internationalization — extension UI translated into 20 languages
- Arabic right-to-left (RTL) layout support
- Language selector — globe icon in the TabNav top-right corner
- 80+ UI strings now fully translated with zero hardcoded English

### v1.0.0 (May 2026)
- Initial public release
- Support for 5 generation modes (Text to Video, Frame to Video, Ingredients to Video, Text to Image, Image to Image)
- All Google AI models (VEO 3.1, Nano Banana, Imagen 4)
- Batch prompt input (paste, .txt, .csv, .xlsx)
- Auto-download (720p, 1080p, 4K, GIF)
- Custom folder names and auto-rename
- Smart retry logic (0–10 retries)
- Random delay (for natural pacing)
- Concurrent prompt processing
- Real-time progress monitoring
- Full privacy — no data collection

---

## Disclaimer

Veo Automation is an independent tool and is NOT affiliated with Google LLC, Google DeepMind, or Alphabet Inc. VEO, Veo 3.1, Nano Banana, Imagen, Google Flow, and related trademarks are the property of Google.

This extension is an automation layer for Google Flow's existing capabilities. Users are responsible for ensuring their use of generated content complies with applicable laws and Google's content policies.

---

**Happy generating! 🚀**  
For questions, feedback, or support, reach out to [veosupport@devoveagency.com](mailto:veosupport@devoveagency.com)

**Visit us:**
- 🌐 [https://veoautomation.com](https://veoautomation.com)
- 📲 [Chrome Web Store](https://chromewebstore.google.com/detail/veo-automation-free-veo-n/lnadnaegfljibehcgclljdefggflfpkn)
