---
name: video-source-resolve
description: Resolve a video page/aggregator link to its real source.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [video, url-extraction, yandex, iframe, browser, curl, jsonld]
    related_skills: [video-fetch, video-batch-runner]
---

# Video Source Resolve

**Stage 1 of 3.** Turn a link the user pasted into the URL you can actually
download from. Nothing here downloads bytes — that is `video-fetch`. For a list
of many links, `video-batch-runner` drives this skill per item.

```
[this skill]            [video-fetch]        [video-batch-runner]
page/aggregator link -> real source -> bytes on disk, verified
```

## When to Use

- The link is an aggregator/preview wrapper (`yandex.ru/video/preview/...`)
- The link is an embed host (`pbembed.me`, `noodlemagazine.net`, `nmcorp.video`, `strip2.in`)
- The link is a mirror of another platform (`ukdevilz.com` → VK)
- A GUI downloader failed and you need the direct file URL
- You need metadata (title, duration, resolution) before committing to a download

**Skip this skill** when yt-dlp already supports the host directly — most tube
sites need no resolution step. Check the host matrix in `video-fetch` first;
going to the browser when `yt-dlp <page-url>` would have worked is wasted work.

## The one rule that saves the most time

**An aggregator is a pointer, not a host.** Yandex Video never serves the file;
its page carries a `videoUrl` field naming the real platform (VK, OK, a tube
site), and the bytes always come from there.

So the question is never "download from Yandex or from VK" — it is "which real
host does this pointer name". Resolve the pointer, then hand the real host to
`video-fetch`.

## Decision order (cheapest first)

| # | Try | When |
|---|---|---|
| 1 | `yt-dlp -g "<page-url>"` | always try first — one command, supports most hosts |
| 2 | `curl` + grep for `videoUrl` | Yandex preview pages |
| 3 | `curl` + grep `window.playlist` | JW Player hosts (noodlemagazine, nmcorp) |
| 4 | browser → JSON-LD `contentUrl` | eporner and similar metadata-rich pages |
| 5 | browser → iframe → `<video>` src | everything else / JS-only players |
| 6 | browser → network log → JSON feed endpoint | SPA/feed pages: `<video>` tags carrying a `poster` but no `src` |

Escalate only when the cheaper step returns nothing. The browser is the last
resort, not the first move — it costs seconds per link and fails on hosts that
403 the tool. The one exception is an **SPA feed** (step 6): there the network log
is the only route that works, so go to it directly instead of scraping the DOM.

## Yandex preview — curl fast path

Yandex embeds the true source in the page HTML. Skip the browser entirely:

```bash
curl -sL "https://yandex.ru/video/preview/<ID>" \
  -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)" \
  | grep -oE 'videoUrl[^,}]*'
```

Returns e.g. `videoUrl":"http://vk.com/video-223537754_456239071"`. ~10× faster
than the browser chain for a batch of 10+ links. Then map the host:

| `videoUrl` names | Hand to `video-fetch` as |
|---|---|
| `vk.com/video-OID_ID` | `https://vkvideo.ru/video-OID_ID` |
| `ukdevilz.com/watch/-OID_ID` | rewrite → `https://vkvideo.ru/video-OID_ID` |
| `youtube.com/...` | the YouTube URL (see YouTube section in `video-fetch`) |
| `ok.ru/video/ID` | the ok.ru URL, yt-dlp handles it |
| tube site (`ebalka.fun`, `myspree.club`, …) | the tube page URL |
| nothing / "Видео не найдено" | deleted — mark `skipped`, do not retry |

Use the browser iframe chain (below) only when `videoUrl` is absent.

## Yandex → embed host, browser chain

When the curl path yields nothing:

```
browser_navigate("https://yandex.ru/video/preview/<ID>")
browser_console("document.querySelector('iframe')?.src")
  → yastatic.net/video-player/…/iframe-default.html#html=<URL-ENCODED iframe>
```

URL-decode the `#html=` fragment to get the inner `<iframe src="...">`, navigate
to it, then:

```js
document.querySelector('video source')?.src || document.querySelector('video')?.src
```

Common embed hosts: `pbembed.me/embed/<id>`, `strip2.in/video/player/<id>/`,
`noodlemagazine.net/player/<id>`, `nmcorp.video/player/<id>`, spankbang. The
extraction method is identical regardless of which host it lands on.

