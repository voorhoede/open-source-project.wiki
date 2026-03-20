# Open Source Project
_Repository template with files to get started on an Open Source project._

## Getting started
1. Create a [new repository using this repository](https://github.com/voorhoede/open-source-project/generate) as a template and ☑️ include all branches.
1. Clone the new repository and choose a starting point from the branches, for example: `git switch nodejs`.
1. Start with a clean git state: `rm -r .git` & `git init`.
1. Go through the files replacing information with your project specifics.
1. `git commit` & `git push --force` 🎉

## Branch specifics
The template is layered using git branches:
- `main`, generic setup
- `nodejs`, Node.js specifics
- `nodejs-package`, Node.js package specifics

### Node.js package
The `nodejs-package` branch contains a [publish workflow](https://github.com/voorhoede/open-source-project/blob/nodejs-package/.github/workflows/publish.yaml) to automatically publish the npm package. To publish:
- Log into [npmjs.com](https://www.npmjs.com/login) with De Voorhoede account.
- Open package settings `https://npmjs.com/package/${packageName}/tokens/access`.
- Select GitHub Actions as a trusted publisher
