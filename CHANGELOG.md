# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Fixed

- Tables with a `role` attribute of `presentation` or `none` are no longer formatted as data tables unless the `all_tables` option is set.
- Table rows without an enclosing `table` element no longer raise a `NoMethodError` and are formatted as layout table rows.
- Paragraphs, headings, and other block elements at the start of a list item now stay on the same line as the bullet or number, and a paragraph at the end of a list item no longer adds a blank line after it. `<li><p>text</p></li>` is now formatted the same as `<li>text</li>`.
- Everything after the first line of a list item, including additional paragraphs, code blocks, blockquotes, and lines after a `<br>`, is now indented in Markdown output so that it remains part of the list item.
- Nested lists, blockquotes, and other blocks that start a list item are now part of the list item in Markdown output.
- A `<br>` at the end of a list item no longer adds a stray backslash in Markdown output.
- Carriage returns in preformatted text no longer move lines out of a list item or blockquote in Markdown output.

## 1.1.0

### Added

- Markdown output can now be generated with the `markdown` method or by calling `plain_text` with the new `markdown: true` option. Headings, bold, italic, strikethrough, inline code, links, images, blockquotes, code blocks, lists, horizontal rules, and data tables are converted to Markdown syntax.
- New `all_tables` option to format all tables as data tables regardless of their markup.
- The `template`, `svg`, `math`, `canvas`, `audio`, `video`, `select`, and `textarea` tags are now stripped from the output.
- The `main`, `figcaption`, `caption`, `summary`, `details`, `form`, `fieldset`, and `hgroup` tags are now formatted as block elements.
- The `menu` tag is now formatted as a bulleted list.
- New `ignore_nav` option to suppress non-content elements: `header`, `footer`, and `nav` tags along with any elements that have a `role` attribute of `navigation`, `banner`, or `contentinfo`.
- New `selector` option to limit output to elements matching a CSS selector.

### Changed

- Data tables are now detected by the presence of a `thead` or `tbody` element in addition to a non-zero `border` attribute since the `border` attribute is deprecated in HTML5.
- `mailto:` and `tel:` link URLs are now included in the output when the link text differs from the address.
- Return an empty string instead of `nil` when the parsed document has no body.
- Line breaks are normalized and whitespace stripped on plain text input for consistency with HTML input.
- Minimum required Ruby version is now 2.7.

### Fixed

- Data tables with an explicit `tbody`, `thead`, or `tfoot` no longer lose their pipe separators.
- Trailing spaces are no longer removed from inside `pre` tag content.
- Fixed quadratic slowdown when converting large documents.
- Multiline `href` values are rejected so `javascript:` URLs can no longer leak into the output.

## 1.0.5

### Changed

Only add pipes on tables if border attributes set to non-zero value.

## 1.0.4

### Changed

Small tweak to outputing link URLs when they don't make sense.

## 1.0.3

### Changed

- improve performance slightly by replacing runtime strings with constants
- testing on modern rubies (grosser)
- using gemspec in Gemfile (grosser)
- not shipping test files for smaller gem / faster installs / smaller cached gems (grosser)
- rake bump:patch -> increment version (grosser)
- rake release -> ship new version (grosser)

## 1.0.2

### Changed

- remove trailing whitespace on converted text.

## 1.0.1

### Changed

- better handling of non-html or nil text

## 1.0.0

### Added

- initial release
