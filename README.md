# syn-ui

A tactical UI kit for Svelte 5 and Tailwind CSS 4.

## Development

Requires [Bun](https://bun.sh/).

```bash
bun install
bun run build:packages
bun run dev
```

The dev server runs the docs, component playground, and theme editor.

## Usage

syn-ui is not published to npm yet. Pack it locally first:

```bash
bun run build:packages
cd packages/svelte && bun pm pack
```

Then install it in a Svelte 5 app using Tailwind CSS 4.3+:

```bash
bun add /path/to/syn-ui-svelte-0.1.0.tgz bits-ui
```

Import the styles in your global CSS:

```css
@import 'tailwindcss';
@import '@syn-ui/svelte/styles.css';
```

Set a theme on `<html>` and add `syn-root` to `<body>`:

```html
<html data-theme="lavender">
  <body class="syn-root">
```

Use components:

```svelte
<script lang="ts">
  import { Button } from '@syn-ui/svelte';
</script>

<Button>Deploy</Button>
```

To let users switch themes at runtime, place `<ThemeSelect storageKey="theme" />` once in your layout or settings.

Built-in system font stacks are used by default. Override `--syn-font-sans`, `--syn-font-title`, or `--syn-font-mono` in CSS if you want custom fonts.

## Nix / NixOS

A flake dev shell is included if you use Nix:

```bash
nix develop
```

This provides `bun` (and works automatically with `direnv` via `.envrc`).

## License

[MIT](./LICENSE)
