# Sai Santosh Adapa: Profile Card
Live: https://santoshadapa-profile-card.vercel.app/
Source: https://github.com/SantoshAdapa/profile-card

A responsive profile card page for Sai Santosh Adapa, built as one `index.html` with CSS and JavaScript included and no dependencies.

## Try it

- Type `help` in the hero terminal and click a command name.
- Type `pro` and press Tab to complete `projects`.
- Enter `theme: light`, then `theme: dark`, to switch themes.
- Move a mouse pointer over the hero name or tap it on a touch screen.
- Enter `stats` to print a one-second frame-rate sample and viewport/grid dimensions.
- Use `clear` or Escape to dismiss terminal output; press Save contact to download a vCard.

## Features

### Hero

- The canvas draws a character grid in the shape of SANTOSH; below 600px it uses two rows, SANT and OSH.
- Grid cells use characters from `01<>/{}[]#*+=SANTOSH`; lit cells use the accent colour and field cells use dim text colour.
- Mouse pointer motion pulls nearby lit cells and drifts the word; cells within 70px use the text colour.
- Touch input creates a temporary highlight that fades after the touch ends; `touch-action: pan-y` keeps vertical scrolling available.
- Lit characters scramble during animation; the scan row advances about every 2.6 seconds.
- An idle glitch scrambles a random circle about every 2 to 4 seconds for 300ms.
- The canvas redraws at about 60fps with a mouse pointer and 30fps otherwise; it pauses when the page is hidden or the hero is offscreen.
- Resize is debounced by 100ms; the mask rebuilds on resize and when fonts finish loading, with device-pixel-ratio scaling.
- After 30 mouse frames over 18ms, the local pointer pull is disabled for the current page load.
- If hero initialization fails, a plain SANTOSH text fallback is shown.
- Reduced-motion preference makes the canvas static and shows boot lines immediately; it also disables the boot cursor blink and CSS transitions.

### Terminal

- The boot lines type once at about 28ms per character, with about 260ms between lines; the prompt appears after the last line.
- The hint disappears on the first Enter press; the prompt is not focused automatically.
- The input has a 60-character limit, disables spellcheck and autocomplete, and clicking the boot area focuses it.
- Enter echoes a command and replaces the previous output; the output panel is anchored over the canvas, at most 720px wide and 48% of canvas height, and scrolls internally.
- Escape hides the output and blurs the input; on screens 600px wide or narrower, tapping outside the prompt and output also dismisses them while active.
- ArrowUp and ArrowDown traverse the last 20 raw commands; Up stops at the oldest and Down returns to an empty prompt.
- Tab completes a unique command prefix; `th` becomes `theme: ` and `theme: l`, `theme: d`, or `theme: t` completes a theme choice.
- Unknown commands print an error; names within edit distance 2 get a clickable suggestion.
- Help command names are buttons that run the command and return focus to the input.
- No `/` keyboard shortcut is registered.
- Command output is built with DOM methods and `textContent`; there is no `innerHTML`, `eval`, or `Function` constructor.

### Theme

- The initial theme follows `prefers-color-scheme`; the selected theme is stored in localStorage under `profile-theme` inside try/catch.
- The round 48px toggle shows a sun in dark mode and a filled crescent in light mode.
- When supported, switching uses a circular View Transition reveal from the toggle; otherwise it switches immediately.
- Reduced motion skips the reveal animation.

### Pages and layout

- The fixed top bar contains the name and theme toggle; the hero, Work, and Contact sections use CSS scroll snapping.
- Sections are at least 100svh; at viewport heights under 620px snapping changes from mandatory to proximity.
- Layout sizes use `clamp()`; body clips horizontal overflow.
- Work has three static GitHub links with descriptions from script constants; a blank description would be removed.
- Work links shift right 8px and turn accent-coloured on hover or keyboard focus.
- The page footer displays “India”.
- The CSS has a `body::before` rule but no texture image or background, so no visible grain is currently defined.

### Contact

