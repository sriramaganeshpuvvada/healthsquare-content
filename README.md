# Health Square online content pack

The app bundles all its data (works offline) and, when the phone is online, downloads `pack.json`
from this repo and merges it. To add knowledge without releasing a new APK:

1. Add items to `pack.json` and **increase `version`**.
2. `remedies`: objects like the bundled ones (`id` must be unique, e.g. `x-101`):
   `{"id":"x-101","cat":"hair","t":["English title","తెలుగు శీర్షిక"],"ing":["..","..."],"how":["..",".."],"care":["..",".."],"src":"Source credit","url":"https://..."}`
3. `flows`: full symptom-checker flow objects (same shape as `HS.flows` entries); a flow with an existing `id` replaces it.
4. `addons`: tag-keyed tip blocks.

The app reads `pack.json` from this repo via raw.githubusercontent.com (this repo must stay public).
