---
name: wagtail
description: Builds and extends Wagtail CMS sites (Django). Covers Page models, StreamField, blocks (StructBlock, RichTextBlock, ImageChooserBlock), snippets, admin panels (FieldPanel, TabbedInterface), templates, get_context, and i18n/locale. Use when the user mentions Wagtail, wagtail repo, Django CMS, page types, StreamField, Wagtail blocks, snippets, Wagtail admin, or content modeling in Django.
---

# Wagtail

Wagtail is an open-source CMS built on **Django**. Use this skill when implementing or modifying page types, StreamField content, snippets, admin panels, or templates in a Wagtail project.

## When to read bundled docs vs inline guidance

- **Use this SKILL + [reference.md](reference.md) only** for: simple page/snippet/StreamField patterns, panel setup, get_context, template naming, and common imports. Avoid reading full doc files when the inline patterns and reference cover the need.
- **Read from `~/.cursor/skills/wagtail/docs/`** when: implementing StreamField data migrations, search/indexing, permissions, hooks, forms, or any API you’re unsure about. Read only the relevant section(s) when the doc file is long.

**Doc map (base path: `~/.cursor/skills/wagtail/docs/`):**

| Topic | Primary doc(s) |
|-------|----------------|
| Getting started | `getting_started/index.md`, `getting_started/tutorial.md`, `getting_started/integrating_into_django.md` |
| Pages | `topics/pages.md`, `reference/pages/index.md`, `reference/pages/model_recipes.md` |
| Templates | `topics/writing_templates.md` |
| StreamField (incl. blocks, migrations) | `topics/streamfield.md`, `reference/streamfield/index.md`, `reference/streamfield/blocks.md`, `reference/streamfield/data_migrations.md` |
| Images | `topics/images.md` |
| Snippets | `topics/snippets/index.md`, `topics/snippets/registering.md`, `topics/snippets/rendering.md` |
| Search | `topics/search/index.md`, `topics/search/indexing.md`, `topics/search/searching.md` |
| Panels | `reference/panels.md` |
| Models / Page API | `reference/models.md` |
| Tutorial (step-by-step) | `tutorial/index.md`, then `tutorial/customize_homepage.md`, `tutorial/create_portfolio_page.md`, etc. |
| Extending (forms, hooks, views) | `extending/index.md`, `extending/forms.md`, `reference/hooks.md` |
| Deployment | `deployment/index.md` |

**Source:** `git@github.com:wagtail/wagtail.git`. Docs are mirrored under this skill’s `docs/`.

---

## When to use this skill

Apply when the user is working on Wagtail or asks things like: “add a new page type”, “StreamField block”, “Wagtail snippet”, “page template”, “get_context”, “Wagtail panels”, “parent_page_types”, “Wagtail migration”, “Django CMS”.

**In scope:** Page models (Page/BasePage), StreamField and blocks, snippets, admin panels, templates, get_context, i18n/locale. **Read bundled docs** for: StreamField data migrations, search, permissions, hooks, forms, or unfamiliar APIs.

---

## Core Concepts

### Page hierarchy

- All page types inherit from `wagtail.models.Page` (or a project `BasePage`).
- Root is usually a single `HomePage`; other page types define `parent_page_types` / `subpage_types` to control where they can be created.
- Use `Page.content_panels`, `promote_panels`, `settings_panels` and add panels via `FieldPanel`, `MultiFieldPanel`, etc.

### StreamField and blocks

- **StreamField** stores a sequence of blocks (flexible content). Use `use_json_field=True` for the field.
- Blocks live in `wagtail.blocks` (CharBlock, TextBlock, RichTextBlock, StructBlock, ListBlock, StreamBlock) and `wagtail.images.blocks.ImageChooserBlock`, `wagtail.embeds.blocks.EmbedBlock`.
- Custom blocks: subclass `StructBlock` or `StreamBlock`; set `Meta.icon`, `template`, `label` as needed.
- In templates, iterate over the StreamField value and render each block (or use `{% include_block block %}`).

### Snippets

- Plain Django models registered with `@register_snippet` from `wagtail.snippets.models`.
- Use for reusable, non-page content (e.g. settings, reusable copy, media items). Choosers in StreamField or ForeignKey use snippet models.

### Templates

- By convention, templates live under each app’s `templates/` (e.g. `home/templates/home/home_page.html` for `HomePage`).
- Page model’s `template` attribute can override the default.
- Context: `request`, `page` (the page instance). Use `page.get_context(request)` or override `get_context()` on the page model to add variables.

### Admin panels

- `content_panels`: main content fields.
- `promote_panels`: slug, SEO, etc.
- `settings_panels`: visibility, etc.
- `TabbedInterface([ObjectList(content_panels, heading="Content"), ...])` for tabbed edit UI.
- Always use `FieldPanel('field_name')` (or appropriate panel) for each field that should be editable.

### Common gotchas

- **StreamField:** Use `use_json_field=True`; for changing block structure or data, follow `docs/reference/streamfield/data_migrations.md`.
- **Template resolution:** Default is `{app_label}/{model_name_snake}.html` (e.g. `home/home_page.html`). Override with the model’s `template` attribute.
- **Page queries:** Use `.live()` for public pages; use `.specific` when you need the concrete page class (e.g. `page.specific` or `Page.objects.specific()`).
- **Snippets:** Register with `@register_snippet`; define panels or use a `ModelAdmin`/`SnippetViewSet` so the admin can edit fields.

---

## Quick Patterns

### Page model (minimal)

```python
from wagtail.models import Page
from wagtail.admin.panels import FieldPanel
from wagtail.fields import RichTextField

class MyPage(Page):
    body = RichTextField(blank=True)
    content_panels = Page.content_panels + [FieldPanel("body")]
```

### StreamField with custom block

```python
from wagtail.fields import StreamField
from wagtail.blocks import StructBlock, CharBlock, RichTextBlock

class MyBlock(StructBlock):
    title = CharBlock()
    text = RichTextBlock()
    class Meta:
        template = "blocks/my_block.html"

class MyPage(Page):
    body = StreamField([("my_block", MyBlock())], use_json_field=True, blank=True)
    content_panels = Page.content_panels + [FieldPanel("body")]
```

### Snippet

```python
from wagtail.snippets.models import register_snippet

@register_snippet
class MySnippet(models.Model):
    title = models.CharField(max_length=255)
    # ... panels via ModelAdmin or SnippetViewSet
```

### get_context for listing child pages or related data

```python
def get_context(self, request):
    context = super().get_context(request)
    context["items"] = SomePage.objects.live().filter(locale=self.locale).order_by("-date")[:10]
    return context
```

---

## Additional resources

- **Bundled docs:** Use the doc map above; read from `~/.cursor/skills/wagtail/docs/` when the task needs authoritative detail (migrations, search, hooks, forms).
- **Quick lookup:** [reference.md](reference.md) — imports, panel/page conventions, StreamField basics, testing.
