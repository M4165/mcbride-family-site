type here grok

# McBride Family History

A family history site for the McBride family, built with the [Stuart Genealogy Research Engine](https://github.com/Belfiore/family-site-engine). This repository holds the family's own pages, settings, and data. It does not contain the engine. `engine.channel` in `site.config.json` is `stable`, so the site follows that channel when GitHub Actions builds it.

## What is here

- `site.config.json`: the site name, navigation, tree, map, and Discovery Timeline.
- `data/people.json`, `data/sources.json`, `data/places.json`: the family, the records, and the places.
- `data/discoveries.json`: notes for the Discovery Timeline.
- `index.html`: the home page.
- `george-mcbride-fort-lemhi.html`: the Fort Lemhi story.
- `family-stories.html` and the other story pages: later research, each claim labelled.
- `.github/workflows/deploy.yml`: publishes with `build-site.yml` at `v1.2.0`.

The built site is written to `_site/` and is not committed.

## Check and build locally

From a checkout of the engine (not from this repository):

```sh
python3 /path/to/family-site-engine/build/validate.py --site .
python3 /path/to/family-site-engine/build/build_site.py --site . --out _site --previous none
python3 -m http.server -d _site 8000
```

`--previous none` is required while the Discovery Timeline is on and the site has not been published yet.

## Privacy

Michael "Mike" McBride, Wesley Clyde McBride, and Diane Cox are living. They are on the tree by name and relationship only. The data has no dates, places, photographs, stories, or FamilySearch ids for them, and they are not on the map or in discoveries.

## Not turned on yet

Ask Stuart, private access, and visitor identity are off. Map keys are empty. Do not commit a key.
