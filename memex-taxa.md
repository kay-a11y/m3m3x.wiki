Manage your memex taxonomy (categories and tags).  
All taxonomy data lives in `docs/_data/taxonomy.yml`, created during `memex init`.

**Subcommands**  
* `list`: show all current categories or tags.
* `add`:  add one or more new categories/tags.
* `rm`:   remove one or more categories/tags.

**Examples**  
```bash
# List categories
◎ memex taxa list cats

# List tags
◎ memex taxa list tags

# Add categories "proj" and "life"
◎ memex taxa add cats "proj" "life"

# Add tags "idea" and "hack"
◎ memex taxa add tags "idea" "hack"

# Remove category "proj"
◎ memex taxa rm cats "proj"

# Remove tags "idea" and "hack"
◎ memex taxa rm tags "idea" "hack"
```

**Notes**:

* Taxonomy is auto-synced with `docs/_data/taxonomy.yml`.