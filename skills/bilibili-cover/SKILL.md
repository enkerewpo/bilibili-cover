---
name: bilibili-cover
description: Fetch the full-resolution cover image of a Bilibili video. Use when the user gives a b23.tv short link or a bilibili.com video link and asks for its cover, thumbnail or poster image.
---

# Bilibili video cover

The user gives a Bilibili link and wants the cover. Fetch the original image, not a thumbnail.

## Steps

```bash
cd "$(mktemp -d)"           # work in a scratch directory, not in the user's project

# 1. Expand short links; a bilibili.com/video/BV... link can skip this
U=$(curl -sIL -o /dev/null -w '%{url_effective}' '<link from the user>')
BV=$(echo "$U" | grep -oE 'BV[0-9A-Za-z]+')

# 2. Get the title, uploader and cover URL
curl -s -H 'User-Agent: Mozilla/5.0' \
  "https://api.bilibili.com/x/web-interface/view?bvid=$BV" | python3 -c "
import json,sys
d=json.load(sys.stdin)['data']
print(d['title']); print(d['owner']['name']); print(d['pic'])
"

# 3. Download. The Referer header is required; without it the CDN returns 403
curl -s -H 'Referer: https://www.bilibili.com/' -H 'User-Agent: Mozilla/5.0' \
  "<pic from step 2>" -o "<title>-cover.jpg"

# 4. Check it is really an image and look at its resolution
file "<title>-cover.jpg"
```

Then give the user the file, with the title, uploader and resolution.

## Notes

- **The `pic` field is the original image.** Do not append an `@...` resize suffix (such as `@672w_378h_1c.webp`); that returns a thumbnail. An `http://` URL can be used as is.
- Verify with `file`, which prints the real resolution. File size alone proves nothing: a 403 error page is also a few hundred bytes.
- Several links in one message: process each one and return all images together.
- Bangumi and course links (`/bangumi/`, `/cheese/`) have no BV id, so this API cannot fetch them. Tell the user instead of guessing.
