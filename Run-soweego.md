It's as simple as invoking this shell script:
```
./scripts/docker/get_started.sh TARGET
```
Pick `TARGET` from the supported catalogs: `discogs`, `imdb`, `musicbrainz`.

By default, the script runs the following actions:
1. **import** the target dump into an internal DB;
2. **link** Wikidata with the target;
3. **validate** links in Wikidata.
