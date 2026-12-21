# AutoFlow Kit by JJUDROLABS

Free, import-ready **n8n** workflow templates for content creators — starting with **Template 01: one YouTube video → four ready-to-post drafts**.

**Live site:** https://jjudrolabs.github.io/autoflow-kit/

---

## Template 01 — YouTube / RSS → AI summary → 4-channel drafts → Google Sheets + alert

When a new video is published on a YouTube channel (or any RSS feed), this workflow:

1. Detects the new item with an **RSS trigger** (no YouTube API key needed).
2. Enriches it with the thumbnail and channel name via YouTube **oEmbed** (free, no key; falls back to RSS values if it fails).
3. Sends the title and description to **OpenAI** and gets back a strict-JSON summary plus drafts for **X, Threads, LinkedIn and Email**.
4. Logs the result to a **14-column Google Sheets** tracker (columns are mapped by header name).
5. Sends an alert to **Telegram or Slack** — choose one in the `Config (edit me)` node.

The JSON ships with **18 nodes** (12 workflow nodes + 6 on-canvas Sticky Notes that walk a beginner through the setup). All credentials are kept in n8n **Credentials** — there are no hardcoded keys.

### Download

- Direct file: https://jjudrolabs.github.io/autoflow-kit/template-01-content-repurpose.json
- Or from the landing page: https://jjudrolabs.github.io/autoflow-kit/

### How to use

1. In n8n: **New workflow → Import from File →** choose `template-01-content-repurpose.json`.
2. Open **Config (edit me)** and set your channel ID / RSS feed, language and alert channel (`telegram` or `slack`).
3. Connect your own credentials:
   - **OpenAI API key** (usage-based — a few cents per video)
   - **Google Sheets OAuth2** (one spreadsheet)
   - **Telegram Bot** or **Slack Bot** (only the one you chose)
4. Run a manual test once, then enable the workflow. It checks the feed hourly.

Tested with n8n 2.x.

---

## Repository contents

| Path | Description |
| --- | --- |
| `index.html` | Bilingual (KO / EN) landing page with the free download, Pro bundle roadmap and FAQ |
| `template-01-content-repurpose.json` | Free n8n template (Template 01) |
| `assets/template01_cover.png` | Cover image (1280×720) used for the Open Graph preview |

---

## Roadmap

- **Free templates #1–#3** — Template 01 is live; #2 and #3 are on the way.
- **Pro bundle** — three workflow files for creators, currently in preparation (coming soon). Free Template 01 is available now; release news will be posted on the landing page.
- **Async DFY setup** — a fixed-scope setup service for teams that want the workflows installed, connected and tested for them.

---

## License

Workflow files follow the **n8n Sustainable Use License**: free to use and modify for your own internal business, but you may not redistribute or resell the template files or host n8n as a SaaS for customers. AutoFlow Kit is an independent project, not affiliated with or sponsored by n8n GmbH. n8n is a trademark of n8n GmbH.
