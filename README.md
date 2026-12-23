<div align="center">

**Reverse Engineering & Software Analysis**

[Visit the site](https://klein-website.github.io/)

</div>

---

## About

A portfolio for reverse engineering work, shipped as a single hand-written HTML file. No framework, no bundler, no `node_modules`: the source you read is the code that runs. For once, there is nothing to deobfuscate.

## Features

- **Zero build:** HTML, CSS and vanilla JavaScript in one file, under 50 KB.
- **Decode trees:** Nuitka and Python bytecode pipelines expand inline, with braces drawn in pure CSS and height animated through `grid-template-rows: 0fr → 1fr`.
- **Self-closing panels:** an `IntersectionObserver` collapses them once off screen and corrects the scroll position.
- **Spring motion, no library:** CSS `linear()` easing with a `cubic-bezier()` fallback.
- **Scroll-driven parallax:** `animation-timeline: scroll()` where the browser supports it.
- **Interruptible ticker:** eases to a halt on hover or press through the Web Animations API, and idles off screen.
- **Resilient clipboard:** async Clipboard API, a legacy fallback and a screen-reader announcement.
- **Graceful degradation:** honours `prefers-reduced-motion` and stays readable without JavaScript.
- **Zero tracking:** no cookies or analytics. Google Fonts is the only third-party request.

## License

Released into the public domain under [The Unlicense](LICENSE). Fonts, brand icons and trademarks remain under their owners’ terms.
