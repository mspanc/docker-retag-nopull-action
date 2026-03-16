# docker-retag-nopull-action

Action that allows to add a tag to existing Docker image without pulling.

## Usage

```yml
name: Add new tag to the image
on:
  workflow_dispatch:

jobs:
  retag:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Retag GHCR image
        uses: mspanc/docker-retag-nopull-action@v1
        with:
          source: my-image:from
          target: my-image:to
```