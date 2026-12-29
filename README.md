<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference) and (max-width: 620px), (prefers-reduced-motion: no-preference) and (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiapixel/main/assets/knot-mobile.webp">
    <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiapixel/main/assets/knot.webp">
    <source media="(max-width: 620px), (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiapixel/main/assets/knot-mobile-still.webp">
    <img width="100%" src="./assets/knot-still.webp" alt="Goetia Pixel by Dev.Goetia">
  </picture>
</p>

<p align="center">
  <strong>Give the product name room. Keep its price easy to find.</strong><br>
  Compare two card sizes and measure when a shopper can actually use the page.
</p>

<p align="center">
  <a href="#install"><img width="124" src="./assets/install.png" alt="Install Goetia Pixel"></a>
  <a href="./SKILL.md"><img width="124" src="./assets/read.png" alt="Read skill instructions"></a>
</p>

## One watch, two layouts

[![Goetia watch shown as a large featured card and a smaller catalog card with the same price type size](assets/cards.webp)](cards.html)

Open [cards.html](cards.html) from a local copy to switch between US and Kuwaiti examples in English and Arabic. Both cards use the same 14px regular price. The name changes from 28px to 17px at the default text size. Adjust these starting values to the typeface, available space and accessibility needs.

The watch is an AI-generated illustration. The example prices are independent fixtures. The preview uses locally installed Thmanyah Sans when available and includes no font files.

## Performance

Use the [31 checks](references/performance.md) to trace a slow interaction from the visible card through data loading. Start with an actual delay, change one cause and repeat the measurement. For instance, compare how quickly a visitor can choose an available product on a first visit and on a return visit.

## Install

Run the command for your assistant once. Open a new session in your project and try the example.

### Codex

```sh
git clone https://github.com/GoetiaWW/goetiapixel.git "$HOME/.agents/skills/goetiapixel"
```

```text
$goetiapixel Compare the featured and compact cards in Arabic and English.
Show me both layouts before editing.
```

### Claude Code

```sh
git clone https://github.com/GoetiaWW/goetiapixel.git "$HOME/.claude/skills/goetiapixel"
```

```text
/goetiapixel Review the time from search to the first usable result.
Report the highest-impact issue without changing the site.
```

## References

The visual starting point comes from [Metic Studio's product-card comparison](https://www.instagram.com/reel/DhfHtEwPW9Z/). The performance guide adapts 29 grouped suggestions from [Castilho's caption](https://www.instagram.com/reel/DhTP82rMCHx/) and adds two Goetia regression checks.

<p align="center"><img src="./assets/thread.png" width="460" alt=""></p>

<p align="center">
  <a href="https://github.com/GoetiaWW/goetialist">Goetia&nbsp;List</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiamode">GoetiaMode</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiasec">GoetiaSec</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiaspeed">GoetiaSpeed</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-preflight">Goetia&nbsp;Preflight</a><br>
  <a href="https://github.com/GoetiaWW/goetiaui">GoetiaUI</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-ux">Goetia&nbsp;UX</a> &nbsp; &nbsp;
  <strong>Goetia&nbsp;Pixel</strong> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapill">Goetia&nbsp;Pill</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiacut">GoetiaCut</a>
</p>
