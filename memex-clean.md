Normalize Unicode punctuation in Markdown files. Works on one file or many.  
*(perfect if fancy quotes & em-dashes drive you nuts)*

**Usage**  
```bash
# Print cleaned text to STDOUT
memex clean README.md

# Overwrite files in place
memex clean docs/drafts/my-doc.md -w
```

**Batch clean exmaple**

```bash
for f in docs/drafts/*.md; do
 memex clean "$f" -w 
done
```

**Effect**  
```txt
"“Hello there!” — said the hacker."
→ "Hello there!" - said the hacker.
```

**Notes**  
- Use `-w` to overwrite files in place.  
- Handy after pasting text from the web.  
- Full options: `memex clean -h`  

To customize replacements, edit `_REPLACE` in `memex/utils/text.py`.  
Never run `memex clean memex/utils/text.py`. If you do by accident, just run `git pull` to restore it.
