# Stickman Ragdoll (offline copy)

This is the full Unity WebGL build of **Stickman Ragdoll** by FreezeNova,
downloaded from GameDistribution.

## How to play

Unity WebGL games must be served over HTTP; opening `index.html` directly
(with `file://`) will not load. Start the included local server:

```bash
./start.sh
```

Then open **<http://localhost:8000/>** in your browser. To use a different port:

```bash
./start.sh 9000
```

> Use `localhost` (or `127.0.0.1`), not `0.0.0.0`. Both are allowed, but
> `localhost` is the cleanest.

## About the "Invalid domain" message

The original game is domain-locked. It only runs if the page URL ends with one
of these domains: `gamedistribution.com`, `rgbplay.com`, `julgames.com`,
`freezenova.com`, or `weebly.com`. Running it from `localhost` failed that
check.

The build was patched in place so the allowed-domain list is now
`gamedistribution.com`, `localhost`, `.localhost` (for names like
`x.localhost`), `127.0.0.1`, and `0.0.0.0`. The patch changes only those domain
strings inside `Build/stickman-ragdoll.data.v8.unityweb` (in
`Il2CppData/Metadata/global-metadata.dat`) and leaves all file sizes/offsets
unchanged. The untouched original is in `backup/`.

`Build/stickman-ragdoll.v8.json` now points at the patched data file, so Unity's
IndexedDB cache fetches a fresh copy instead of the old one.

The data file is still gzip-compressed with Unity's required gzip comment
header, `UnityWeb Compressed Content (gzip)`. UnityLoader only decompresses a
`.unityweb` file when that marker is present; without it, it treats the gzip
bytes as raw game data and crashes with "Maximum call stack size exceeded".

## Contents

```
index.html                          Game page (open this via the local server)
Build/
  stickman-ragdoll.v8.json          Build manifest (points to the patched data)
  UnityLoader.js                    Unity loader
  stickman-ragdoll.data.v8.unityweb Game assets/data (domain-patched)
  stickman-ragdoll.asm.code.unityweb
  stickman-ragdoll.asm.memory.unityweb
  stickman-ragdoll.asm.framework.unityweb
TemplateData/
  style.css, UnityProgress.js, favicon.ico and the loader images
backup/
  stickman-ragdoll.data.unityweb.orig      Original, unmodified data file
original-page.html                  The GameDistribution wrapper page you linked
original-page-manifest.json         Web-app manifest from the wrapper page
```

`original-page.html` and its manifest are only reference copies of the
GameDistribution/miniplay wrapper. It loads the GameDistribution SDK and ads
from the internet and is **not** needed to play the game. The `index.html` and
`Build/` + `TemplateData/` folders are the actual game.
