# `<library>`

_Note: This template uses Vite+. Check out the [Vite+ Setup Guide](https://viteplus.dev/guide/)._

## Installation

```bash
npm install <library>
```

## Usage

```typescript
import <library> from '@nkzw/<library>';


```

## Publishing to npm

1. Replace the template name, version, homepage and repository in `package.json`. Use the GitHub URL of your new repository. The workflow rejects the template package name.
2. In GitHub, create a `Release` environment restricted to tags matching `v*`. Add a tag ruleset that limits creation, updates and deletion of `v*` tags to repository admins.
3. For a new npm package, build and test it with `vp run build && vp run test:all`, then publish the initial version with `vp pm publish --access public`.
4. When the next release is ready, configure [npm trusted publishing](https://docs.npmjs.com/trusted-publishers/) for your GitHub owner and repository. Enter `publish.yml` as the workflow filename, set the environment to `Release`, and allow direct publishing. Complete the first workflow publish within two days of setup.

For each subsequent release, commit the new version in `package.json` and push a matching `vX.Y.Z` tag. The [Publish workflow](.github/workflows/publish.yml) builds, checks, tests and publishes the package.