## JW Player hosts (noodlemagazine.net, nmcorp.video)

**The browser fails here** — with query params it throws
`'utf-8' codec can't decode byte 0xad`, without them `403 Forbidden`. These
pages build the `<video>` element dynamically from `window.playlist`, so DOM
inspection cannot reach it. Use curl with a Referer:

```bash
curl -sL -e "https://yandex.ru/" "<player_url>" \
  | grep -oP 'window\.playlist\s*=\s*\K[^;]+'
```

Parse the JSON and take the highest-resolution `sources[].file`:

```json
{"sources": [
  {"file": "https://cdn2.pvvstream.pro/videos/.../vid_480p.mp4?secure=...", "label": "480"},
  {"file": "https://cdn.pvvstream.pro/videos/.../vid_360p.mp4?rs=...",      "label": "360"}
]}
```

`pvvstream.pro` is Cloudflare-fronted and multi-connects beautifully — see the
CDN table in `video-fetch` (measured ~81–88 MiB/s with aria2c).

## eporner — JSON-LD

Metadata including the direct URL sits in `application/ld+json`:

```js
(() => {
  for (const s of document.querySelectorAll('script[type="application/ld+json"]')) {
    try {
      const d = JSON.parse(s.textContent);
      if (d.contentUrl) return JSON.stringify({
        title: d.name, url: d.contentUrl,
        duration: d.duration, quality: d.width + 'x' + d.height,
      });
    } catch (e) {}
  }
  return null;
})()
```

Useful for **metadata** (title, duration, resolution before committing). But do
**not** hand `gvideo.eporner.com` to a downloader — that CDN needs a Referer and
403s without it. Pass the **page URL** to yt-dlp instead; see `video-fetch`.

## JS-rendered feed (SPA) — read the network, not the DOM

Some hosts are apps, not pages: the HTML contains `<video>` elements with a
`poster` and **no `src`** (JS sets it later), and grepping the HTML for
`.mp4`/`.m3u8` finds nothing but ad banners. Scraping the DOM here yields posters
only, and the DOM order is a masonry layout — **not** the feed order.

**Tell the case apart with one curl:** no media URL in the HTML + every `<video>`
having a poster but no src = SPA. Skip straight to the network.

1. **Cheapest: ask the page what it already fetched.** After load, every request
   sits in the performance timeline — no hook needed:

   ```js
   performance.getEntriesByType("resource").map(e => e.name)
     .filter(u => !/[.](webp|png|jpg|jpeg|svg|css|js|ttf|woff2?)$/.test(u.split("?")[0]))
   ```

   The feed endpoint is usually in that list. This single call found the API
   immediately — try it before building anything.

2. **If the request you need fired during page load** (a hook installed
   afterwards is too late), install it *before* navigation, re-navigate, then
   read what it captured:

   ```python
   cdp('Page.addScriptToEvaluateOnNewDocument', source='''
   window.__reqs=[]; window.__bodies={};
   const o=XMLHttpRequest.prototype.open, s=XMLHttpRequest.prototype.send;
   XMLHttpRequest.prototype.open=function(m,u){this.__u=u;window.__reqs.push(m+" "+u);return o.apply(this,arguments);};
   XMLHttpRequest.prototype.send=function(b){this.addEventListener("load",()=>{try{if(this.responseText.length<200000)window.__bodies[this.__u]=this.responseText;}catch(e){}});return s.apply(this,arguments);};
   const f=window.fetch;
   window.fetch=function(u,o){const url=String(u&&u.url?u.url:u);window.__reqs.push("FETCH "+url);const p=f.apply(this,arguments);
     try{p.then(r=>r.clone().text().then(t=>{if(t.length<200000)window.__bodies[url]=t;}).catch(()=>{}));}catch(e){}return p;};
   ''')
   goto_url(page); wait_for_load()
   ```

   Hooking **after** the page has loaded gives an empty log and looks exactly
   like "this page makes no requests". That is the trap, not a finding.

3. **Query the endpoint yourself** with curl/urllib once you have its URL. Two
   checks before trusting it:
   - **Bump `page_size`.** The site's own value is not a limit — asking for 40
     when the page requests 30 saves a round trip.
   - **Prove the order is stable:** issue the same request twice and compare ids.
     An `algorithm_key` / random-feed parameter means "the first N" is not well
     defined, and you say so rather than inventing an order.

