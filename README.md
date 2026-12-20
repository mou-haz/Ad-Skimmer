# Ad Skimmer

**A rule-based Chrome extension for skipping video ads and dismissing repetitive page elements.**

Ad Skimmer lets you describe what to look for on a site using URL patterns and CSS selectors. When a rule matches, the extension can speed through an ad video and click a skip control, or simply click a button or other target element. You choose the sites and selectors; rules can be edited, enabled, exported, and shared.

## What it can do

- **Full mode:** Detect a matching ad video, mute it, seek close to its end, and click a matching skip control when one is visible.
- **Click Only mode:** Look for a matching button and click it without changing video playback. This also works for ordinary page actions, such as dismissing a module.
- **Custom rules:** Configure the URL pattern, video selectors, button selectors, and behavior for each site.
- **Import and export:** Back up rules or share them as JSON, individually or as a collection.
- **Shadow DOM support:** Search selectors inside open shadow roots as well as the regular page DOM.

> Ad Skimmer automates the selectors you provide; it is not a universal ad blocker. Websites can change their page structure, and rules may need updating.

## How rules work

A rule has a name, a URL pattern, a skip mode, and two lists of CSS selectors:

1. Ad Skimmer checks the current page URL against enabled rules. `*` matches any URL; `*` characters in other patterns act as wildcards. These are wildcard patterns, **not regular expressions**.
2. It checks matching pages for the elements described by the selectors. Put one CSS selector on each line. Video selectors must match the `<video>` element; skip-button selectors identify the control or target to click.
3. In **Full** mode, a matched video is muted and moved close to its end. In either mode, Ad Skimmer attempts to click a matching, visible skip target. **Click Only** rules can omit video selectors entirely.

### Example: YouTube ad video

| Setting | Value |
| --- | --- |
| Rule Name | `YouTube` |
| URL Pattern | `*` |
| Skip Mode | `Full (Speed up + Click button)` |

**Ad Video Selectors**

```css
.html5-video-player.ad-showing video:not(ytd-video-masthead-ad-primary-video-renderer *)
```

**Skip Button Selectors**

```css
.ytp-ad-skip-button-modern
.ytp-skip-ad-button
button[aria-label^='Skip ad']
```

This broad example applies on every URL. For a rule limited to YouTube, use a pattern such as `*://*.youtube.com/*` instead.

### Example: clear Reddit recents

| Setting | Value |
| --- | --- |
| Rule Name | `Reddit clear recents` |
| URL Pattern | `*://*.reddit.com/*` |
| Skip Mode | `Click Only (Just click skip button)` |

Leave **Ad Video Selectors** empty and add this to **Skip Button Selectors**:

```css
faceplate-tracker[noun="clear_recent_module"] button
```

When the matching Reddit page contains that target, Ad Skimmer attempts to click it. This example is disabled by default; enable it in the rule settings to use it.

## Get started

### Install locally

1. Clone or download this repository.
2. In Chrome, open `chrome://extensions` and turn on **Developer mode**.
3. Select **Load unpacked** and choose the repository's `src` directory (the extension manifest is `src/manifest.json`).
4. Open the extension's **Details** page and choose **Extension options** to edit site rules and general settings.

### Create a rule

1. Choose **Add New Site Rule**.
2. Give it a name and enter a URL wildcard pattern, for example `*://*.example.com/*`.
3. Choose **Full** or **Click Only**.
4. Add CSS selectors, one per line. Use video selectors for ad videos and skip-button selectors for clickable controls. For a click-only page action, leave the video selector list empty.
5. Save your settings and visit a matching page. You can export the rule to a JSON file or copy it to your clipboard to share it.

The extension also includes example rules for YouTube, Shahid, and Reddit. You can edit or reset them from the options page.

## Technology

- **Chrome Extension Manifest V3** with a background service worker
- **Vanilla JavaScript** for the content script, background logic, and settings UI
- **HTML and CSS** for the extension options page
- **Chrome APIs:** local extension storage for settings, content scripts for page inspection, and the Debugger API to dispatch skip-button clicks
- No framework, package manager, or third-party runtime dependency is currently required

## Privacy

Ad Skimmer's current implementation stores its settings and rules in Chrome's local extension storage. The source code does not include analytics, advertising, or a remote service that receives browsing history or rule data. The content script runs on HTTP and HTTPS pages, reads the current URL, and inspects page elements to apply your enabled rules. When a skip target is found, the extension uses Chrome's Debugger API to dispatch a click in the tab.

The extension requests broad HTTP/HTTPS host access so that user-defined rules can work across sites, as well as the `storage`, `tabs`, and `debugger` permissions. Only install it if you are comfortable granting these permissions. Exported or shared rule files may contain selectors or site patterns you have configured.

This summary describes the behavior of the code in this repository and should be reviewed if the implementation changes. It is not legal advice or a guarantee about future versions.

## License

There is currently no `LICENSE` file in this repository, so no open-source license has been granted. Copyright and reuse rights remain with the copyright holder; do not assume permission to redistribute, modify, or use this project. A license should be added here before the project is distributed under specific terms.

## AI assistance

This project was created with assistance from AI tools.

## Feedback

Found an issue or have a rule improvement? Open an issue in the [Ad Skimmer repository](https://github.com/mou-haz/Ad-Skimmer/issues).
