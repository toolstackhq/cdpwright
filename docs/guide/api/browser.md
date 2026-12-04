# Browser API

Use `Browser` when you want to control the Chromium lifecycle directly: launch, isolate storage, open tabs, and shut everything down in one place.

## When to use this

- You are writing a script and want explicit lifecycle control
- You need multiple isolated contexts in one browser process
- You want to listen to action or assertion events
- You want to reuse a profile or point at a specific Chromium executable

## Launch Chromium

```ts
import { chromium } from "@toolstackhq/cdpwright";

const browser = await chromium.launch({
  headless: true,
  maximize: false,
  args: process.platform === "linux" ? ["--no-sandbox", "--no-zygote", "--disable-dev-shm-usage"] : [],
});
```

Common launch options:
- `headless` defaults to `true`
- `maximize` adds `--start-maximized` and a desktop-sized window
- `args` appends extra Chromium flags
- `timeoutMs` controls browser startup timeout
- `logLevel`, `logEvents`, `logActions`, `logAssertions` control logging
- `userDataDir` reuses a profile instead of a temp directory
- `executablePath` points to an existing Chromium binary

## Connect to an existing Chromium browser

Use `chromium.connect()` with a browser-level WebSocket URL (`ws://` or `wss://`). For a local Chromium debugging port, use the `webSocketDebuggerUrl` from `/json/version`. For a hosted browser, use the full CDP URL issued by the host. For example, [Cloudbrowser’s CDP setup](https://cloudbrowser.tv/docs/connections) shows where to get that URL. Keep authenticated URLs out of source code and logs.

```ts
import { chromium } from "@toolstackhq/cdpwright";

const endpoint = process.env.CDP_WS_URL;
if (!endpoint) {
  throw new Error("Set CDP_WS_URL to the browser-level WebSocket URL.");
}

const browser = await chromium.connect(endpoint);
try {
  const tab = (await browser.pages()).find(({ url }) => url === "https://example.com/");
  if (!tab) {
    throw new Error("Open the example page in the attached browser first.");
  }

  const page = await browser.attachPage(tab.targetId);
  console.log(await page.evaluate(() => document.title));
} finally {
  await browser.disconnect();
}
```

`browser.pages()` lists the browser’s existing page targets. Pick a target by its known URL before attaching to it. `browser.disconnect()` closes your CDP connection and leaves the browser and its tabs running.

## Prefer `withBrowser()` for scripts

If you do not need manual lifecycle control, `chromium.withBrowser()` is the cleaner option:

```ts
import { chromium } from "@toolstackhq/cdpwright";

await chromium.withBrowser({ headless: true }, async (browser) => {
  const page = await browser.newPage();
  await page.goto("https://example.com", { waitUntil: "load" });
});
```

## Contexts

Use contexts when you want separate cookies, storage, or tabs inside the same browser process.

```ts
const context = await browser.newContext();
const page = await context.newPage();
```

Closing a context disposes all of its pages.

## Pages

The default browser page uses the browser's main context:

```ts
const page = await browser.newPage();
await page.goto("https://example.com");
```

Open multiple pages when you want parallel tabs under the same session.

## Events

Listen to browser events when you want lightweight telemetry:

```ts
browser.on("action:end", (event) => {
  console.log(event.name, event.selector, event.durationMs);
});

browser.on("assertion:end", (event) => {
  console.log(event.name, event.status); // "passed" | "failed"
});
```

Supported events:
- `action:start`
- `action:end`
- `assertion:start`
- `assertion:end`

## Close

Close Chromium when your script launched it and owns its lifecycle:

```ts
await browser.close();
```

This requests Chromium shutdown and cleans up a process launched by cdpwright. Use `browser.disconnect()` to release a connection to a browser managed by another process or service.