4. **Filter to the media type asked for before slicing N.** These feeds mix
   videos with image items whose media field has no video extension. "First 40
   clips" means 40 *videos* — scan past the images, because counting items
   drifts the boundary by however many images you passed.

## VK Video

VK uses a canvas-based player — there is **no `<video>` element** in the DOM, so
browser extraction cannot work. Resolve with yt-dlp:

```bash
yt-dlp -g "https://vkvideo.ru/video-OID_ID"
```

- `ukdevilz.com` is a **VK mirror**. Hitting it directly → Cloudflare 403.
  Rewrite `w0w.ukdevilz.com/watch/-OID_ID` → `vkvideo.ru/video-OID_ID`.
- **Private / age-gated** videos return `Access restricted` or
  `No video formats found`. These need a logged-in VK account. Mark them
  `skipped` — retrying without cookies never changes the outcome.

## HDrezka / rezka.ag (Anubis PoW + voidboost CDN)

yt-dlp has no extractor ("Unsupported URL"), and browser tools hit the Anubis
proof-of-work wall (`Доступ запрещён`). Solve it from the shell with the
packaged scripts:

```bash
python "${HERMES_SKILL_DIR}/scripts/rezka_fetch.py" "<film_url>" page.html   # solves Anubis, cookie jar reused
python "${HERMES_SKILL_DIR}/scripts/rezka_parse.py" page.html urls.txt       # <quality>\t<direct mp4 url>, LF
```

- Take the stream variant **without** `m3u8` — that is the direct mp4.
- `stream.voidboost.one` 302s to a random edge; `curl -I` gives 404 — use GET
  `-L -r 0-0` to read `Content-Range`. The edge supports Range → aria2c works
  (`--referer=https://rezka.ag/`, realistic UA).
- **Throttle:** ≤6 connections per file; for 3+ films go **sequential** at `-x 8`.
- **Labels are tiers:** "1080p" delivered 1660x720. Confirm with `ffprobe`.
- If you build the URL list by hand, CRLF line endings leave `\r` in `$u` and
  every curl/aria2c call fails silently — keep LF.

Full trace with the PoW code: `references/rezka-anubis.md`.

## Handing off

Give `video-fetch` the **page URL** whenever yt-dlp supports the host (it
attaches Referer/tokens for you). Only pass a naked CDN URL when you extracted
it yourself and yt-dlp has no extractor for that host.

**Signed URLs are time-boxed** (`secure=`, `rs=`, `validto=`, plus an `ip=`
binding). Resolve and download in the same operation — never stash a CDN URL for
later, and never write one into a manifest as the work item. The manifest stores
the **page URL**; resolution happens at download time.

## Pitfalls

1. **Treating the aggregator as the host.** Yandex serves no bytes. Resolve to the
   real platform and download there.
2. **Going to the browser first.** Try `yt-dlp -g`, then curl, and only then the
   browser. Most links never need step 4 or 5.
3. **Passing `gvideo.eporner.com` to a downloader.** 403 without Referer. Use the
   page URL with yt-dlp.
4. **Expecting a `<video>` element on VK or JW Player hosts.** There isn't one.
   Use yt-dlp for VK, curl + `window.playlist` for JW Player.
5. **Queuing a signed URL.** Tokens expire in minutes and are IP-bound. Store page
   URLs, resolve at fetch time.
6. **Retrying private VK videos.** `Access restricted` is an auth wall, not a
   transient error. Mark `skipped` and move on.
7. **`search_files` with MSYS paths.** It needs `C:/Users/Yuri/...`; a
   `/c/Users/Yuri/...` path silently returns 0 results.
8. **Expecting the feed in the HTML.** An SPA page has `<video>` with a poster
   and no `src`; the URLs arrive through a JSON endpoint. Read the network log,
   not the markup.
9. **Trusting DOM order as feed order.** A masonry/virtualized grid renders in a
   different order from the feed and may hold only the visible subset. The
   endpoint's item order is the source of truth for "first N".

## Verification

- [ ] Resolved target names a **real host**, not the aggregator
- [ ] Cheapest sufficient method used (`yt-dlp -g` / curl before browser)
- [ ] For a batch: every input link classified — resolved, or `skipped` with a reason
- [ ] Page URL preferred over naked CDN URL when handing off
- [ ] No signed URL stored for later use
- [ ] Unreachable-by-design items (private VK, deleted previews) marked, not retried
