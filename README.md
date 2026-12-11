# bilibili-cover

An agent skill (Claude Code and other [skills](https://skills.sh)-compatible agents) that fetches the full-resolution cover image of a Bilibili video from a `b23.tv` short link or a `bilibili.com/video/BV...` link.

It resolves the short link, reads the cover URL from Bilibili's public video API, downloads it with the `Referer` header the CDN requires, and checks the real resolution with `file`. No API key is needed.

## Install

```bash
npx skills add enkerewpo/bilibili-cover -g
```

Or copy `skills/bilibili-cover/` into `~/.claude/skills/`.

## Use

Give the agent a link and ask for the cover, for example "get the cover of https://b23.tv/xxxx".

Requirements: `curl`, `python3`, `file`.

## Limits

Bangumi and course pages (`/bangumi/`, `/cheese/`) have no BV id and are not supported.

## License

MIT
