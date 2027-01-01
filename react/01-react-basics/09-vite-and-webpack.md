# Q9. What do Vite and Webpack do?

## Answer
Both are **build tools**. They take source files (JSX, CSS, images) and turn them into files the browser can use.

- **Webpack:** mainly a bundler. It builds a dependency graph from the entry file and bundles everything, using loaders and plugins.
- **Vite:** a dev server plus a production build. In development it serves source files as native ES modules, transforming them only when the browser asks. For production it creates an optimized bundle (Vite 8 uses Rolldown).

| | Vite | Webpack |
|---|---|---|
| Dev startup | Very fast | Slower in large apps |
| Dev approach | Serves modules on demand | Bundles first |
| Configuration | Little | More, but very flexible |
| Ecosystem | Growing fast | Mature |

### Common features
- **Code splitting:** break the app into smaller chunks.
- **Tree shaking:** remove unused code.
- **Minification:** reduce file size.
- **HMR (Hot Module Replacement):** update changed code without a full reload.

## Code
```js
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
});
```

```js
// webpack.config.js (basic setup)
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  entry: './src/main.jsx',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js',
    clean: true,
  },
  resolve: { extensions: ['.js', '.jsx'] },
  module: {
    rules: [
      {
        test: /\.jsx?$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: [['@babel/preset-react', { runtime: 'automatic' }]],
          },
        },
      },
    ],
  },
  plugins: [new HtmlWebpackPlugin({ template: './public/index.html' })],
};
```

## Interview answer
> Vite and Webpack are build tools that compile and bundle our code. Webpack bundles the app and is highly configurable. Vite is faster in development because it serves native ES modules on demand, and it creates an optimized bundle for production. For a new React app I'd pick Vite.

## Follow-ups

### Would you migrate a large Webpack app to Vite?
Only if slow builds are hurting the team. I would check custom loaders and plugins, try it on a branch, compare the results and keep a rollback path.

### Loader vs plugin in Webpack?
A loader transforms individual files. A plugin works on the wider build process, such as generating the HTML file.

### What is tree shaking?
Removing unused exports from the final bundle. It works best with ES module `import` and `export`.