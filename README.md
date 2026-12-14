# esbuild-plugin-just-copy

> [!WARNING]
> This package is deprecated and the repository is archived.
> esbuild now handles this natively: combine [glob-style entry points](https://esbuild.github.io/api/#glob) with the [`copy` loader](https://esbuild.github.io/content-types/#copy).
>
> ```sh
> esbuild 'assets/**/*' --loader:.png=copy --loader:.txt=copy --outdir=out --outbase=assets
> ```
>
> This copies every matching file into `out/`, keeping the directory structure.

ESBuild plugin for assets copy.

```sh
npm install esbuild-plugin-just-copy
yarn add esbuild-plugin-just-copy
```

```js
import { build } from 'esbuild';
import { copy } from 'esbuild-plugin-just-copy';

(async () => {
  const res = await build({
    entryPoints: ['./src/main.ts'],
    bundle: true,
    outfile: './dist/main.js',
    plugins: [
      copy({
        // The path will be relative to where you are running this script
        assets: [
          {
            from: ['./assets/**/*'],
            to: ['./tmp-assets'],
          },
          {
            from: ['./assets/test.js'],
            to: ['./tmp-assets/test.js'],
          }
        ],
      }),
    ],
  });
})();
```
