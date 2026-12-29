# OGPlayer — web demos

Integration demos for the [OGPlayer](https://ogplayer.tv) web SDK: VOD
(HLS and MPEG-DASH), live & DVR, multi-DRM (HLS and DASH), timed metadata (ID3, emsg and
DATERANGE cues), skip intro & chapters, Google IMA ads, subtitles & audio tracks, content
ratings, watermarks, custom controls, custom error handling, localised chrome and more —
each demo is a single readable HTML page you can lift code from.

## Run it

```bash
npm install
npm start
```

Then open http://localhost:8124. That's it — the SDK resolves from npm:

```js
import { OGPlayer } from "ogplayer";
```

Docs: https://ogplayer.tv/docs

## Smart TVs

The Samsung Tizen and LG webOS demo apps — the same remote-control shell on the
SDK's TV bundle (`ogplayer/tv`) — live in their own repository:
[ogplayer-tv-demos](https://github.com/ogplayer-sdk/ogplayer-tv-demos).

## Notes

- **FreeWheel:** the demo is included. OGPlayer's FreeWheel provider ships
  in the `ogplayer` package, but FreeWheel's own `AdManager.js` is licensed
  to FreeWheel customers and loads from your FreeWheel-provided URL — the
  demo page shows setup steps until you fill in `demoFwConfig` in
  `freewheel.html`.
- **DRM:** the DRM demo uses public Widevine and multi-DRM test vectors, on
  HLS and on DASH. Your browser needs EME support (any evergreen browser;
  Safari for FairPlay, which the DASH rows do not use).
- **Licensing:** this demo code is MIT. The OGPlayer SDK itself is a
  commercial product — free to evaluate with a watermark; production use
  requires a license. See https://ogplayer.tv/terms/
- **Read-only repository:** issues and pull requests are closed —
  questions and reports are welcome at hello@ogplayer.tv.

Demo content: Tears of Steel — (CC) Blender Foundation · mango.blender.org
