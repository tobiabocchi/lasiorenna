# La Siorén’na

[website](https://lasiorenna.it)

## Local build

This site was verified with Hugo v0.170.1. To build it locally, run:

```sh
git submodule sync --recursive
git submodule update --init --recursive
hugo --minify
```

The generated site is in `public/`. Run `hugo server` for a local preview.
