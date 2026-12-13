---
sidebar_position: 6
title: Cross-Tab Sync
description: Keep state synchronized across browser tabs.
---

# Cross-Tab Sync

Mnemonic can synchronize state changes between tabs that read the same
namespaced key from a shared storage backend.

## Using `localStorage` (built-in)

For `localStorage` backends, enable cross-tab sync with `listenCrossTab`:

```tsx
const { value: theme, set } = useMnemonicKey<"light" | "dark">("theme", {
    defaultValue: "light",
    listenCrossTab: true,
    onChange: (t) => {
        document.documentElement.setAttribute("data-theme", t);
    },
});
```

Under the hood this uses the browser's native `storage` event. For
`localStorage`, it reaches other same-origin tabs in the same browser
storage area. Changes within the writing tab are synchronized via React's
state management.

A tab that receives the event re-reads the key from storage and never writes
it, so an event that arrives after later writes shows the latest stored value.

### Verify in a browser

Open the theme example in two tabs at the same URL, with the same
`MnemonicProvider` namespace. Change the theme in one tab and check that the
second updates without a reload. Then open the same URL in a separate browser
profile and check that it still shows the default theme.

In Playwright, create both synchronized pages from one browser context. Open
the isolated page from a second context. This also works with Chromium connected
over CDP, for example a [Cloudbrowser desktop](https://cloudbrowser.tv/browser-in-browser).
In that setup the browser needs to be able to reach the fixture URL. A local
test server can instead be replaced with a Playwright route that fulfills the
fixture in each context.

## Custom backends

For non-localStorage persistence stacks (for example, a synchronous cache backed
by IndexedDB), implement `onExternalChange` on your `StorageLike`:

```ts
const idbStorage: StorageLike = {
    // ... getItem, setItem, removeItem ...
    onExternalChange: (cb) => {
        const bc = new BroadcastChannel("my-app-sync");
        bc.onmessage = (e) => cb(e.data.keys);
        return () => bc.close();
    },
};
```

The callback accepts an optional array of changed key names. If omitted, all
subscribed hooks re-read their values.
