# Project: Book Location Map

An interactive map of where books are set, generated from `books.yaml` by `build.py`. `README.md` covers setup and use; `docs/plan.md` has the plan.

## Key Principles

- After changing `build.py` or `books.yaml`, run `./venv/bin/python build.py`, then check that `output/index.html` and `output/preview.html` both work. Do this before any commit.
- Read the generated files to confirm they hold what you expect.
- Keep the docs matched to what's built.
- In the docs, don't name the site's owner or mention how she's related to Jon.
- Avoid feature creep.
