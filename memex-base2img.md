Decode base64-encoded images in Markdown and rewrite links to saved files.  
For each source file, a sibling assets folder is created: `<basename>.assets`.

**Supported extensions**  
`.jpg`, `.png`, `.gif`, `.webp`

**Example**  
```bash
// file
◎ memex base2img docs/drafts/2025-09-07-doc_tweak.md
➜ Handling as file
Created: docs/drafts/2025-09-07-doc_tweak.assets
[+] Saved docs/drafts/2025-09-07-doc_tweak.assets/image_1.png (0.85 MB)
[✓] Rewrote 1 image in docs/drafts/2025-09-07-doc_tweak.md → docs/drafts/2025-09-07-doc_tweak.assets

// folder
// skip if there\'s no detected base64 in file
◎ memex base2img docs/drafts/
➜ Handle as folder
file=docs/drafts/backup.md
file=docs/drafts/fixing.md
file=docs/drafts/bookmark.md
[–] No base64 found in docs/drafts/backup.md, skipping assets dir.
[–] No base64 found in docs/drafts/fixing.md, skipping assets dir.
[–] No base64 found in docs/drafts/bookmark.md, skipping assets dir.
```