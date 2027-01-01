# Q8. What is the difference between dependencies and devDependencies?

## Answer
Both are listed in `package.json`.

- **dependencies:** packages the app needs to run, such as `react`, `react-dom` and `react-router`.
- **devDependencies:** packages needed only to develop, test or build, such as `vite`, `eslint` and `vitest`.

### Benefits of the split
- **Smaller server installs:** for SSR or a Node API, dev tools can be removed after the build.
- **Less security risk:** fewer packages in production.
- **Libraries:** users of a published package get its `dependencies`, not its `devDependencies`.
- **Clarity:** easier maintenance and upgrades.

The split does **not** change the frontend bundle size. Imports decide what goes into the bundle.

## Code
```bash
npm install react-router     # dependencies
npm install -D vitest        # devDependencies

npm run build
npm prune --omit=dev         # server apps: remove dev packages after build
```

```json
{
  "dependencies": {
    "react": "^19.2.0",
    "react-dom": "^19.2.0"
  },
  "devDependencies": {
    "vite": "^8.0.0",
    "eslint": "^9.0.0"
  }
}
```

## Interview answer
> Dependencies are needed by the application at runtime, while devDependencies are only needed for development, testing and building. The split keeps production server installs smaller and safer, matters a lot when publishing libraries, and makes the project easier to maintain. In a static frontend build, it doesn't change the bundle size, because imports decide what is bundled.

## Follow-ups

### What happens when we deploy a React app?
`npm run build` creates minified, hashed static files in `dist/`. We serve them from a CDN or web server, and the browser downloads them and runs React.

### How do you reduce bundle size?
Analyze the bundle first, then lazy load routes, import only what is needed and replace heavy libraries.

### What does `^` mean in `^19.2.0`?
It allows newer minor and patch versions, but not version 20.

### Why commit `package-lock.json`?
It locks exact versions, so every machine and CI get the same install. In CI, use `npm ci`.

### What are peerDependencies?
Packages that a library expects the host app to provide, such as `react`.