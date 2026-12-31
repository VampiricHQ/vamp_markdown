# vamp_markdown

Render documentation into a typed `html.Html` fragment with Blood 0.0.24. This package uses the Blood `md` parser's GFM events and the `html` package's escaped text and attribute writers. It requires no runtime effects.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Supply Markdown directly to the renderer. It processes the text in memory.

From a generated Vampiric app, install the tagged release.

```sh
blood pkg add github:VampiricHQ/vamp_markdown@v0.0.1
vamp check
vamp test
```

For a local checkout, copy `package.blood` and `markdown.blood` into `vendor/vamp_markdown/`. Add `"vendor/vamp_markdown"` to the app's `workspace.blood` members and `Dep { name: "vamp_markdown", caps: [] }` to the app's `package.blood` dependencies. Run `blood pkg lock`, `vamp check` and `vamp test`.

## A guide view

Load authorized content in `app/models/guide.blood`. Pass the title and Markdown body through `app/controllers/guides.blood` to `app/views/guides.blood`. Handle rendering errors before sending the response.

```blood
priv fn guide_view(title: str, source: str) -> html.Html fails { vamp_markdown.RenderError } {
    let body = vamp_markdown.render(source)?
    html"<article><h1>$title</h1>$body</article>"
}
```

The fragment supports headings, paragraphs, emphasis, strikeout, block quotes, ordered and unordered lists, code, thematic breaks, pipe tables, explicit links, reference links and HTTPS autolinks. Task markers appear as plain text.

## Output policy

- Raw HTML appears as escaped text. Only renderer-selected elements and attributes are emitted. Images retain their labels and never generate an image request.
- Links allow `/rooted/paths`, `#fragments` and `https://` URLs without credentials. GFM `www.` autolinks use HTTPS. Explicit destinations are checked after entity decoding. Other destinations, including protocol-relative paths and mail links, keep their labels. The application owns any stricter host policy.
- The renderer accepts up to 128 KiB of source and returns at most 1 MiB of HTML. `SourceSize`, `OutputSize` and `Markup` fail without returning a partial document. Keep request size limits in the controller too.
- This is a Markdown renderer for HTML body content. It does not sanitize arbitrary HTML, generate heading anchors, load front matter, preserve table alignment, apply syntax highlighting or implement application-specific shortcodes.

Run `blood check && blood lint && blood test` in this checkout. The tests use local fixtures and require no network after dependencies are cached.
