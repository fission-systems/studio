# studio.fission-systems.dev

Deploys the in-browser [Fission](https://github.com/fission-systems/Fission) demo.
The site is built by Fission's reusable workflow
[`studio-pages.yml`](https://github.com/fission-systems/Fission/blob/main/.github/workflows/studio-pages.yml);
the page's source is [`web/studio/`](https://github.com/fission-systems/Fission/tree/main/web/studio).
This repository holds only the caller, because Fission's own Pages site is
docs.fission-systems.dev and a repository serves one custom domain.

| Path | Built from | Updated |
| --- | --- | --- |
| [`/`](https://studio.fission-systems.dev/) | the latest Fission release, at the commit its `release.json` names | when a release is published (Fission's *Release downstream* workflow), and nightly |
| [`/nightly/`](https://studio.fission-systems.dev/nightly/) | Fission `main` (not indexed by search engines) | nightly |

Each deploy builds both, so a nightly run never puts `main` at `/`.
[`/build.json`](https://studio.fission-systems.dev/build.json) records the tag
and commit of each. If `main` fails to build, the release site still deploys
and `/nightly/` is absent until the next good night.

Manual runs (Actions → *Deploy studio.fission-systems.dev* → Run workflow):

- no input: rebuild both from the latest release and `main`;
- `dry_run`: build and test both, deploy nothing;
- `tag` + `rollback`: serve an older release at `/` (a tag that is not the
  latest is otherwise skipped, so a late run cannot move the site back).

Operating guide (Korean): [docs/RELEASE_DOWNSTREAM.md](https://github.com/fission-systems/Fission/blob/main/docs/RELEASE_DOWNSTREAM.md).