- Email links to `mailto:ssadapa5@gmail.com` in a new tab.
- GitHub, LinkedIn, Portfolio, and Source open in new tabs with `rel="noopener noreferrer"`.
- Contact rows shift right 8px and turn accent-coloured on hover or focus; rows have a 44px minimum height.
- Save contact downloads `sai-santosh-adapa.vcf` with the name, role, and email only; it omits a phone number.
- The vCard is built from a Blob and its object URL is revoked after one second.

### Accessibility and details

- A visually hidden h1 names Sai Santosh Adapa and the Software Engineer role.
- The hero canvas and contact SVG icons are hidden from assistive technology; the terminal input has an accessible label and its output uses `role="log"` with polite live announcements.
- Visible focus rings are provided; terminal command buttons are at least 44px tall and Save contact is at least 48px tall.
- India local time uses `Intl.DateTimeFormat` for `Asia/Kolkata` and updates every 60 seconds.
- The page includes a title, description, viewport, color-scheme, light/dark theme-color, Open Graph title/description/type/image, Twitter summary-large-image card, and inline SVG favicon.
- Open Graph image points to `preview.png`.

## Terminal commands

| Command and argument forms | Printed output |
| --- | --- |
| `help` | `> help`, then buttons `help - list available commands`; `whoami - show profile name and role`; `skills - list skills`; `projects - show project links`; `contact - show contact links`; `theme: light - set light theme`; `theme: dark - set dark theme`; `theme: toggle - toggle theme`; `stats - measure frame rate and grid`; `hire - show hiring contact`; `clear - hide terminal output`. |
| `whoami` | `> whoami`; `Sai Santosh Adapa, Software Engineer.` |
| `skills` | `> skills`; `React, Python, REST APIs` |
| `projects` | `> projects`; links `developer-portfolio-optimizer`, `Real-Time-Object-Detection-System`, `hackerrank-orchestrate-dec26`; each has its configured non-empty description below it. |
| `contact` | `> contact`; `Email: mailto:ssadapa5@gmail.com`; `GitHub: https://github.com/SantoshAdapa`; `LinkedIn: https://www.linkedin.com/in/santoshadapa`; `Portfolio: https://santoshadapa-portfolio.vercel.app/`; `Source: https://github.com/SantoshAdapa/profile-card`. Each address is a link. |
| `theme`, `theme:` | Prints `theme: dark` or `theme: light` for the current theme. |
| `theme light`, `theme:light`, `theme: light` (also uppercase and extra spaces) | Echoes canonical `> theme: light`, then prints `theme: light`. |
| `theme dark`, `theme:dark`, `theme: dark` (also uppercase and extra spaces) | Echoes canonical `> theme: dark`, then prints `theme: dark`. |
| `theme toggle`, `theme:toggle`, `theme: toggle` | Echoes canonical `> theme: toggle`, switches theme, then prints the selected theme. |
| `theme` with another argument, such as `theme: blue` | Prints `usage: theme: light | dark | toggle`. |
| `stats` | `> stats`; `fps: N (limited by display refresh rate)`; `viewport: W x H`; `grid: C x R`. The grid report uses 8x12 mobile or 9x14 desktop divisors. |
| `hire` | `> hire`; `Request received. Email me:` followed by a link to `ssadapa5@gmail.com`. |
| `clear` | Hides and clears the output panel; no output remains visible. |
| Any other command | `> command`; `command not found: command`; if within edit distance 2, also `did you mean:` and a clickable command button. |

## How to open

Open `index.html` in a browser. No build step is required.

## How it was checked

The script passes `node --check`. Layouts, both themes, keyboard use, and mouse and touch behaviour were checked manually in browser developer tools at phone, tablet and desktop widths. There are no automated browser tests.

## Design decisions

- One file and no dependencies.
- CSS scroll snapping instead of JavaScript scroll handling.
- The terminal avoids `innerHTML` and `eval`.
- `touch-action: pan-y` preserves vertical scrolling over the hero canvas.
- Reduced-motion users get a static canvas and immediate boot lines.

Built with OpenAI Codex.
