<div align="center">

**Reverse Engineering & Software Analysis**

[Visit the site](https://klein-website.github.io/)

</div>

## About

My reverse engineering portfolio, written by hand in a single HTML file. No frameworks and no build step, so for once there's nothing to deobfuscate. Almost.

## sample.bin

<details>
<summary><b>Do not open</b></summary>

<br>

You opened it. Good analyst. Decode this:

```text
66 6c 61 67 7b 74 6f 6f 5f 65 61 73 79 7d
```

<details>
<summary>Check your answer</summary>

<br>

`flag{too_easy}`

It was a decoy. Real samples rarely give up on the first layer.

<details>
<summary><b>Stage 2</b></summary>

<br>

```text
=4yclRWaoBCdpBCdhh2dgU3b5BCbsVGdgwGbnkEIk5WYgwSZslmZgUGa0BCZuV2U
```

Hint: read it backwards before you trust it.

<details>
<summary>Solution</summary>

<br>

```python
import base64
print(base64.b64decode("=4yclRWaoBCdpBCdhh2dgU3b5BCbsVGdgwGbnkEIk5WYgwSZslmZgUGa0BCZuV2U"[::-1]).decode())
```

> Send the file, and I'll tell you what it hides.

</details>
</details>
</details>
</details>

## Features

- Plain HTML, CSS and JavaScript in one file, about 80 KB
- Hero animation on desktop that resolves bytes into assembly and then source
- Control flow tree beside the name on desktop, with a looping execution trace
- Two-column desktop layout
- Shimmer loading skeleton
- Smooth CSS animations, with [Motion](https://motion.dev) for the tap effect on buttons
- Respects reduced-motion settings and stays readable without JavaScript
- No cookies or analytics (Google Fonts and jsDelivr are the only third-party requests)

## License

Public domain under [The Unlicense](LICENSE). Fonts, brand icons and trademarks remain under their owners’ terms.
