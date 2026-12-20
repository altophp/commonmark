<h1 align="center">
  <a href="https://altophp.com/commonmark">
    <img src=".github/alto-commonmark.svg" alt="ALTO CommonMark">
  </a>
</h1>

Reusable `league/commonmark` extensions in a monorepo, installable as either the umbrella package `alto/commonmark` or as standalone per-extension packages.

<p align="center">
  <a href="https://github.com/altophp/commonmark"><img alt="PHP Version" src="https://img.shields.io/badge/PHP-8.3+-1e40af?logoColor=white&amp;labelColor=000"></a>
  <a href="https://github.com/altophp/commonmark/actions"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/altophp/commonmark/CI.yml?branch=main&amp;label=Tests&amp;logoColor=white&amp;logoSize=auto&amp;labelColor=000&amp;color=2563eb"></a>
  <a href="https://packagist.org/packages/alto/commonmark"><img alt="Packagist Version" src="https://img.shields.io/packagist/v/alto/commonmark?label=Stable&amp;logoColor=white&amp;logoSize=auto&amp;labelColor=000&amp;color=4ba3f7"></a>
  <a href="https://github.com/sponsors/smnandre"><img alt="GitHub Sponsors" src="https://img.shields.io/github/sponsors/smnandre?logo=github-sponsors&amp;logoColor=4ba3f7&amp;logoSize=auto&amp;label=%20Sponsor&amp;labelColor=000&amp;color=2979ff"></a>
  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/github/license/altophp/commonmark?label=License&amp;logoColor=white&amp;logoSize=auto&amp;labelColor=000&amp;color=1e40af"></a>
</p>

## Installation

Install ALTO CommonMark with Composer:

```bash
composer require alto/commonmark
```

`alto/commonmark` declares `replace` on all standalone packages, so dependency resolution stays compatible whether you install one or all.

ALTO CommonMark requires PHP 8.3 or later and `league/commonmark`.

## Quick Start

```php
use Alto\CommonMark\Extension\HeadingLevel\HeadingLevelExtension;
use League\CommonMark\Environment\Environment;
use League\CommonMark\Extension\CommonMark\CommonMarkCoreExtension;
use League\CommonMark\MarkdownConverter;

$environment = new Environment();
$environment->addExtension(new CommonMarkCoreExtension());
$environment->addExtension(new HeadingLevelExtension(['down' => 1]));

echo (new MarkdownConverter($environment))->convert('# Hello');
```

This renders `<h2>Hello</h2>` so the document can sit beneath a page title.

## Documentation

