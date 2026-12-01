# Google Slides Site Embed

![Manifest V3](https://img.shields.io/badge/Manifest-V3-2563eb)
![Platform](https://img.shields.io/badge/Platform-Google%20Chrome-16a34a)
![Target](https://img.shields.io/badge/Target-Google%20Slides-f59e0b)

A Chrome extension that embeds external websites and web tools directly into Google Slides presentations (fullscreen slideshow mode) as draggable and resizable `<iframe>` overlays.

**[Documentation & Usage Guide (GitHub Pages)](https://ks-seed0310.github.io/gslide-embed-ext/)**  
*Once installed, you can also open the same guide directly by clicking the extension icon in your Chrome toolbar.*

---

## Features

* **Tag-Based Auto Embedding**  
  Write `$urlEmbed{URL}` inside any shape or text box on a slide. When you enter Slideshow mode, the tag text is automatically hidden and replaced with the live webpage.
* **Automatic Sizing & Positioning**  
  Detects the exact width, height, and screen coordinates of the target shape or text box and fits the embedded frame to match it.
* **Draggable & Resizable Overlay**  
  Hover over the embedded frame to reveal a minimal top drag bar (`⋮⋮ Move`), or drag any of its 4 edges and 4 corners to resize it freely during a presentation.
* **Slide Navigation Sync**  
  Automatically closes when moving to a slide without an embed tag, and switches URLs when navigating to another slide containing a different tag.

---

## Usage

### 1. Add an Embed Tag to Your Slide
In the Google Slides editor, create a dedicated shape (**Insert > Shape > Shapes > Rectangle**) or text box, and resize it to the exact dimensions and position where you want the webpage to appear.  
Enter the URL inside the box using either of the following formats:

```text
# Short syntax (Recommended)
$urlEmbed{https://example.com}

# Full syntax
slideEmbedExt.urlEmbed{https://example.com}
```

> **Important: Always use a dedicated, separate box for the embed tag**  
> This extension reads the bounding box of the entire shape or text box containing the tag and hides all text inside it.  
> If you append `$urlEmbed{URL}` to the same text box as your slide body or headings, **your regular text will be hidden and the iframe will cover the entire text box**.

```text
[Correct: Separate Boxes]                [Incorrect: Merged into One Box]
┌──────────────┬──────────────┐          ┌────────────────────────────┐
│ Body Text    │ [Embed Box]  │          │ Body Text                  │
│ (Remains)    │ $urlEmbed{..}│          │ Appended: $urlEmbed{..}    │
└──────────────┴──────────────┘          └────────────────────────────┘
```

### 2. Start the Slideshow
Click **Slideshow** in the top-right corner of Google Slides. The tag text disappears and the specified URL renders inside the frame.

---

## Controls in Slideshow Mode

| Action | How to Perform |
| :--- | :--- |
| **Move frame** | Hover over the frame to reveal the top bar (`⋮⋮ Move`) and drag it |
| **Resize frame** | Drag any of the **4 edges** or **4 corners** of the frame |
| **Hide temporarily** | Click the `×` button on the top-right of the hover bar |
| **Toggle visibility** | Press **`Alt + E`** |

> **Note on Slide Navigation Keys**  
> While interacting inside the embedded webpage, keyboard focus stays within the `<iframe>`. To advance slides using arrow keys (`→` / `←`), click once outside the frame (on the slide background) first.

---

## Installation

### Option A: From a Packaged Extension (`.crx`)
1. Download the latest `.crx` file from the [Releases](../../releases) page.
2. Open `chrome://extensions/` in Chrome.
3. Enable **Developer mode** in the top-right corner.
4. Drag and drop the `.crx` file onto the extensions page and click **Add extension**.
5. Reload (`F5`) any open Google Slides tabs.

### Option B: From Source (Unpacked Folder)
1. Clone this repository or download and extract the ZIP archive.
2. Open `chrome://extensions/` in Chrome and enable **Developer mode**.
3. Click **Load unpacked** and select the folder containing `manifest.json`.
4. Reload (`F5`) any open Google Slides tabs.

---

## Project Structure

```text
.
├── manifest.json   # Chrome Extension configuration (Manifest V3)
├── content.js      # Slideshow detection, coordinate calculation, and iframe overlay
├── index.html      # Usage guide (serves as both GitHub Pages doc and extension popup)
└── README.md       # Repository documentation
```

---

## Limitations

* **X-Frame-Options / CSP Restrictions**  
  Websites that send `X-Frame-Options: DENY` or restrictive `Content-Security-Policy` headers (such as Google Search, standard YouTube URLs, X/Twitter, and GitHub itself) cannot be embedded in an `<iframe>` due to browser security policies. Self-hosted tools on **GitHub Pages** or embed-friendly web apps work without issue.
* **Client-Side Only**  
  The embedded frame only renders in browsers where this extension is installed. Viewers without the extension will see the raw tag text.
