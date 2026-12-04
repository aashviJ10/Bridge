# Bridge
# Bridge: a first step toward talking to someone

Bridge is a concept website that can help mentally disturbed or stressed children. This website is built not to fix anything, but to help children reach out. Since many children have problems and they are not comfortable in discussing it with peers, parents or teachers, this website helps and tells them how to reach out to people around them. This is because and AI assistance cannot help fix a child's problems, but only the people around the child can.
> **Notice:** Bridge is a student concept project. It is not a medical or counselling service. If you or someone you know is in danger, tell an adult right away and call your local emergency number.

## Features

- A sample conversation showing how the AI listens and then points toward a trusted adult.
- A conversation starter tool: pick who you'd talk to and what it's about, and get words to start the talk.
- Options for a parent, teacher, counsellor, older sibling, friend or no one.
- A safety box that tells kids to get an adult's help in an emergency.
- Works on desktop and mobile, in light and dark mode.

## What I changed

- **Changed the color theme.** I replaced the original blue accent colors with a lilac palette in the CSS variables, and fixed the dark mode colors separately so the theme matches in both light and dark mode.
- **Added new conversation starter options.** I added "A friend" and "No one" to the "Who feels safest to talk to?" row, and "Problems at home" to the "What's it about?" row, so more kids can find an option that fits them.
- **Fixed broken button code.** My new options first showed up as plain text because the `<button>` tags were missing or had stray `>` characters. I corrected the HTML so every option displays as a proper button.
- **Fixed the "undefined" bug.** Clicking "Problems at home" showed "undefined" because it had no matching entry in the `starters` list in the JavaScript. I added its sentence to the list and removed text that had landed in the wrong place on the page.
## Run locally

1. Download or clone this repository.
2. Open `bridge.html` in a modern browser.

## Live site

https://aashvij10.github.io/Bridge/bridge.html
