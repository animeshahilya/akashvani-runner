# akashvani-runner

Public shell repo holding only workflow definitions. It exists so the scheduled discovery/scrape
jobs for [animeshahilya/akashvani](https://github.com/animeshahilya/akashvani) (private) run under
Actions minutes that are free/unlimited (public-repo billing), instead of the private repo's
metered minutes.

No scraper source, test code, or data lives here. Every workflow's first step checks out the
private `akashvani` repo using the `AKASHVANI_PAT` secret (a fine-grained PAT scoped to
`Contents: Read and write` on that one repo) and runs entirely against that checkout; any commits
made during the run are pushed back to the private repo with the same token. Nothing from the
private repo is stored in this repo, only pulled into the ephemeral runner for the duration of
each job.

`scrape.yml` additionally checks out the private `akashvani-data` repo (using the `DATA_REPO_TOKEN`
secret) to mirror the published station, channel and programme guide JSON there. The Tarang app
reads it through its own Cloudflare Worker, which holds the read token.

The private `akashvani` repo keeps its own `test.yml`, which runs the same test suite on every
push/PR to that repo's actual code - that gate has to stay there, since a workflow only fires on
events in the repo it lives in.

## Setup

These repo secrets are used (Settings -> Secrets and variables -> Actions):

- `AKASHVANI_PAT` - fine-grained PAT, `Contents: Read and write` scoped to `animeshahilya/akashvani`
  only.
- `DATA_REPO_TOKEN` - fine-grained PAT, `Contents: Read and write` scoped to
  `animeshahilya/akashvani-data` only.
- `INDIA_PROBE_KEY` - the shared key of the Mumbai probe on Vercel (`api/india_probe.py` and
  `api/cue_sheets.py` in akashvani). Optional: without it the scrape skips the Mumbai second
  opinion and the programme guide step fails on its own without stopping the publish.
