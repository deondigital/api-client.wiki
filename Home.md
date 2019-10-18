# Making a release

* Make sure the version in `package.json` and `package-lock.json` is updated to the new version on `master`.
* Go to https://github.com/deondigital/api-client/releases and make a new release on GitHub with the tag `vX.Y.Z` where `X.Y.Z` is the version from `package.json`.
* Make sure that your local version matches the one from the newly tagged commit.  Build with `npm run build` and publish with `npm publish`.