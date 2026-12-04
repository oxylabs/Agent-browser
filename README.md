[![Agent Browser](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/159-agent-browser.png)](https://oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=agent-browser&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=agent-browser&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=agent-browser&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=agent-browser&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>


# Agent Browser

- [What is Agent Browser?](#what-is-agent-browser)
- [Key Strengths](#key-strengths)
- [Supported Libraries and Frameworks](#supported-libraries-and-frameworks)
- [Agent Skills, MCP and AI Agent Frameworks](#agent-skills-mcp-and-ai-agent-frameworks)
  - [Agent Skills](#agent-skills)
  - [MCP Server](#mcp-server)
  - [Skills or MCP?](#skills-or-mcp)
  - [Stagehand (v3)](#stagehand-v3)
  - [browser-use](#browser-use)
- [Key Features](#key-features)
  - [Page Handler (CAPTCHA Handling)](#page-handler-captcha-handling)
  - [Challenges After Page Load](#challenges-after-page-load)
  - [Geolocation Targeting](#geolocation-targeting)
  - [Platform](#platform)
  - [Persistent Sessions and Profiles](#persistent-sessions-and-profiles)
  - [Session Inspection and Recording](#session-inspection-and-recording)
- [How Does Agent Browser Work?](#how-does-agent-browser-work)
  - [Connection Details](#connection-details)
- [How to Optimize Agent Browser Traffic](#how-to-optimize-agent-browser-traffic)
- [Agent Browser vs. Web Scraper API vs. Web Unblocker](#agent-browser-vs-web-api-vs-web-unblocker)
  - [When to Choose Each](#when-to-choose-each)
- [Common Use Cases](#common-use-cases)
- [Restricted Targets and Responsible Use](#restricted-targets-and-responsible-use)
- [Fair Usage Policy](#fair-usage-policy)
- [Learn More](#learn-more)
- [Contact Us](#contact-us)

Welcome to the official repository overview for Oxylabs' [Agent Browser](https://oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877). This guide provides a technical overview of how Agent Browser works, its key features, how to connect it to AI agents through Agent Skills, MCP, Stagehand and browser-use, some common use cases, and how to use it to optimize your web data infrastructure.

## What is Agent Browser?

Agent Browser is a managed cloud browser from Oxylabs that lets you run and control remote Chromium sessions without the complexity of managing them locally or on your own infrastructure. It gives you a production-ready environment for browser automation, testing, AI agents, and web scraping, without browser setup, resource constraints, or proxy management.

Unlike a self-managed Puppeteer or Playwright setup, Agent Browser runs on Oxylabs' dedicated remote servers with built-in adaptive security, integrated residential proxies, and CAPTCHA handling through Page Handler. Each session uses a residential exit IP and with additional parameters you can keep the same IP for longer sessions and across connections (see Geolocation Targeting).

## Key Strengths

- **Long-lived sessions** – persistent sessions keep a live remote browser for up to 24 hours. With `keep_alive=true`, the browser stays up for 10 minutes after you disconnect, so you can reconnect to the same session and tabs.
- **Saved profiles** – save up to 5 persistent profiles by default (cookies and `localStorage`), and restore them in a brand-new session to stay logged in without re-authenticating. Higher limits are available on request.
- **City and state targeting** – route sessions through a specific country, US state, or city using `cc`, `state` and `city`. City-level targeting is best-effort and falls back to the country when no exact match is available.
- **Page Handler** – identifies each page, completes supported access challenges. It is turned off by default, and tells your script when the page is ready.
- **Integrated residential proxies** – every session routes through Oxylabs' residential proxy network.
- **Built for AI agents** – works with Stagehand and browser-use over CDP, and ships with official Agent Skills and an MCP server.
- **Visibility** – live session inspection and video session recording through the dashboard.

## Supported Libraries and Frameworks

Agent Browser runs on Chromium and is available at a single endpoint, `hb.oxylabs.io`. It works with any library that supports the Chrome DevTools Protocol (CDP), including:

- [Playwright](https://playwright.dev/) (Python and Node.js)
- [Puppeteer](https://pptr.dev/) (Node.js)
- AI agent frameworks such as Stagehand and browser-use (see below)
- Other CDP-compatible automation frameworks

Quick start (Python, Playwright):

```python
import os
from playwright.sync_api import sync_playwright

username = os.environ["OXYLABS_USERNAME"]  # include your account suffix, e.g. user_ab12
password = os.environ["OXYLABS_PASSWORD"]
browser_url = f"wss://{username}:{password}@hb.oxylabs.io?cc=US"

with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp(browser_url)
    page = browser.new_page()
    page.goto("https://ip.oxylabs.io/location")
    print(page.title())
    browser.close()
```

For more information, check out how to use Oxylabs Agent Browser for [Playwright web scraping](https://github.com/oxylabs/playwright-web-scraping) and [Puppeteer web scraping](https://github.com/oxylabs/puppeteer-tutorial).

## Agent Skills, MCP and AI Agent Frameworks

There are four ways to put Agent Browser behind an AI agent. Pick the one that matches how your agent works:

| You want to… | Use |
| --- | --- |
| Have your AI coding assistant write correct Agent Browser code | Agent Skills |
| Let an MCP-compatible assistant drive a remote browser directly | MCP server |
| Build a TypeScript agent that acts on pages in natural language | Stagehand (v3) |
| Build a Python agent that completes tasks in a browser | browser-use |

### Agent Skills

Oxylabs Agent Skills teach AI coding assistants (Claude Code, Cursor and others) how to write accurate connection strings, parameters and automation code for Agent Browser, without parameter hallucinations. The `agent-browser` skill covers controlling remote browsers over CDP, configuring Platform, and managing Playwright or Puppeteer automation.

Skills live in the [oxylabs/agent-skills](https://github.com/oxylabs/agent-skills) repository, together with skills for Proxies, Web Unblocker, Video Data and Web Scraper API.

Claude Code (plugin marketplace):

```bash
/plugin marketplace add oxylabs/agent-skills
/plugin install oxylabs@oxylabs-agent-skills
```

Other agents:

```bash
npx skills add https://github.com/oxylabs/agent-skills.git
```

Add your Agent Browser credentials as environment variables (for example in a `.env` file): `OXY_AB_USERNAME` and `OXY_AB_PASSWORD`. Then ask your assistant to run a small task to verify the setup, for example: "Write and run a Playwright script in TypeScript that connects to Oxylabs Agent Browser with US geolocation, navigates to https://ip.oxylabs.io/location, and prints the title and IP."

Read more in the [Agent Skills documentation](https://developers.oxylabs.io/ai-workflows/agent-skills?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877).

### MCP Server

The Agent Browser MCP server gives MCP-compatible assistants such as Claude Desktop, Claude Code and Cursor a remote browser they can drive: open sessions, navigate, click, fill forms, take screenshots and read page content, through Oxylabs' residential proxy network.

Source, installation and configuration: [oxylabs/oxylabs-ab-mcp](https://github.com/oxylabs/oxylabs-ab-mcp) (server name `ab-mcp`). It requires Node.js 20 or newer and your Agent Browser username and password from the [dashboard](https://hb.oxylabs.io/dashboard).

Main tools:

| Tools | What they do |
| --- | --- |
| `hb_connect`, `hb_disconnect`, `hb_session_info` | Open, close and inspect sessions. `hb_connect` accepts Agent Browser parameters such as `cc`, `platform`, `session_name`, `profile_name`, `record` and `page_handler`, and returns a session label so you can run several sessions in parallel. |
| `hb_page_status`, `hb_page_handle`, `hb_classify_page` | Work with Page Handler: read page status, handle a challenge that appeared after page load (requires `page_handler=true`), classify the current page. |
| `hb_sessions_list`, `hb_session_stop` | List and stop live sessions on your account. |
| `hb_recordings_list`, `hb_recording_url`, `hb_recording_delete` | Manage session recordings. |
| `hb_profiles_list`, `hb_profile_delete` | Manage persistent profiles. |
| `browser_navigate`, `browser_snapshot`, `browser_click`, `browser_type`, `browser_fill_form`, `browser_take_screenshot`, `browser_close` and more | Drive the page: open URLs, read content, click, type, fill forms, capture screenshots, manage tabs, upload files, export PDFs. |

Sessions opened through the MCP server last up to 1 hour and count toward your concurrent session limit until closed.

Migrating from `oxylabs-hb-mcp`? The earlier Playwright MCP-based setup in `oxylabs/oxylabs-hb-mcp` has been replaced by the Agent Browser MCP server above.

Read more in the [MCP documentation](https://developers.oxylabs.io/ai-workflows/mcp?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877).

### Skills or MCP?

They solve different halves of the problem and work well together:

| | Agent Skills | MCP server |
| --- | --- | --- |
| Gives the agent | Knowledge – how to write correct Agent Browser code | Typed tools it can call directly to drive a remote browser |
| Needs a running process | No | Yes |
| Works in | Agents that load skill directories | Any MCP client |

### Stagehand (v3)

[Stagehand](https://github.com/browserbase/stagehand) is an SDK for AI-driven browser automation (`act`, `observe`, `extract`). Agent Browser exposes a standard CDP endpoint, so Stagehand connects with no extra adapter.

Version note: this example uses the Stagehand v3 line, which drives the browser over CDP from your machine. Install it with `@3` so you don't pull in v4. Stagehand v4 runs its engine as an extension inside the browser, and a remote browser can't load that extension from your machine, so v4 is not covered here.

```bash
npm install @browserbasehq/stagehand@3 zod
```

```typescript
import { Stagehand } from "@browserbasehq/stagehand";

const username = process.env.OXYLABS_USERNAME!;
const password = process.env.OXYLABS_PASSWORD!;
const cdpUrl = `wss://${username}:${password}@hb.oxylabs.io?cc=US`;

async function main() {
  const stagehand = new Stagehand({
    env: "LOCAL",
    localBrowserLaunchOptions: { cdpUrl },
    model: "anthropic/claude-sonnet-5-5", // requires ANTHROPIC_API_KEY
  });
  await stagehand.init();
  const page = stagehand.context.pages()[0];

  // Get the session ID and print the live view link
  const { result } = await page.sendCDP<{ result: { value: string } }>(
    "Runtime.callFunctionOn",
    {
      functionDeclaration: "function () {}",
      arguments: [{}, {}, {}, { value: "__session_id" }],
    }
  );
  console.log(`Live view: https://hb.oxylabs.io/novnc/?id=${result.value}`);

  await page.goto("https://news.ycombinator.com");
  await stagehand.act("Click on the #1 ranked story link");

  await stagehand.close();
}

main().catch(console.error);
```

### browser-use

[browser-use](https://github.com/browser-use/browser-use) is a Python library that lets an LLM complete tasks in a browser. To use Agent Browser, pass your connection URL as `cdp_url`.

Version note: browser-use 1.0 changed its API. `Browser()` now defaults to a Browser Use Cloud browser, so you must set `cdp_url` explicitly to use Agent Browser. LangChain chat models are not supported; use the built-in `ChatAnthropic`, `ChatOpenAI` or `ChatGoogle`. The browser-use project recommends pinning an exact version. Agent Browser expects credentials in the URL, so don't use browser-use's `headers` option for authentication. If you need the 0.x API, pin `browser-use<1`.

```bash
pip install "browser-use==1.0.8"
```

```python
import os
from browser_use import Agent, Browser, ChatAnthropic  # requires ANTHROPIC_API_KEY

username = os.environ["OXYLABS_USERNAME"]
password = os.environ["OXYLABS_PASSWORD"]
cdp_url = f"wss://{username}:{password}@hb.oxylabs.io?cc=US"

browser = Browser(cdp_url=cdp_url)
agent = Agent(
    "Find the number 1 post on Show HN",
    llm=ChatAnthropic("claude-sonnet-5-5"),  # pass your own model; the default needs a Browser Use key
    browser=browser,
)
print(agent.run_sync().final_result())
```

To watch a live session, open it from the dashboard at [hb.oxylabs.io/dashboard](https://hb.oxylabs.io/dashboard).

**Tips for both frameworks**

- Agents that take a screenshot after every action send a lot of data. Use generous timeouts.
- Close the browser when you finish so the session is freed and stops counting toward your concurrent session limit.
- Both frameworks release often. Pin exact versions in production.

See the [CDP Integration documentation](https://developers.oxylabs.io/products/agent-browser/cdp-integration?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877) for the full examples.

## Key Features

Agent Browser comes packed with features designed to simplify large-scale web scraping and browser automation. Features are enabled by adding query parameters to your WebSocket connection URL and chaining them with `&`:

```
wss://USER:PASS@hb.oxylabs.io?cc=US&page_handler=true
```

### Page Handler (CAPTCHA Handling)

Page Handler identifies every page the browser loads, completes the supported access challenges it finds (including CAPTCHAs), and reports the page state to your script as a `window` message. Enable it with the `page_handler` parameter:

```
wss://USER:PASS@hb.oxylabs.io?cc=US&page_handler=true
```

Things to know:

- **Off by default.** Pass `page_handler=true` on every connection, and keep it identical for all connections to the same target, including every run that shares a persistent profile or a sticky proxy session.
- **Account access required.** Accounts without the feature enabled receive `400 page handler is not enabled for this account`. Contact Oxylabs support to enable it.
- **It adds time to page loads,** so enable it only for targets that show challenges.
- **Results depend on the target.** Outcomes vary with the site's configuration, enforcement level and the reputation of the session's residential IP.

With Page Handler enabled, the browser sends a status message for every page:

```javascript
{ source: "oxylabs-runtime", type: "oxylabs-page-status", status: "open" }
```

| Status | Description |
| --- | --- |
| `identifying` | The page is being checked. |
| `closed` | A challenge was found and is being handled. The page is not usable yet. |
| `open` | The page is ready to use. |
| `failed` | The challenge could not be completed. The message includes an `error` field. |

`identifying` and `closed` are temporary, so wait for `open` or `failed`. A page without a challenge reports `open` about 8 seconds after loading, and handling a challenge typically takes 30–45 seconds. If the status is `failed`, close the session and retry with a new connection.

Browser console output is not delivered to CDP clients, so listen for the message with a script that is added before the page loads:

```python
status_listener = """
window.addEventListener("message", (e) => {
  const d = e.data;
  if (d?.source === "oxylabs-runtime" && d.type === "oxylabs-page-status") {
    window.__pageStatus = d.status;
  }
});
"""

context = browser.contexts[0] if browser.contexts else browser.new_context()
context.add_init_script(status_listener)  # add before opening the page
page = context.new_page()
page.goto("https://example.com")

# Wait until the page is ready ("open") or the handler gives up ("failed")
page.wait_for_function("['open', 'failed'].includes(window.__pageStatus)", timeout=90000)
```

Using the legacy `solve_captcha` parameter? It is being phased out in favor of `page_handler`, and its event names differ. See the [CAPTCHA Handling page](https://developers.oxylabs.io/products/agent-browser/captcha-handling?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877) for the legacy reference and the [Page Handler page](https://developers.oxylabs.io/products/agent-browser/page-handler?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877) for the current approach.

### Challenges After Page Load

Page Handler deals with challenges that are present when a page loads. A challenge that appears later, for example after a click or a form submission, is not handled automatically. To handle it, send an `oxylabs-page-handle` message to the page. The browser checks the page again, handles any challenge it finds, and reports the status as before. If you use the MCP server, the `hb_page_handle` tool does this for you.

For details on supported challenge types, contact Oxylabs support or your Dedicated Account Manager.

### Geolocation Targeting

You can specify a geographic location for your session by adding parameters to your connection URL. This is essential for scraping location-specific content, verifying geo-targeted ads, or accessing region-locked pages.

- `cc` – selects the country using a 2-letter ISO country code (e.g., `US`, `DE`, `FR`). If no country is specified, the system auto-assigns one based on availability.
- `state` – selects a US state in lowercase (e.g., `texas`, `ohio`). US only. If both `state` and `cc` are specified, `state` takes priority and `cc` is ignored.
- `city` – selects a city in lowercase, with `_` for spaces (e.g., `berlin`, `los_angeles`, `new_york`). Requires `cc` or `state`. City targeting is best-effort: if no proxy is available in the exact city, the session falls back to the country.

```
# Houston, Texas
wss://USER:PASS@hb.oxylabs.io?state=texas&city=houston
```

**Residential IP behavior.** By default, each browser connection gets its own residential exit IP, and that IP stays the same for the life of the session. To keep the same exit IP across several connections, pin it with `proxy_resi_ses_id` (3–36 alphanumeric characters) and `proxy_resi_ses_time` (1–1440 minutes, so up to 24 hours). Pass identical values in every connection URL:

```
# Pin a US IP for 60 minutes
wss://USER:PASS@hb.oxylabs.io?cc=US&proxy_resi_ses_id=unique_job_id_101&proxy_resi_ses_time=60
```

To learn more about Agent Browser's geolocation targeting, check out our [documentation](https://developers.oxylabs.io/products/agent-browser/geolocation-and-proxy-selection?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877).

### Platform

Agent Browser can present a specific platform using the `platform` parameter. This is useful for scraping platform-specific content and layouts. Available values:

| Value | Description |
| --- | --- |
| `macos` | Presents a macOS platform. |
| `windows` | Presents a Windows platform. |
| `linux` | Presents a Linux platform. |
| `ios` | Presents an iOS (mobile) platform. |
| `android` | Presents an Android (mobile) platform. |

Usage example:

```
# Connect as macOS, with a German residential IP.
wss://USER:PASS@hb.oxylabs.io?platform=macos&cc=DE
```

### Persistent Sessions and Profiles

Persistent sessions keep a live remote browser running in the cloud, even when your script disconnects. Add a `session_name` to your connection URL (3–36 letters, digits or hyphens):

```
wss://USER:PASS@hb.oxylabs.io?session_name=checkout-flow-test&keep_alive=true
```

- A named session persists for up to 24 hours or until stopped.
- With `keep_alive=true`, the session stays up for up to 10 minutes after you disconnect. Reconnect with the same `session_name` to reattach to the same session and its tabs. After 10 minutes without a connection, the session expires.
- Use one connection per `session_name`. The default limit is 5 concurrent persistent sessions.

Persistent profiles save cookies and `localStorage` under a named profile (`profile_name`) and restore them in a new session. Profiles are kept for 14 days from last use, and the default limit is 5 saved profiles. Use `profile_save=true` to force a save. For sites with strict session checks, pair a profile with a pinned residential IP (`proxy_resi_ses_id` and `proxy_resi_ses_time`) so your cookies are restored from the same exit IP:

```
wss://USER:PASS@hb.oxylabs.io?profile_name=my_user_profile&proxy_resi_ses_id=ip_session_abc&proxy_resi_ses_time=120
```

Manage and delete saved profiles in the dashboard at [hb.oxylabs.io/dashboard](https://hb.oxylabs.io/dashboard). To raise the limits, contact Oxylabs support. Read more in [Persistent Sessions & Profiles](https://developers.oxylabs.io/products/agent-browser/persistent-sessions-and-profiles?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877).

### Session Inspection and Recording

Session Inspection uses VNC (Virtual Network Computing) to give you real-time visual access to your automation sessions. The easiest way to use it is the dashboard at [hb.oxylabs.io/dashboard](https://hb.oxylabs.io/dashboard). Session Recording (`record=true`, optionally with `record_name`) saves a video of the session. By default, every account can store up to 10 recordings.

When to use them:

- Diagnose complex issues that aren't evident from logs or error messages.
- Understand page rendering exactly as the browser sees it.
- Verify proper execution of your automation workflows.
- Troubleshoot unexpected behavior in real time.

For more information, check out our [documentation](https://developers.oxylabs.io/products/agent-browser/session-inspection-and-recording?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877).

Some other features of Agent Browser include:

- **Integrated residential proxies** – every session routes through Oxylabs' residential proxy network, eliminating the need for separate proxy management.
- **Agent Skills and MCP** – connect AI coding assistants and MCP clients such as Claude Desktop or Cursor to Agent Browser. See above.
- **Traffic optimization** – Restrict unnecessary resources (images, stylesheets, fonts) to reduce bandwidth and speed up scraping.

## How Does Agent Browser Work?

Agent Browser operates through a secure WebSocket (WSS) connection. Your automation script connects to Oxylabs' remote browser infrastructure using a standard WebSocket endpoint, just as you would connect to a local browser instance. The key difference is that the browser runs on Oxylabs' dedicated servers with residential proxies, adaptive security, and Page Handler integrated at the infrastructure level.

The workflow is straightforward:

- **Connect** – your script establishes a WebSocket connection to Oxylabs' endpoint using your credentials.
- **Automate** – use Playwright, Puppeteer, Stagehand, browser-use, or any CDP-compatible library to control the browser exactly as you would a local instance.
- **Collect** – extract HTML, take screenshots, capture network logs, or retrieve any data your automation script produces.
- **Disconnect** – close the browser session when done. Billing is based on traffic (GB) used.

### Connection Details

| Field | Value |
| --- | --- |
| Protocol | `wss://` (WebSocket Secure) |
| Endpoint (Chromium) | `hb.oxylabs.io` |
| Authentication | Credentials in the URL: `wss://USERNAME:PASSWORD@hb.oxylabs.io`. The username must include your account suffix token (e.g., `user_ab12`). Building custom `Authorization` headers is not recommended. |
| Transport | CDP – `chromium.connectOverCDP` (Playwright) or `puppeteer.connect` (Puppeteer) |
| Dashboard and live view | `hb.oxylabs.io/dashboard` and `hb.oxylabs.io/novnc` |
| Rate limits | 100 concurrent sessions and 10 new sessions per second |

There is a single endpoint for all regions. To get an IP in a specific country, use `cc` rather than a separate hostname. If your code still uses `ubc.oxylabs.io` or another older hostname, switch it to `hb.oxylabs.io`.

Contact Oxylabs support to request higher limits.

**Error codes**

If a connection is rejected, a session closes unexpectedly, or a page request fails, see [Response Codes](https://developers.oxylabs.io/products/agent-browser/response-codes?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877) for the cause and the fix.

## How to Optimize Agent Browser Traffic

Since Agent Browser is billed based on traffic (GB), optimizing bandwidth usage directly reduces costs. Automation scripts often download unnecessary resources like images, stylesheets, fonts, and media files that you don't need for data extraction. The most effective optimization is intercepting network requests and skipping non-essential resource types before they download.

Additional optimization tips:

- Skip loading third-party tracking scripts and analytics that don't contribute to your data extraction.
- Keep sessions short – connect, scrape, disconnect. Idle sessions still consume resources, and a session you forget to close counts against your 100 concurrent sessions.
- Wrap `connectOverCDP` in a retry with exponential backoff, since the 10-sessions-per-second limit can cause transient connection failures.
- Reuse a session for repeated work on the same domain instead of opening many separate connections. A challenge completed in a session is remembered for that domain.
- Combine geolocation targeting with resource filtering for maximum efficiency.

**Important:** if you use Page Handler, do not abort stylesheets, images, media or fonts for the target. Interrupting them can keep a challenge widget from loading.

## Agent Browser vs. Web API vs. Web Unblocker

Oxylabs offers three distinct scraping products, each designed for different use cases. Choosing the right one depends on the level of control you need and the complexity of your target websites.

| Feature | Web API (`/scrape`) | Web Unblocker | Agent Browser |
| --- | --- | --- | --- |
| Main purpose | Fetch a page by URL and get clean content back through one REST API | Access and retrieve raw web content while managing access challenges | Full browser automation; interaction for the toughest targets |
| Request input | URL (with optional output format, location and JavaScript rendering) | URL (with optional headers and parameters) | Automation script (Puppeteer/Playwright commands) or an AI agent |
| Output | Markdown, HTML, JSON (AI-extracted fields), or screenshot | Full HTML | HTML, screenshots, network logs, any script-extracted data |
| JavaScript rendering | Yes (with `run_js=true`) | Yes | Yes (native – runs JS as a real browser) |
| Ease of use | Easiest – one REST call with an API key, focus on results | Intermediate – you parse/handle HTML yourself | Advanced – you write full automation scripts, or let an agent drive |
| CAPTCHA handling | Automatic | Automatic | Page Handler (opt-in) with support for challenges after page load |
| Billing | Account credits per request | Per successful request traffic | Per traffic (GB) used |

### When to Choose Each

- **[Web API](https://github.com/oxylabs/web-api)** – you want clean page content (Markdown, HTML or JSON) from a single REST call. Best for AI agents and data pipelines that don't need to interact with the page.
- **[Web Unblocker](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877)** – you have an existing scraping pipeline and need a drop-in proxy replacement that manages access automatically.
- **[Agent Browser](https://oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877)** – you need full browser control for JavaScript-heavy sites, complex interactions, AI-driven automation, or when you need to interact with dynamic page elements (clicks, form fills, scrolling).

## Common Use Cases

Agent Browser is the right choice when your task requires real browser interaction rather than simple HTTP requests. Common scenarios include:

1. **JavaScript-heavy websites** – single-page applications (SPAs) and sites that load content dynamically via JavaScript require a real browser engine to render properly.
2. **Complex user interactions** – scraping workflows that involve clicking buttons, filling forms, navigating multi-step processes, or handling infinite scroll.
3. **Pages with CAPTCHAs** – targets that present CAPTCHAs on load or during interaction, handled through Page Handler.
4. **AI-driven web automation** – connecting AI agents through the MCP server, Stagehand, or browser-use to perform web navigation and data retrieval tasks autonomously.
5. **Ad verification and brand safety** – monitoring how ads render across different geolocations and platforms, verifying placement and content.
6. **Visual regression testing** – taking screenshots from different geographies and platforms to ensure consistent rendering.
7. **Competitive intelligence** – monitoring competitor pricing, product listings, and content changes on dynamic websites.
8. **Session-based workflows** – tasks that require maintaining state across multiple pages or connections (login flows, shopping carts, multi-page forms), using persistent sessions and profiles.

## Restricted Targets and Responsible Use

Some target categories are restricted by default and require a short KYC process with your Dedicated Account Manager to unlock. They include, but are not limited to: entertainment and streaming, banking and other financial institutions, government websites, gaming, ticketing, mailing, ads, and third-party IP checkers (use `https://ip.oxylabs.io` instead). Requests to restricted targets return an `Invalid target` error and should not be retried.

Success rates depend on the target, and no configuration guarantees access to every page. Use Agent Browser in line with applicable laws, the target websites' terms, and the Oxylabs terms of service. See [Restricted Targets](https://developers.oxylabs.io/products/agent-browser/restricted-targets?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877) in the documentation.

## Fair Usage Policy

To ensure service stability and consistent performance for all users, Oxylabs applies the following default limits to Agent Browser:

- **Concurrent sessions:** 100 per account.
- **Persistent sessions:** 5 concurrent persistent sessions.
- **Session launch rate:** up to 10 new sessions per second.
- **Persistent profiles:** 5 saved profiles.
- **Recordings:** up to 10 stored recordings.
- **Billing:** based on traffic (GB) consumed during your sessions.

Higher limits are available on request. To keep your usage efficient and your costs predictable, follow the traffic optimization techniques described earlier in this guide – skipping unnecessary resources alone can reduce bandwidth consumption significantly.

## FAQ

### What is an agent browser?

An agent browser (also called a browser agent or agentic browser) is software that uses an AI model to operate a web browser toward a goal: opening pages, clicking buttons, filling forms, and checking results on its own. Oxylabs Agent Browser is the remote browser in that setup. Your agent (through the MCP server, Stagehand, browser-use or your own code) decides what to do, and Agent Browser runs the Chromium session it acts in.

### Is Agent Browser safe?

Agent Browser runs every session on Oxylabs' remote servers, not on your own machine, so the agent works in a separate cloud browser instead of your local browser, files and saved passwords. A new session doesn't carry cookies or logins from earlier sessions unless you restore a saved profile, and you can delete profiles and recordings from the dashboard at any time.

Any browser agent still needs care:

- Give the agent only the logins it needs, ideally test or dedicated accounts rather than your main ones.
- Treat page content as untrusted input. Text on a page can try to steer an AI agent (prompt injection), so review actions that send data, make purchases or change account settings.
- Keep your Agent Browser credentials in environment variables, not in code or prompts.
- Watch sessions live or record them when you need to check what the agent did (see [Session Inspection and Recording](#session-inspection-and-recording)).

### What is the best agent browser?

There is no single best agent browser, because the right choice depends on what you need: a consumer AI browser you use yourself, a command-line or automation tool on your own machine, or cloud browser infrastructure that your agents run on at scale. Agent Browser is the cloud infrastructure option: managed Chromium sessions with integrated residential proxies, Page Handler, persistent sessions and profiles, and connections for Agent Skills, MCP, Stagehand and browser-use.

### Is there a browser agent?

Yes. A browser agent is software that pairs an AI model with a web browser to navigate pages, click buttons, fill out forms, and complete multi-step tasks from a natural-language goal. Unlike rigid scripts (such as basic Selenium or Playwright code) that break when a page layout changes, a browser agent inspects the live page and decides the next action dynamically. To run one on Agent Browser, see [Agent Skills, MCP and AI Agent Frameworks](#agent-skills-mcp-and-ai-agent-frameworks).

## Learn More

For detailed configuration, advanced usage, and multi-language code examples, check these official pages:

- [Get started with Agent Browser](https://oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877)
- [Agent Browser documentation](https://developers.oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877)
- [Page Handler](https://developers.oxylabs.io/products/agent-browser/page-handler?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877)
- [CDP Integration (Stagehand and browser-use)](https://developers.oxylabs.io/products/agent-browser/cdp-integration?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877)
- [Agent Skills](https://developers.oxylabs.io/ai-workflows/agent-skills?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877) and [MCP](https://developers.oxylabs.io/ai-workflows/mcp?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877)
- [Response Codes](https://developers.oxylabs.io/products/agent-browser/response-codes?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877)

## Contact Us

If you have questions or need support, reach out to us at [support@oxylabs.io](mailto:support@oxylabs.io), or through live chat, accessible via [Oxylabs Dashboard](https://dashboard.oxylabs.io/en/?utm_source=github&utm_medium=referral&utm_content=agent-browser&groupid=877). For enterprise-related inquiries, contact your dedicated account manager.
