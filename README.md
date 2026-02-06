# CICD Recitation Demo

This small demo project is for a recitation on CI/CD using GitHub Actions. It includes:

- A tiny frontend (`index.html`, `src/app.js`) styled with Tailwind (via CDN) to keep things simple.
- A few unit tests written with Jest in `tests/app.test.js`.

Quickstart

1. Install dependencies:

```bash
npm install
```

2. Run tests locally:

```bash
npm test
```

3. Serve the demo site locally:

```bash
npm start
# then open http://localhost:3000
```

## Example GitHub Actions Workflow: Node.js CI

# This workflow will do a clean installation of node dependencies, cache/restore them, build the source code and run tests across different versions of node
# For more information see: https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-nodejs

name: Node.js CI

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build:

    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [18.x, 20.x, 22.x]          
        # See supported Node.js release schedule at https://nodejs.org/en/about/releases/

    steps:
    - uses: actions/checkout@v4
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v4
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
    - run: npm ci
    - run: npm run build --if-present
    - run: npm test
