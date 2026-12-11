# Sudo Sapient brand files on GitHub

The logo files that our GitHub profiles and READMEs use. The full brand guidelines, and every other file, are at [brand-identity.sudosapient.dev](https://brand-identity.sudosapient.dev/).

| File | Use |
|---|---|
| `sudo-sapient-avatar.png` | Avatar for the enterprise, every organization and the shared `sudosapient` account. 1000 × 1000. |
| `sudo-sapient-horizontal-white.png` | Wordmark at the top of READMEs in dark mode |
| `sudo-sapient-horizontal-black.png` | Wordmark at the top of READMEs in light mode |
| `sudo-sapient-horizontal-*.svg`, `sudo-sapient-mark-*.svg` | Vector masters from the brand kit |

## Rules

- The logo is always one solid colour, white or black. Colour comes from the background, never from the logo.
- Don't redraw, stretch, recolour or animate the logo.
- A new organization gets `sudo-sapient-avatar.png` as its avatar and the wordmark at the top of its profile README.
- Brand colours are black, white and Sudo Blue (`#298DFF`) only.

To show the wordmark in a README, in the right colour for the reader's theme:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Sudo-Sapient/.github/main/brand/sudo-sapient-horizontal-white.png">
  <img alt="Sudo Sapient" src="https://raw.githubusercontent.com/Sudo-Sapient/.github/main/brand/sudo-sapient-horizontal-black.png" width="320">
</picture>
```