Read the complete guide at [altophp.com/commonmark](https://altophp.com/commonmark).
It covers installation, extension selection, configuration, examples, and the
security boundaries of file-reading extensions.

## Packages

| Extension | Description | GitHub | Packagist |
|-----------|-------------|--------|-----------|
| CodeBlockTitle | Titled fenced code blocks rendered as `<figure>` | [GitHub](https://github.com/altophp/commonmark-code-block-title) | [Packagist](https://packagist.org/packages/alto/commonmark-code-block-title) |
| ContentSlicer | Wraps heading sections in semantic `<section>` elements | [GitHub](https://github.com/altophp/commonmark-content-slicer) | [Packagist](https://packagist.org/packages/alto/commonmark-content-slicer) |
| HeadingLevel | Shift or remap heading levels across the document | [GitHub](https://github.com/altophp/commonmark-heading-level) | [Packagist](https://packagist.org/packages/alto/commonmark-heading-level) |
| Import | Import file contents into code blocks with line ranges | [GitHub](https://github.com/altophp/commonmark-import) | [Packagist](https://packagist.org/packages/alto/commonmark-import) |
| Include | Inline-include Markdown fragments for doc composition | [GitHub](https://github.com/altophp/commonmark-include) | [Packagist](https://packagist.org/packages/alto/commonmark-include) |
| LinkRewriter | Rewrite links & images via base URI, map, or regex | [GitHub](https://github.com/altophp/commonmark-link-rewriter) | [Packagist](https://packagist.org/packages/alto/commonmark-link-rewriter) |
| Source | Embed source files with line numbers and highlighting | [GitHub](https://github.com/altophp/commonmark-source) | [Packagist](https://packagist.org/packages/alto/commonmark-source) |
| TableOfContents | Auto-generated TOC from headings via `@toc` | [GitHub](https://github.com/altophp/commonmark-table-of-contents) | [Packagist](https://packagist.org/packages/alto/commonmark-table-of-contents) |
| Tabs | Accessible ARIA tabbed UI from a simple `@tabs` directive | [GitHub](https://github.com/altophp/commonmark-tabs) | [Packagist](https://packagist.org/packages/alto/commonmark-tabs) |

## Extensions

### CodeBlockTitle
The detail that signals craft — adds a `title="..."` to any fenced code block and wraps it in a semantic `<figure>`/`<figcaption>`. One small thing that makes a doc site feel finished.

````markdown
```php title="hello.php"
echo "Hello";
```
````

```html
<figure class="code-block has-title" data-title="hello.php">
  <figcaption class="code-title">hello.php</figcaption>
  <pre><code class="language-php">echo "Hello";
</code></pre>
</figure>
```

[Documentation](https://altophp.com/commonmark/docs/extensions/code-block-title) · [GitHub](https://github.com/altophp/commonmark/tree/main/src/Extension/CodeBlockTitle) · [Packagist](https://packagist.org/packages/alto/commonmark-code-block-title)

---

### ContentSlicer
The rarest one in the set. Most processors stop at rendering headings as tags — this one restructures the entire document into a properly nested `<section>` tree, giving CSS selectors, JavaScript, and accessibility tooling something real to work with. No custom syntax needed.

```markdown
## Subtopic 1
More content.
## Subtopic 2
Final content.
```

```html
<section><h2>Subtopic 1</h2><p>More content.</p></section>
<section><h2>Subtopic 2</h2><p>Final content.</p></section>
```

[Documentation](https://altophp.com/commonmark/docs/extensions/content-slicer) · [GitHub](https://github.com/altophp/commonmark/tree/main/src/Extension/ContentSlicer) · [Packagist](https://packagist.org/packages/alto/commonmark-content-slicer)

---

### HeadingLevel
The one you don't need until you really do — then it's irreplaceable. Shifts, remaps, or transforms heading levels when embedding content from one context into another without heading hierarchy collisions.

```markdown
# Title
## Section
```

```html
<!-- with down: 1 -->
<h2>Title</h2>
<h3>Section</h3>
```

[Documentation](https://altophp.com/commonmark/docs/extensions/heading-level) · [GitHub](https://github.com/altophp/commonmark/tree/main/src/Extension/HeadingLevel) · [Packagist](https://packagist.org/packages/alto/commonmark-heading-level)

---

### Import
Solves copy-paste drift between your docs and your source code. Pulls external file content directly into a code block — with line-range selection, language hinting, and depth-limited circular-import protection.

```markdown
@import "src/Auth.php" {lines: 1-30, lang: php}
```

```html
<pre><code class="language-php">// src/Auth.php lines 1–30
</code></pre>
```

[Documentation](https://altophp.com/commonmark/docs/extensions/import) · [GitHub](https://github.com/altophp/commonmark/tree/main/src/Extension/Import) · [Packagist](https://packagist.org/packages/alto/commonmark-import)

---

### Include
The backbone of large documentation sets. Pulls in and fully parses markdown fragments inline — making one-file-per-section composition possible without a build system.

```markdown
@include "parts/intro.md"
```

```html
<h2>Introduction</h2>
<p>This is the introduction section.</p>
```

[Documentation](https://altophp.com/commonmark/docs/extensions/include) · [GitHub](https://github.com/altophp/commonmark/tree/main/src/Extension/Include) · [Packagist](https://packagist.org/packages/alto/commonmark-include)

---

### LinkRewriter
Indispensable plumbing for any hosted documentation setup. Decouples your markdown from your deployment URL with a composable chain of rewrite rules — base URI, exact maps, regex, and custom callbacks — applied in sequence.

```markdown
[Guide](/getting-started)
![Logo](/assets/logo.svg)
```

```html
<!-- with base_uri: https://docs.example.com -->
<a href="https://docs.example.com/getting-started">Guide</a>
<img src="https://docs.example.com/assets/logo.svg" alt="Logo">
```

[Documentation](https://altophp.com/commonmark/docs/extensions/link-rewriter) · [GitHub](https://github.com/altophp/commonmark/tree/main/src/Extension/LinkRewriter) · [Packagist](https://packagist.org/packages/alto/commonmark-link-rewriter)

---

### Source
The flagship of the set. Embeds a real file — not a copy — directly into your documentation, with syntax detection, line-range selection, line numbers, and per-line highlighting. Your docs stay in sync with your code by definition.

```markdown
@source "src/Service.php" {lines: 9-11, numbers: true, highlight: "9,11"}
```

```html
<div class="source-block">
  <div class="source-path">src/Service.php</div>
  <pre><code class="language-php"><span class="line highlighted"><span class="line-number">9</span>    public function add(int $a, int $b): int</span>
<span class="line"><span class="line-number">10</span>    {</span>
<span class="line highlighted"><span class="line-number">11</span>        return $a + $b;</span></code></pre>
</div>
```

[Documentation](https://altophp.com/commonmark/docs/extensions/source) · [GitHub](https://github.com/altophp/commonmark/tree/main/src/Extension/Source) · [Packagist](https://packagist.org/packages/alto/commonmark-source)

---

### TableOfContents
A must-have for any document longer than a page. Drop `@toc` where you want the contents list — headings are collected, IDs assigned, and a navigable list rendered in one pass.

```markdown
@toc {min: 2}
## Introduction
## Setup
```

```html
<div class="table-of-contents" id="toc">
  <ul>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#setup">Setup</a></li>
  </ul>
</div>
```

[Documentation](https://altophp.com/commonmark/docs/extensions/table-of-contents) · [GitHub](https://github.com/altophp/commonmark/tree/main/src/Extension/TableOfContents) · [Packagist](https://packagist.org/packages/alto/commonmark-table-of-contents)

---

### Tabs
One directive, fully accessible tabbed UI, zero JavaScript to write. Wraps content in proper ARIA `tablist`/`tab`/`tabpanel` roles with a self-contained switching script.

````markdown
@tabs
@tab "PHP"
```php
echo 'Hello';
```
@tab "JS"
```js
console.log('Hello');
```
@endtabs
````

```html
<div class="tab-group" data-tabs-id="tabs-1">
  <div class="tab-list" role="tablist">
    <button class="tab active" role="tab" aria-selected="true"  aria-controls="tabs-1-panel-0">PHP</button>
    <button class="tab"        role="tab" aria-selected="false" aria-controls="tabs-1-panel-1">JS</button>
  </div>
  <div class="tab-panels">
    <div class="tab-panel" id="tabs-1-panel-0" role="tabpanel">…</div>
    <div class="tab-panel" id="tabs-1-panel-1" role="tabpanel">…</div>
  </div>
</div>
```

[Documentation](https://altophp.com/commonmark/docs/extensions/tabs) · [GitHub](https://github.com/altophp/commonmark/tree/main/src/Extension/Tabs) · [Packagist](https://packagist.org/packages/alto/commonmark-tabs)

## Contributing

Contributions of all kinds are welcome. Visit the
[project on GitHub](https://github.com/altophp/commonmark) to
[report a bug](https://github.com/altophp/commonmark/issues/new),
[suggest a feature](https://github.com/altophp/commonmark/issues/new), or
[open a pull request](https://github.com/altophp/commonmark/pulls).

Before submitting code, run:

```bash
# Runs PHP CS Fixer, PHPStan, and PHPUnit
composer qa
```

Changes to public behavior should include tests and documentation.

## Support

ALTO CommonMark is open source and independently maintained by
[Simon André](https://smnandre.dev). If it is useful to your work, you can
support its continued development through
[GitHub Sponsors](https://github.com/sponsors/smnandre).

Sharing the package or
[starring it on GitHub](https://github.com/altophp/commonmark) also helps.

## License

ALTO CommonMark is released by [ALTO PHP](https://altophp.com) under the
[MIT License](LICENSE).
