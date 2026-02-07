# Wagtail reference

Use this file for fast lookup of imports and conventions. For step-by-step or API details, read from `~/.cursor/skills/wagtail/docs/` (see SKILL.md doc map). For StreamField **data migrations**, read `docs/reference/streamfield/data_migrations.md`.

## Links

| Resource | URL |
|----------|-----|
| **Source (clone)** | `git@github.com:wagtail/wagtail.git` |
| **Docs in repo** | https://github.com/wagtail/wagtail/tree/main/docs |

## Docs structure (skill docs under `~/.cursor/skills/wagtail/docs/`)

- **getting_started/** — First steps, tutorial, demo site
- **tutorial/** — Tutorial index
- **topics/** — pages, writing_templates, images, search, snippets
- **advanced_topics/** — Third-party tutorials, etc.
- **extending/** — Extending Wagtail
- **reference/** — API/reference
- **deployment/** — Deployment
- **editor_manual/** — For editors
- **contributing/** — Contributing
- **releases/** — Release notes

## Key imports

```python
# Pages
from wagtail.models import Page, Site, Locale

# Fields
from wagtail.fields import RichTextField, StreamField

# Admin panels
from wagtail.admin.panels import (
    FieldPanel,
    MultiFieldPanel,
    TabbedInterface,
    ObjectList,
)

# Blocks
from wagtail.blocks import (
    CharBlock,
    TextBlock,
    RichTextBlock,
    StructBlock,
    StreamBlock,
    ListBlock,
    ChoiceBlock,
)
from wagtail.images.blocks import ImageChooserBlock
from wagtail.embeds.blocks import EmbedBlock

# Snippets
from wagtail.snippets.models import register_snippet
```

## Page model conventions

- **parent_page_types** / **subpage_types**: List of page classes (or `["*"]`) to restrict where this page can be created or what children it allows.
- **content_panels**, **promote_panels**, **settings_panels**: Panel groups.
- **edit_handler**: Optional; e.g. `TabbedInterface([ObjectList(content_panels, heading="Content"), ...])`.
- **template**: Optional template path (e.g. `"home/home_page.html"`).
- **get_context(self, request)**: Override to add template context; call `super().get_context(request)` and return the dict.

## StreamField

- Always use `use_json_field=True` for new StreamField definitions.
- Block types in the list are tuples: `("block_name", BlockClass())`.
- In templates, loop over the field value and use `block.block_type` and `block.value`, or `{% include_block block %}`.

## Testing

- `wagtail.test.utils.WagtailPageTests`: Base for page tests; provides `self.root`, helpers for creating tree.
- Create root with `Page.objects.get(id=1)` and add `HomePage` under it, then build the tree as needed.

## Quick gotchas

- StreamField: always `use_json_field=True`; schema/data changes → see `docs/reference/streamfield/data_migrations.md`.
- Page queries: use `.live()` for public pages; use `.specific` when you need the concrete class.
- Template default: `{app_label}/{model_name_snake}.html` (e.g. `home/home_page.html`).
