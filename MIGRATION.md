# LabelGallery migration

LabelGallery is superseded by **PrintHub Studio** in the `LabelArchitect`
repository on the `codex/printhub-studio-rewrite` branch.

The replacement includes:

- template library;
- responsive quick-print form;
- draft links using `?draft_id=...`;
- printer overview and status;
- ZebraTamer discovery and registration;
- the desktop template designer.

Keep the existing deployment available only during migration. New operator
bookmarks should use PrintHub Studio `/#/print`; existing draft links can target
the same application with `?draft_id=<id>#/print`.
