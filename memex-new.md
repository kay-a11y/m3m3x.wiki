`memex new <slug> [--interactive|--folder <name>]`

* When interactive, **folder → categories → tags** exactly in that order.
* Date + title still auto-derived.

Example to create a new doc:

```bash
$ memex new git-cheat-sheet --interactive
✔ Created docs/cheatsheets/2025-08-13-git-cheat-sheet.md
```

Then it would prompt:

1. **Select folder** (auto-scans `docs/` subfolders)

```
➜ Select folder
   1) • LLM
   2)   aws
   3)   cheatsheets
   4)   drafts
   5)   git
   6)   homenet
   7)   learning_routes
   8)   linux
   9)   opsec
  10)   proxy
Choose one by number: 
```

2. **Select categories** (pre-ticked if dir\_rules match the chosen folder)

```
➜ Select categories
   1) [ ] 🤖 tech
   3) [x] 📖 cheatsheet
   4) [ ] 📝 drafts
   5) [ ] 🧙 git
   8) [ ] 🐧 linux
   9) [ ] 🤖 LLM
Select by number (comma-separated), or blank for none: 
```

3. **Select tags**

```
➜ Select tags
   1) [ ] 🐧 Linux
   2) [ ] 🖥️ CLI
   3) [ ] 🛜 IoT
   4) [ ] 🔀 LAN
   5) [ ] 🧙🏻 Git
Select by number (comma-separated), or blank for none: 
```

It then writes the file at `docs/cheatsheets/…` with the chosen cats/tags and your defaults.

## Creating the files the first time

**Option 1 - Interactive:**

```bash
$ memex new git-cheat-sheet --interactive
# 1) choose folder from detected `docs/*`
# 2) choose categories (pre-ticked from dir_rules)
# 3) choose tags
# -> writes docs/<chosen>YYYY-MM-DD-git-cheat-sheet.md with front matter
```

**Option 2 - Non-interactive but folder-fixed:**

```bash
$ memex new nmap-cheat-sheet --folder cheatsheets
# uses dir_rules for categories, leaves tags empty (or infer later)
```

**Option 3 - Fully explicit:**

```bash
$ memex new pi-cheat-sheet \
    --folder cheatsheets \
    --cats '["🤖 tech","cheatsheet"]' \
    --tags '["🖥️ CLI","🐧 Linux"]'

$ memex new docs-help \
    --no-date \
    --folder linux/system \
    --cats '["🤖 tech","🐧 linux"]' \
    --tags '["🐧 Linux", "💻 CLI","🐚 shell"]'
```