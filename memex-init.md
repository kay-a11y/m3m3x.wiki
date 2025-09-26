`memex init` would initilize two config files.

* **Repo defaults**: `/.memex.yml` (timezone, key order, dir\_rules, acronym\_map)
* **Taxonomy for prompts**: `/docs/_data/taxonomy.yml`

1. **Repo defaults & behvior**
    **`memex/.memex.yml`** (repo root)
    Holds defaults, timezone, acronym map, dir rules, and key toggles. Easy to version, not coupled to Jekyll rendering.

    ```yaml
    # sample of .memex.yml
    timezone: "Europe/London"
    frontmatter_defaults:
        layout: "post"
        img_path: "/assets/img/posts/"
        math: true
        toc: true
        comments: true
        image: ""
    titlecase:
        acronym_map:
        nmap: "Nmap"
        cli: "CLI"
        lan: "LAN"
        llm: "LLM"
        iot: "IoT"
        wifi: "Wi-Fi"
        ap: "AP"
    yfm:
        enforce_key_order:
        - layout
        - title
        - description
        - date
        - last_update
        - categories
        - tags
        - img_path
        - math
        - toc
        - comments
        - image
    dir_rules:
        "docs/cheatsheets/**":
        categories: ["🤖 tech","cheatsheet"]
        "docs/linux/**":
        categories: ["🤖 tech","linux"]
        "docs/homenet/**":
        categories: ["🤖 tech","homenet"]
    ```

2. **Shared taxonomy (used by both memex *and* Jekyll)**
    **`memex/docs/_data/taxonomy.yml`**
    Jekyll can read `_data/*` directly by the way.

    ```yaml
    # sample of docs/_data/taxonomy.yml
    categories:
    "🤖 tech": "tech"
    "git": "git"
    "linux": "linux"
    "cheatsheet": "cheatsheet"
    "draft": "draft"

    tags:
    "🤖 tech": "🤖 tech"
    "🐧 Linux": "🐧 Linux"
    "🖥️ CLI": "🖥️ CLI"
    "🛜 IoT": "🛜 IoT"
    "🧙🏻 Git": "🧙🏻 Git"
    ```

## Front-matter template (what gets injected)

When you create or first save a matching file:

```yaml
---
layout: post                       # from .memex.yml
title: Home Net Troubleshooting     # from filename + acronym_map
description: ''
date: 2025-08-10 23:24:00 +0100      # birth/first-commit, tz from .memex.yml
last_update: 2025-08-13 17:42:47 +0100
categories: ["🤖 tech","homenet"]     # from dir_rules or chosen interactively
tags: ["🐧 Linux","🖥️ CLI"] # from prompt or inferred
img_path: "/assets/img/posts/"
math: true
toc: true
comments: true
image: ""
---
```


