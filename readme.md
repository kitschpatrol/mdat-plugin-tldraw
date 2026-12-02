<!-- title -->

# mdat-plugin-tldraw

<!-- /title -->

<!-- badges -->

[![NPM Package mdat-plugin-tldraw](https://img.shields.io/npm/v/mdat-plugin-tldraw.svg)](https://www.npmjs.com/package/mdat-plugin-tldraw)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/license/mit)
[![CI](https://github.com/kitschpatrol/mdat-plugin-tldraw/actions/workflows/ci.yml/badge.svg)](https://github.com/kitschpatrol/mdat-plugin-tldraw/actions/workflows/ci.yml)

<!-- /badges -->

<!-- short-description -->

**Mdat plugin to embed tldraw diagrams in Markdown files.**

<!-- /short-description -->

## Overview

_**This is a plugin for the [mdat CLI tool](https://github.com/kitschpatrol/mdat), which is a simple Markdown templating system optimized for embedding dynamic content in repository readmes and the like.**_

This plugin makes it easy to embed [tldraw](https://www.tldraw.com) diagrams as SVG images in your Markdown files.

The plugin automatically generates both "light" and "dark" SVG variations of a tldraw sketch, and emits a `<picture>` element per [GitHub's guidelines](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#the-picture-element) to present the correctly themed image based on the viewer's preferences.

Generated assets are intelligently hashed to aid in cache busting. For locally referenced files, the image will only be regenerated when the content in the source file changes.

The rule accepts either a path to a local `.tldr` file, or remote tldraw URLs.

The implementation is based on [@kitschpatrol/tldraw-cli](https://github.com/kitschpatrol/tldraw-cli), which depends on Puppeteer to generate the assets, so it can be a bit slow. Referencing local files instead of remote URLs is recommended for improved performance.

## Getting started

<!-- dependencies -->

### Dependencies

- [Node.js](https://nodejs.org/) 24.16.0 or newer (specifically `^24.16.0 || >=26.3.0`)
- [mdat](https://www.npmjs.com/package/mdat) `^3.0.0` _(peer dependency)_

<!-- /dependencies -->

<!-- install({ dev: true }) -->

### Installation

Add it to your project as a development dependency:

```sh
npm install --save-dev mdat-plugin-tldraw
```

<!-- /install -->

Register the plugin in your mdat config file, e.g. `mdat.config.ts`:

```ts
import { defineConfig } from 'mdat'
import tldraw from 'mdat-plugin-tldraw'

export default defineConfig({
  ...tldraw,
})
```

## Usage

Assuming you have a `sketch.tldr` file in the root of your project, you can embed it in your Markdown file like this:

```markdown
<!-- tldraw({ src: "./sketch.tldr" }) -->
```

Then run the `mdat` CLI command on your Markdown file to expand the rule and embed the diagram:

```sh
mdat
```

To generate:

```markdown
<!-- tldraw({ src: "./sketch.tldr" }) -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sketch-63a3366c-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/sketch-63a3366c-light.svg">
  <img alt="tldraw diagram" src="assets/sketch-63a3366c-light.svg">
</picture>

<!-- /tldraw -->
```

By default, the generated assets are saved to an `./assets` folder adjacent the Markdown file.

You can customize this by passing a `dest` argument relative to the Markdown file, e.g.:

```markdown
<!-- tldraw({ src: "./sketch.tldr", dest: "./sketches" }) -->
```

## Example Output

Give:

```md
<!-- tldraw({ src: "./test/assets/tldraw-sketch.tldr" }) -->
```

Receive:

<!-- tldraw({ src: "./test/assets/tldraw-sketch.tldr" }) -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tldraw-sketch-132cbdb8-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/tldraw-sketch-132cbdb8-light.svg">
  <img alt="tldraw diagram" src="assets/tldraw-sketch-132cbdb8-light.svg">
</picture>

<!-- /tldraw -->

## Compatibility

This version of the plugin is only compatible with `mdat` 3.x.

Older `mdat` 2.x compatible versions [remain available](https://www.npmjs.com/package/mdat-plugin-tldraw/v/2.0.3), as do `mdat` 1.x compatible versions [here](https://www.npmjs.com/package/mdat-plugin-tldraw/v/1.0.9).

## Maintainers

[kitschpatrol](https://github.com/kitschpatrol)

<!-- contributing -->

## Contributing

[Issues](https://github.com/kitschpatrol/mdat-plugin-tldraw/issues) are welcome and appreciated.

Please open an issue to discuss changes before submitting a pull request. Unsolicited PRs are unlikely to be merged.

This repository uses [ksc](https://github.com/kitschpatrol/shared-config) to handle linting and formatting with the usual tools, plus [mdat](https://github.com/kitschpatrol/mdat) for readme placeholder expansion, and [chagent](https://github.com/kitschpatrol/chagent) to maintain the [changelog](changelog.md).

<!-- /contributing -->

<!-- license -->

## License

[MIT](license.txt) © [Eric Mika](https://ericmika.com)

<!-- /license -->
