# Fixture handbook

The Drive opens this file first: the shallowest README of the folder.

## Install

Run the installer.

## Links

- [Setup](setup.md) opens in place, at its top.
- [Setup, Configure section](setup.md#configure) opens in place, scrolled to *Configure*.
- [Back to Install](#install) scrolls within this page.
- [Notes, Écrit section](My%20Notes.md#écrit) opens a file with a space in its name, at an accented heading.
- [Deep guide](guides/deep.md) opens a nested file.
- [Custom anchor](#custom) scrolls to an anchor written in HTML.
- [Plain text notes](notes.txt) is not Markdown: opens its GitHub page.
- [Big file](big.md) is over 64 KB, skipped: opens its GitHub page.
- [License](../LICENSE) is outside the folder: opens its GitHub page.
- [Changelog](../CHANGELOG.md) is outside the folder: opens its GitHub page.
- [Example](https://example.com) opens in a new tab.

## Images

A repository image, relative to this file:

![Diagram](images/diagram.svg)

An external image, as written:

![Badge](https://img.shields.io/badge/fixture-ok-green)

## GitHub Flavored Markdown

| Feature | Expected |
| --- | --- |
| Table | renders as a table |
| Task list | two checkboxes, one checked |

- [x] Done
- [ ] Open

~~Struck~~ text, `inline code`, and a footnote.[^1]

<details><summary>Collapsed</summary>

Hidden until opened.

</details>

<script>alert('If you see this, sanitization failed')</script>

## Padding

Paragraph 1 of padding, here so the next section starts below the fold.

Paragraph 2 of padding, here so the next section starts below the fold.

Paragraph 3 of padding, here so the next section starts below the fold.

Paragraph 4 of padding, here so the next section starts below the fold.

Paragraph 5 of padding, here so the next section starts below the fold.

Paragraph 6 of padding, here so the next section starts below the fold.

Paragraph 7 of padding, here so the next section starts below the fold.

Paragraph 8 of padding, here so the next section starts below the fold.

Paragraph 9 of padding, here so the next section starts below the fold.

Paragraph 10 of padding, here so the next section starts below the fold.

Paragraph 11 of padding, here so the next section starts below the fold.

Paragraph 12 of padding, here so the next section starts below the fold.

<a id="custom"></a>
### Custom anchor target

The *Custom anchor* link lands here.

[^1]: The footnote text.
