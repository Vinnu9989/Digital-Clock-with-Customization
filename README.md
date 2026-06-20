# Digital Clock with Customization

A real-time digital clock web app with customizable display options.

## Features

- Displays the current time, updating in real time
- Customization options (e.g. 12-hour/24-hour format, theme/styling — adjust based on what `script.js` actually exposes)
- Responsive layout

## Tech Stack

- HTML5
- CSS3
- JavaScript (`Date` object, `setInterval` for real-time updates, DOM manipulation)

## Project Structure

```
index.html    # page markup and structure
style.css     # styling and theme rules
script.js     # clock logic — reads system time, updates DOM, handles customization controls
```

## How It Works

`script.js` uses `setInterval()` to repeatedly read the current time via JavaScript's `Date` object and update the displayed time in the DOM, creating a live-updating clock. Customization controls (if present) adjust display settings such as format or styling on the fly.

## Setup & Run

This is a static front-end project with no build step.

1. Clone the repo:
   ```bash
   git clone https://github.com/Vinnu9989/Digital-Clock-with-Customization.git
   ```
2. Open `index.html` directly in a browser, or serve it locally:
   ```bash
   npx serve .
   ```

## Notes

This is a small front-end project focused on JavaScript's `Date`/timer APIs and dynamic DOM updates.
