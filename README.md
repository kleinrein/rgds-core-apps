# RG DS Core apps

The app store list for [RG DS Core](https://github.com/kleinrein/rgds-core) handhelds (RG DS and RG DS Plus).

- `feed.json` is the signed list the Store on the handheld reads. It is signed with the store key whose public half
  is pinned in rgds-core's `packaging/store-trust.json`; a list that does not verify is refused.
- `icons/<id>.png` are the apps' icons the Store shows.
- Each app version is a release, `<id>-<version>`, carrying `<id>.zip`. The Store checks every download against the
  sha256 in the signed list.

The apps' source lives in rgds-core under `apps/`. This repository is made with `tools/app_release.py` there; don't
edit `feed.json` by hand.
