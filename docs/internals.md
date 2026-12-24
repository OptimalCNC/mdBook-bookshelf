# Internals

This page records the documentation index, asset, and shared-root model used by
`mdbook-bookshelf`.

## Shared Root

The directory containing `bookshelf.toml` is the mdBook root for every book.
Every `[[bookshelf.book]]` shares the same config root while using distinct
catalog IDs and source directories.

For example:

```toml
[book]
title = "Example Documentation"

[bookshelf]

[[bookshelf.book]]
id = "core"
title = "Core"
src = "docs"

[[bookshelf.category]]
title = "Guides"
books = ["core", "parser"]

[[bookshelf.book]]
id = "parser"
title = "Parser"
src = "modules/parser/docs"
```

Both books are loaded from the config root and shown through explicit
documentation index categories. The parser book's mdBook config keeps
`book.src = "modules/parser/docs"` instead of rebasing to `src = "docs"` under
`modules/parser`.

This keeps stock mdBook path resolution consistent for shared settings such as
themes, extra watch directories, and `output.html.additional-js`.

## Additional Assets

mdBook's `output.html.additional-css` and `output.html.additional-js` are
file-based. The configured paths are read from the mdBook root, copied into the
book output, and referenced from rendered HTML.

Because every book shares one mdBook root, `mdbook-bookshelf` does not stage
configured shared assets into child directories. Project-owned assets should
stay in normal config-root-relative paths and be listed in mdBook's standard
`additional-css` or `additional-js` settings.

## Documentation Index

After catalog validation and runtime asset generation, `mdbook-bookshelf` writes
a generated mdBook source book under
`[bookshelf].asset-dir/documentation-index/`.

The generated source contains:

- `SUMMARY.md`
- `index.md`

`SUMMARY.md` defines one chapter named by `[bookshelf].index-title`.
`index.md` contains a top-level heading, one `##` heading per configured
category, and card-style HTML entries for categorized books. Optional
description text appears inside each card. Each book entry links to that book's
source-derived `<src>/index.html` route.

The generated source is rendered with mdBook's normal HTML renderer into the
site root as `index.html`. That means the documentation index uses stock mdBook
chrome, theme assets, search UI, custom assets, configured preprocessors, and
live reload behavior. It omits the return-button runtime asset. Its sidebar
disables section labels so the single index chapter is not shown as a numbered
chapter.

Each explicit book is represented in the same catalog and is rendered only
through the category that references its book ID.

## Documentation Assets

Documentation runtime files live under `[bookshelf].asset-dir`, which
defaults to `.mdbook/bookshelf`.

These files are generated source assets, not authored docs. The build writes
`documentation-index.css`, `documentation-return.css`, and
`documentation-return.js` there. Content books receive the return assets
through mdBook's `additional-css` and `additional-js` lists. The generated
documentation index receives the card stylesheet. These assets are stable for a
given `mdbook-bookshelf` version. The build skips writing unchanged files.
mdBook copies them into each relevant output at the same relative path.

The build also writes a `README.md` file explaining that the directory is
managed by `mdbook-bookshelf`, plus a `.gitignore` file containing `*`. The
ignore file keeps generated runtime files, generated documentation-index
source, the generated README, and the generated `.gitignore` itself out of
version control.

`mdbook-bookshelf` intentionally does not provide an `install`-style command,
like `mdbook-mermaid` does, for writing these runtime files ahead of time. The
files are stable runtime artifacts, but they remain implementation details of the
documentation renderer integration. Generating them during build keeps that
boundary clear.

The serve watcher ignores only the configured asset directory and the output
directory, so unrelated `.mdbook` files remain watchable.

## Page Metadata

A preprocessor injects JSON metadata into each page. Content pages use
`documentationIndexTarget` for the return link. The generated documentation
index omits that field. An inline script sets mdBook's index URL from
`searchIndexTarget` before the searcher starts, since a page opened with
`?search=` requests the index immediately.

The shared index stores URLs relative to the portal root. On content pages,
a JavaScript `Proxy` adds `bookToSiteRoot` only when mdBook reads a result
URL. For example, on `modules/gcode-parser/docs/reference/modal-groups.html`,
mdBook supplies `../` to reach the book root and the proxy supplies
`../../../` to reach the portal root. This keeps the sidebar scoped to the
book and avoids rewriting the entire URL list on load.

## Scope

`mdbook-bookshelf` adds documentation portal behavior around stock mdBook:
multiple source trees, a generated documentation index, source-root link
rewriting, and site-wide search data.

It should not grow unrelated authoring features. Those belong in standalone
mdBook preprocessors, such as `mdbook-mermaid`, and can be enabled through
normal mdBook configuration.
