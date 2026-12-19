<h1 align="center">aa2img</h1>
<p align="center">
  <strong>Convert ASCII/Unicode diagrams into clean SVG and PNG images</strong>
</p>

<p align="center">
  <a href="https://rubygems.org/gems/aa2img"><img src="https://img.shields.io/gem/v/aa2img?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/aa2img"><img src="https://img.shields.io/gem/dt/aa2img?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="aa2img.gemspec"><img src="https://img.shields.io/badge/Ruby-3.2%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.2.0"></a>
  <a href="https://github.com/ydah/aa2img/actions/workflows/main.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/aa2img/main.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/aa2img/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/aa2img/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://github.com/ydah/aa2img/actions/workflows/zizmor.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/aa2img/zizmor.yml?style=flat-square&amp;branch=main&amp;label=zizmor" alt="zizmor status"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/aa2img/issues"><img src="https://img.shields.io/github/issues/ydah/aa2img?style=flat-square&amp;label=issues" alt="Open issues"></a>
  <img src="https://img.shields.io/badge/output-SVG%20%2F%20PNG-2f855a.svg" alt="Output SVG/PNG">
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#diagram-syntax">Diagram Syntax</a> •
  <a href="#themes">Themes</a>
</p>

---

`aa2img` parses text-based box diagrams and renders them as themed images.
It is useful for docs, README files, and architecture notes where you want to keep diagrams editable as plain text.

## Features

- Parses both Unicode and ASCII box-drawing styles (`┌─┐ │ └─┘` and `+--+ |  | +--+`)
- Detects section separators (`├──┤`) inside boxes
- Detects nested parent-child box structures
- Renders right-side annotations in `← note` format
- Handles full-width characters, including Japanese labels
- Supports `SVG` and `PNG` output
- Ships with 4 built-in themes: `default`, `blueprint`, `monochrome`, `modern`
- Supports vertical label alignment: `top`, `center`, `bottom`

## Installation

### Requirements

- Ruby `3.2+`
- ImageMagick (required only for PNG output)

```bash
# macOS
brew install imagemagick

# Ubuntu / Debian
sudo apt install imagemagick
```

### Add to Gemfile

```ruby
gem "aa2img", github: "ydah/aa2img"
```

After the gem is published to RubyGems, you can also install it with:

```bash
gem install aa2img
```

## Usage

### Quick Start (CLI)

1. Create a text diagram file:

```txt
┌────────────────────────────┐
│        API Gateway         │
├────────────────────────────┤
│        Application         │
│  ┌──────────────────────┐  │
│  │       Database       │  │
│  └──────────────────────┘  │
└────────────────────────────┘
```

2. Convert to SVG:

```bash
aa2img convert diagram.txt output.svg
```

3. Convert to PNG:

```bash
aa2img convert diagram.txt output.png --scale 3
```

### Commands

| Command | Description |
|---|---|
| `aa2img convert INPUT_FILE OUTPUT_FILE` | Convert text diagram to image (format inferred from extension) |
| `aa2img themes` | List available themes |
| `aa2img preview INPUT_FILE` | Show parsed AST tree for debugging |
| `aa2img version` | Show version |

### `convert` Options

| Option | Description |
|---|---|
| `--theme NAME_OR_PATH` | Built-in theme name (`default`, `blueprint`, `monochrome`, `modern`) or YAML file path |
| `--scale N` | Scale factor for PNG output (default: `2`) |
| `--valign POS` | Vertical label alignment (`top`, `center`, `bottom`) |

Notes:
- Use `-` as `INPUT_FILE` to read from stdin.
- Output format is inferred from `OUTPUT_FILE` extension (`.svg` or `.png`).

```bash
# Read from stdin
cat diagram.txt | aa2img convert - output.svg

# Use blueprint theme
aa2img convert diagram.txt blueprint.svg --theme blueprint

# Use custom theme file
aa2img convert diagram.txt custom.svg --theme ./themes/my-theme.yml

# Center label alignment
aa2img convert diagram.txt centered.svg --valign center
```

### Ruby API

```ruby
require "aa2img"

aa = <<~AA
  ┌──────┐
  │ Test │
  └──────┘
AA

# Get SVG string
svg = AA2img.convert(aa, format: :svg, theme: "default", valign: :center)

# Write to file (format inferred from extension)
AA2img.convert_to_file(aa, "diagram.png", theme: "monochrome", scale: 2, valign: :top)
```

## Diagram Syntax

### Basic Boxes

Unicode:

```txt
┌──────┐
│ API  │
└──────┘
```

ASCII:

```txt
+------+
| API  |
+------+
```

### Sectioned Boxes

```txt
┌────────────────┐
│ Presentation   │
├────────────────┤
│ Application    │
├────────────────┤
│ Infrastructure │
└────────────────┘
```

### Annotations

```txt
┌──────────┐  ← user input
│  REPL    │
└──────────┘
```

## Themes

Built-in themes:

- `default`: balanced light theme
- `blueprint`: deep-blue blueprint-like style
- `monochrome`: print-friendly grayscale style
- `modern`: clean, rounded, modern UI style

```bash
aa2img themes
```

CLI also accepts a YAML path for custom themes:

```bash
aa2img convert diagram.txt output.svg --theme ./themes/my-theme.yml
```

You can also pass a custom theme hash from Ruby:

```ruby
custom_theme = {
  "background_color" => "#ffffff",
  "box_fill" => "#f8fafc",
  "box_stroke" => "#334155",
  "text_color" => "#0f172a",
  "font_family" => "'Noto Sans JP', sans-serif"
}

svg = AA2img.convert(aa, format: :svg, theme: custom_theme)
```

## Notes

- Current parser behavior is optimized for box/layer diagrams.
- Annotation detection currently supports right-side `←` markers.
- `preview --format` is reserved for future expansion; current output is tree-style.

## Development

```bash
git clone https://github.com/ydah/aa2img.git
cd aa2img
bin/setup
bundle exec rspec
```

Run the example script:

```bash
bundle exec ruby examples/basic_usage.rb
```

## Contributing

Issues and pull requests are welcome at `https://github.com/ydah/aa2img`.

## License

[MIT License](LICENSE.txt)
