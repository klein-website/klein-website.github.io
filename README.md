<div align="center">

**Reverse Engineering & Software Analysis**

[Visit the site](https://klein-website.github.io/)

</div>

## About

My reverse engineering portfolio, written by hand in a single HTML file. No frameworks and no build step, so for once there's nothing to deobfuscate.

## Features

- Plain HTML, CSS and JavaScript in one file, about 70 KB
- Expandable decode trees for Nuitka and Python bytecode
- Shimmer loading skeleton
- Smooth CSS animations, with [Motion](https://motion.dev) for the tap effect on buttons
- Respects reduced-motion settings and stays readable without JavaScript
- No cookies or analytics (Google Fonts and jsDelivr are the only third-party requests)

## Changelog

### 27 December 2026

#### Added

- YouTube-style loading skeleton

#### Changed

- Renamed “Tools & Languages” to “Toolkit”
- Switched social icons to Simple Icons and made the buttons slightly larger
- Larger text, with the system font on Apple devices
- Easier tapping on phones, spacing for notches and a still background on touch screens
- New spring tap effect on buttons; the Nuitka and PYC links no longer shrink when tapped
- Reformatted the code

#### Removed

- Symbol Recovery tools (GoReSym and rustfilt)

## License

Public domain under [The Unlicense](LICENSE). Fonts, brand icons and trademarks remain under their owners’ terms.
