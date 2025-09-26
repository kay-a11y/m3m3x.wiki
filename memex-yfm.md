Inspect and update YAML front matter in Markdown files.  
Normalizes key order, quotes, and updates metadata like `last_update`.

**Examples**  
```bash
# Update a single file
◎ memex yfm touch docs/homenet/2025-08-10-netmap.md

# Update multiple files
◎ memex yfm touch docs/linux/*.md

# Be explicit with the flag (same result)
◎ memex yfm touch docs/linux/*.md --last-update
```

**Effect**  
```yaml
---
layout: post
title: Home Net Troubleshooting
description: ''
date: 2025-08-10 23:24:00 +0100
last_update: 2025-08-13 17:42:47 +0100   # ← updated to now_str()
categories: ["🤖 tech","homenet"]
tags: ["🐧 Linux","🖥️ CLI"]
img_path: "/assets/img/posts/"
math: true
toc: true
comments: true
image: ""
---
```

**Notes**  
- Keeps keys in the order defined by `.memex.yml`.  