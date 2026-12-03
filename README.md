<!-- ryze-readme-header-v7 -->

<p align="center">
  <a href="https://www.get-ryze.ai/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=ryze-social-media-cursor-plugin&amp;utm_content=readme_logo">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/ryze-wordmark-dark.png">
      <img alt="Ryze AI" src="assets/ryze-wordmark-light.png" width="270">
    </picture>
  </a>
</p>

<h1 align="center">Social Media Posting by Ryze AI - Cursor Plugin</h1>

<p align="center">Use Cursor to publish, schedule, and review posts on Instagram, Facebook, TikTok, YouTube, LinkedIn, and Threads. Connect a social account to get started.</p>

<p align="center"><a href="#workflow-preview">Workflow preview</a> · <a href="#install">Install</a> · <a href="#related-ryze-repositories">Related repositories</a> · <a href="#license">License</a></p>

<p align="center">
  <a href="https://www.get-ryze.ai/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=ryze-social-media-cursor-plugin&amp;utm_content=readme_badge"><img alt="Ryze AI" src="https://img.shields.io/badge/Ryze_AI-FF6B35"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-16a34a"></a>
</p>

## Workflow preview

<p align="center"><img src="assets/features/skill-and-ryze.gif" width="1280" height="640" alt="Social Media Posting by Ryze AI - Cursor Plugin workflow comparison"></p>

| Capability | Without [Ryze](https://www.get-ryze.ai/) | With [Ryze](https://www.get-ryze.ai/) |
| --- | :---: | :---: |
| Review post metrics using the platform’s available data | ✅ | ✅ |
| Prepare and schedule platform-supported posts | ✅ | ✅ |
| Read authorized Instagram and LinkedIn analytics from the same Cursor chat | ❌ | ✅ |
| List scheduled posts for connected networks from Cursor | ❌ | ✅ |
| Schedule a supported post from Cursor via a connected account | ❌ | ✅ |

You can plan, schedule, and review posts in each social platform, or [connect Ryze in Cursor](https://www.get-ryze.ai/developers) to manage supported posts and reports in one place.

## Install

**In Cursor:**

Open **Cursor › Settings › MCP › Add new MCP server**. Select `http` and enter this URL:

```
https://social.get-ryze.ai/mcp
```

Or add the following entry to your project's `.cursor/mcp.json`. The same entry is in [mcp.json](mcp.json):

```json
{ "mcpServers": { "social-media-posting-by-ryze-ai": { "url": "https://social.get-ryze.ai/mcp" } } }
```

When Cursor opens a browser tab, sign in to [Ryze](https://www.get-ryze.ai/) and allow access. You don’t need an API key. To add the server to Claude Code, run `claude mcp add social --transport http https://social.get-ryze.ai/mcp`.

## Requirements

You can connect accounts before you choose a [Ryze AI](https://www.get-ryze.ai/) plan. To use the tools, you need an active [Ryze](https://www.get-ryze.ai/) plan or a 7-day trial. The assistant shows you the link the first time a tool requires a plan.

## What you can do

- **Instagram**: feed posts, carousels, Reels and Stories, first comment, collaborators, user tags; post analytics.
- **Facebook Pages**: posts, Reels, Stories and link carousels; post analytics.
- **TikTok**: videos and photo carousels with privacy, comment, duet and stitch settings; creator limits; post analytics.
- **YouTube**: videos and Shorts with title, description, tags, thumbnail, visibility and playlist; video analytics.
- **LinkedIn**: posts as a person or a company page, images, video, document carousels and polls; post analytics.
- **Threads**: posts, carousels and multi-post threads; post analytics.
- **All networks**: publish now or schedule in any time zone, list drafts, scheduled, published and failed posts, delete posts, upload media from a link, and read account details and followers.

To see a network’s tools, connect that network in [Ryze](https://www.get-ryze.ai/).

## Safety

Tools are labeled by what they do: read data, publish, or delete content. Your connected accounts determine which actions are allowed.

## Links

- [Website](https://www.get-ryze.ai?utm_source=github&utm_content=social-cursor-plugin)
- [Privacy policy](https://www.get-ryze.ai/privacy?utm_source=github&utm_content=social-cursor-plugin)
- Support: hello@get-ryze.ai

Social Media Posting by [Ryze AI](https://www.get-ryze.ai/) is an independent product. It is not affiliated with or endorsed by Meta, TikTok, Google, YouTube or LinkedIn.

[First run](FIRST-RUN.md)

## Related [Ryze](https://www.get-ryze.ai/) repositories

- [Ryze AI: Google Ads, Meta Ads, SEO - Cursor Plugin](https://github.com/Ryze-AI-Adgent/ryze-ads-seo-cursor-plugin): [Ryze AI](https://www.get-ryze.ai/) Cursor plugin for paid ads and SEO, with access to Google Ads, Meta Ads, GA4, Google Search Console, and other marketing data sources.
- [Meta Ad Library by Ryze AI - Cursor Plugin](https://github.com/Ryze-AI-Adgent/ryze-meta-ad-library-cursor-plugin): [Ryze AI](https://www.get-ryze.ai/) for Cursor: research competitors in the public Meta Ad Library and manage your own Google Ads and Meta Ads accounts.
- [Local SEO by Ryze AI - Cursor Plugin](https://github.com/Ryze-AI-Adgent/ryze-local-seo-cursor-plugin): [Ryze AI](https://www.get-ryze.ai/) Cursor plugin for local SEO: review Google Business Profile, Google Maps rankings, and local competitors.

## License

[MIT](LICENSE)

---

<p align="center"><a href="https://www.get-ryze.ai/">Ryze AI</a> · <a href="https://help.get-ryze.ai/">Help Center</a></p>
