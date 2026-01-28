# how-to-get-a-job
Talk slides on how to get a job

## Manifest
* `outline.md` - initial outline
* `job-talk-marp.md` - Claude Code built job talk meant for use with [marp](https://marp.app/)
* `job-talk-marp.html` - Interactive presentation built with [marp](https://marp.app/) from `job-talk-marp.md`

## Rebuilding the presentation
After editing `job-talk-marp.md`, you may want to rebuild the presentation with [marp](https://marp.app/):
1. Install [marp](https://marp.app/)
An easy way to do this via `npm` is:
```bash
npm install --save-dev @marp-team/marp-cli
```
2. Build the presentation
```bash
npx marp job-talk-marp.md
```
