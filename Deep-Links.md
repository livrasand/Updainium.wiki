# Deep Links

Updainium registers the `updainium://` URL scheme with your operating system. Other apps, web pages, and launcher or automation tools can open these links to ask Updainium to do something.

## Supported link forms

| Link | Current behavior |
| --- | --- |
| `updainium://` or `updainium://open` | Opens or focuses the app |
| `updainium://add?url=<repository-url>` | Opens the Add app form with the URL filled in |
| `updainium://refresh?id=<id>` | Recognized, but the library view does not act on it yet |
| `updainium://app?json=<json>` | Recognized, but the library view does not act on it yet |
| `updainium://apps?json=<json>` | Recognized, but the library view does not act on it yet |

The path forms `updainium://add/<value>`, `updainium://app/<value>`, and `updainium://apps/<value>` are also recognized. Use the query forms for web addresses, because a path value is taken as written in the link.

Links with other paths are ignored.

## Examples

Open Updainium:

```text
updainium://open
```

Start adding an app. The repository URL must be percent-encoded:

```text
updainium://add?url=https%3A%2F%2Fgithub.com%2Fowner%2Frepo
```

Updainium opens the Add app form with the URL filled in. You still review the form and add the app yourself. Links do not add apps silently.

## What the app does with each link

Updainium's native layer recognizes every link form above and passes it to the interface. The library view currently acts only on `add` links. The `refresh`, `app`, and `apps` forms are parsed but have no effect yet, so do not rely on them in automation.

## Behavior notes

- **Payload size**: a link whose value is larger than 2 MiB is ignored.
- **Already running**: when Updainium is already open, a new link is passed to the running window, and the window is brought forward.
- **App not running**: a link that starts Updainium is held until the interface is ready, so it is not lost.
- **Invalid links**: links that are not `updainium://` or do not match a form above are ignored.

Only open links from sources you trust. A link that fills in the Add app form still needs your review before anything is added.
