## memex CLI

Markdown-first personal knowledge base - with YAML front matter, taxonomy, and Jekyll sync.  

## Quick Start
```bash
git clone https://github.com/kay-a11y/m3m3x.git
cd m3m3x
pip install -e .
memex init
````

## Commands

### Setup & housekeeping
* [memex init](./memex-init) - Bootstrap config and taxonomy
* [memex clean](./memex-clean) - Normalize Unicode punctuation in Markdown
* [memex yfm](./memex-yfm) - Work with YAML front matter

### Content creation  
* [memex new](./memex-new) - Create new notes with front matter

### Taxonomy
* [memex taxa](./memex-taxa) - Manage categories and tags

### Utils
* [memex base2img](./memex-base2img) - Extract base64 images into assets

## Example Workflow

```bash
◎ memex new "nvim-love" --interactive
◎ memex taxa add tags "vim" "workflow"
◎ memex clean docs/blog/2025-09-26-nvim-love.md -w
◎ git commit -am "Add new post: Nvim love"
```

For all options: `memex --help`
