# openclaw-steel-browser

An [OpenClaw](https://openclaw.ai) skill for controlling [Steel](https://steel.dev) cloud Playwright browser sessions.

## Features

- Start and connect to Steel browser sessions
- Navigation: go to URLs, get current URL
- Interaction: click, hover, type, press keys, scroll, select
- Content: get page HTML content
- JavaScript: evaluate arbitrary JS in page context
- Utilities: screenshot, wait for elements, release session

## Installation

```bash
clawhub install steel-browser
```

## Requirements

- `STEEL_API_KEY` environment variable set
- Python 3 with `steel-sdk` and `playwright` packages

## Usage

```bash
# Start a new browser session
bash scripts/start_session.sh

# Navigate to a URL
bash scripts/navigate.sh "https://example.com"

# Take a screenshot
bash scripts/screenshot.sh

# Click an element
bash scripts/click.sh "button[type=submit]"

# Type text into an element
bash scripts/type.sh "input[name=email]" "hello@example.com"

# Release session when done
bash scripts/release_session.sh
```

## Session State

Session ID is persisted in `~/.steel_state` so all scripts can reconnect without passing IDs manually.

## License

MIT
