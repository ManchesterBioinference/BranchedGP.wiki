Welcome to the BranchedGP wiki!

# FAQ

## How do I release a new version?

1. Increment the version number in [`setup.py`](https://github.com/ManchesterBioinference/BranchedGP/blob/master/setup.py). 
2. Use [the GitHub UI](https://github.com/ManchesterBioinference/BranchedGP/releases) to draft a release. See for example [v1.0](https://github.com/ManchesterBioinference/BranchedGP/releases/tag/v1.0).
3. Profit.

Note that what's happening is we have a ["publish package" GitHub action](https://github.com/ManchesterBioinference/BranchedGP/blob/master/.github/workflows/publish-package.yml) that watches tag creation in this repo and performs the necessary PyPI magic.
