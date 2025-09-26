Decode base64-encoded images in Markdown and rewrite links to saved files.  
For each source file, a sibling assets folder is created: `<basename>.assets`.

**Supported extensions**  
`.jpg`, `.png`, `.gif`, `.webp`

**Example**  
```bash
◎ memex base2img docs/drafts/2025-09-07-doc_tweak.md
➜ Handling as file
Created: docs/drafts/2025-09-07-doc_tweak.assets
[+] Saved docs/drafts/2025-09-07-doc_tweak.assets/image_1.png (0.85 MB)
[✓] Rewrote 1 image in docs/drafts/2025-09-07-doc_tweak.md → docs/drafts/2025-09-07-doc_tweak.assets
```