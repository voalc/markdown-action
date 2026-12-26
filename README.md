# Markdown Studio Action, by Voalc

Turn release notes into a Slack, Discord or Telegram message inside GitHub Actions, without writing
JavaScript. It runs the [`@voalc/markdown-studio`](https://www.npmjs.com/package/@voalc/markdown-studio)
command line tool from [Markdown Studio](https://github.com/voalc/markdown), by
[Voalc](http://voalc.com/). The action converts; your workflow sends.

## Announce a release on Slack

Add an incoming webhook address as the secret `SLACK_WEBHOOK_URL`.

```yaml
on:
  release:
    types: [published]

jobs:
  announce:
    runs-on: ubuntu-latest
    steps:
      - id: notes
        uses: voalc/markdown-action@v1
        with:
          text: ${{ github.event.release.body }}
      - env:
          PAYLOAD: ${{ steps.notes.outputs.path }}
          WEBHOOK: ${{ secrets.SLACK_WEBHOOK_URL }}
        run: curl --fail-with-body -H 'Content-Type: application/json' --data-binary "@$PAYLOAD" "$WEBHOOK"
```

## Announce on Discord

Use the same trigger, with the secret `DISCORD_WEBHOOK_URL`. Discord allows 2,000 characters, so
this example cuts off the rest.

```yaml
      - id: notes
        uses: voalc/markdown-action@v1
        with:
          format: discord
          text: ${{ github.event.release.body }}
      - env:
          MESSAGE: ${{ steps.notes.outputs.path }}
          WEBHOOK: ${{ secrets.DISCORD_WEBHOOK_URL }}
        run: |
          jq -Rs '{content: .[0:2000]}' "$MESSAGE" |
            curl --fail-with-body -H 'Content-Type: application/json' --data-binary @- "$WEBHOOK"
```

## Inputs

| Input       | Default        | Meaning                                                  |
| ----------- | -------------- | -------------------------------------------------------- |
| `format`    | `slack-blocks` | Any format of the command line tool                      |
| `text`      |                | Markdown to convert                                      |
| `file`      |                | A file to convert instead of `text` (check out first)    |
| `extension` |                | `highlight`, `front-matter` or the path of a `.json` file |
| `version`   | `3.2.1`        | The `@voalc/markdown-studio` version to run              |

## Versions

`@v1` is the version of this Action, not of Markdown Studio. The converter it runs is set by the
`version` input (default `3.2.1`).

## Outputs

`result` is the converted text and `path` is a file holding it.

## Good to know

- The runner needs Node 20 or later, Bash and access to npm.
- Slack Block Kit allows 50 blocks. Longer notes fail the step.
- A release created by a workflow with the default `GITHUB_TOKEN` does not start another workflow.

MIT licence.
