# htv-marketing-skill

English | [Tiếng Việt](README.vi.md)

Nine skills for AI coding agents that read `SKILL.md` folders (for example Claude Code). They cover two marketing workflows:

- **Website SEO**: plan a topic cluster, write articles, link them, then publish to WordPress with images and Rank Math metadata.
- **YouTube SEO**: turn a video link, script or sheet row into a title, description, tags, thumbnail text and first comment.

No website, channel or account is built in. You supply your own through local files that git ignores.

## Skills

| Skill | Use it when | Languages |
| --- | --- | --- |
| `topic-cluster-architecture` | You need to decide which pages should exist, which page owns which question, and in what order to publish | [vi](skills/vi/topic-cluster-architecture/SKILL.md) |
| `content-geo` | You need a content brief, a full article, an audit, or an AI Summary Box / Key Takeaways for one page | [vi](skills/vi/content-geo/SKILL.md) |
| `semantic-internal-linking` | Pages exist and you need to plan, audit or place internal links | [vi](skills/vi/semantic-internal-linking/SKILL.md) |
| `wordpress-post-upload` | You want to create or update a WordPress post: author, categories, tags, schedule, images, optional JetEngine relations | [en](skills/en/wordpress-post-upload/SKILL.md) · [vi](skills/vi/wordpress-post-upload/SKILL.md) |
| `wordpress-image-upload` | You want to optimize an image to WebP, write its title/alt/caption/description, and upload it | [en](skills/en/wordpress-image-upload/SKILL.md) · [vi](skills/vi/wordpress-image-upload/SKILL.md) |
| `wordpress-rankmath-seo` | You want to set the Rank Math SEO title, description and focus keywords of a post | [en](skills/en/wordpress-rankmath-seo/SKILL.md) · [vi](skills/vi/wordpress-rankmath-seo/SKILL.md) |
| `youtube-optimize-from-link` | You have one or more YouTube links and want finished metadata saved to a file | [vi](skills/vi/youtube-optimize-from-link/SKILL.md) |
| `youtube-seo-metadata` | You have a script, transcript or title and want metadata in your channel's voice | [vi](skills/vi/youtube-seo-metadata/SKILL.md) |
| `youtube-sheet-reader` | Your video data is in a Google Sheet, CSV or pasted table | [vi](skills/vi/youtube-sheet-reader/SKILL.md) |

The three WordPress skills have instructions in both languages. The other six are in Vietnamese only. The YouTube skills write Vietnamese metadata; their title examples come from real estate, with placeholders in place of project names.

## How the skills work together

```text
Website:  topic-cluster-architecture → content-geo → semantic-internal-linking
          → wordpress-image-upload / wordpress-post-upload / wordpress-rankmath-seo

YouTube:  youtube-optimize-from-link ─┐
                                      ├→ youtube-seo-metadata → title, description, tags, first comment
          youtube-sheet-reader ───────┘
```

- Each website skill also works on its own. The WordPress skills share one set of site profiles, so you enter credentials once.
- `youtube-optimize-from-link` needs `youtube-seo-metadata` installed. `youtube-sheet-reader` is optional.

## Install

1. Clone or download this repository.
2. Copy the skill folders you need into your agent's skills folder. For Claude Code that is `~/.claude/skills/`. Keep each folder whole.

   ```bash
   cp -r skills/en/wordpress-post-upload ~/.claude/skills/
   ```

   ```powershell
   Copy-Item -Recurse skills\en\wordpress-post-upload "$HOME\.claude\skills\"
   ```

3. Install only one language of each skill. Both versions have the same name and the same scripts.

What each group needs:

| Skills | Requirements |
| --- | --- |
| Content and linking | None |
| WordPress | Node.js 18+, an HTTPS WordPress site, an Application Password |
| `wordpress-image-upload` | Also Python 3 and Pillow with WebP support |
| `youtube-optimize-from-link` | `yt-dlp`. Optional fallbacks: `defuddle`, and Python with `youtube-transcript-api` |
| `youtube-sheet-reader` | None for CSV or pasted tables. The bundled Apps Script needs a Google Sheet and the YouTube Data API v3 service |

## Configure

### WordPress

Run these from the repository root, with your own site key and URL:

```powershell
node ./skills/en/wordpress-post-upload/scripts/wp-setup.mjs init --root ./private-wordpress --key blog-a --site https://example.com
```

This creates a blank env file and a site profile in `private-wordpress/`, without using the network. Fill in the username and Application Password in a local editor, not in chat. Then check the connection (read only):

```powershell
node ./skills/en/wordpress-post-upload/scripts/wp-setup.mjs check --profile ./private-wordpress/references/sites/blog-a.json
```

Use a new key for each additional site. See the [full setup guide](skills/en/wordpress-post-upload/references/site-setup.md) and the blank [single-site](skills/en/wordpress-post-upload/assets/single-site.env.example) and [multi-site](skills/en/wordpress-post-upload/assets/multi-site.env.example) templates.

### YouTube

1. In the `youtube-seo-metadata` folder, copy [channel-template.md](skills/vi/youtube-seo-metadata/channels/channel-template.md) to `channels/<channel-id>.md` and [channel-template-cta.md](skills/vi/youtube-seo-metadata/channels/channel-template-cta.md) to `channels/<channel-id>-cta.md`.
2. Replace every `<...>` with your channel's details. Add one pair of files per channel.
3. Optional: set `YOUTUBE_OPTIMIZE_PROJECT_INVENTORY` to a folder with your own project or product facts.
4. Optional: to fill a Google Sheet from your channel, follow the Apps Script steps in [youtube-sheet-reader](skills/vi/youtube-sheet-reader/SKILL.md).

## Keep private data private

- `.gitignore` excludes real `.env` files, `private-wordpress/`, receipts and real channel profiles. Do not force-add them.
- Ignore rules do not filter a ZIP you make by hand, and do not remove a secret that was already committed. Revoke an exposed Application Password.
- Media uploaded to WordPress may be public even when its post is a draft.

## Structure

```text
README.md, README.vi.md
skills/
  en/<skill-name>/     English instructions
  vi/<skill-name>/     Vietnamese instructions
    SKILL.md           what the agent reads first
    references/        details loaded when needed
    scripts/           helper scripts
    assets/            blank templates
    evals/             sample prompts with expected results
    agents/            display metadata for agent apps
```

Not every skill has every folder. `youtube-seo-metadata` also has `channels/`, and `youtube-sheet-reader` has `apps-script/`.

## Tests

The tests use local fixtures and never contact a website:

```powershell
node --test ./skills/en/wordpress-post-upload/scripts/wp-api.test.mjs ./skills/en/wordpress-post-upload/scripts/wp-setup.test.mjs
python -B -m unittest discover -s ./skills/en/wordpress-image-upload/scripts -p test_optimize_webp.py
```

## License

[MIT](LICENSE)
