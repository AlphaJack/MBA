## Build steps

## Installation

Install [uv](https://docs.astral.sh/uv/) and [Git](https://git-scm.com/) on your device, then run

```bash
git clone https://github.com/AlphaJack/MBA
cd MBA
uv sync
```

## Apply changes

```bash
cd MBA
uv run mkdocs serve
```

The website should now be visible from <http://127.0.0.1:8000/MBA/>,
and will reflect changes to the source files.

## Save changes

```bash
cd MBA
git add -A
git commit -m "Meaningful changelog"
git push
```

## Publish a new version

```bash
cd MBA
uv run mkdocs gh-deploy
```
