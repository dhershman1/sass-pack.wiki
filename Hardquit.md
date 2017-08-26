# Using Hard Quit

The hard quit option was added if the user wishes for sass-pack to perform a process.exit(1) if any issue at all (including sass syntax errors) triggers a reject in the promise chain.

If an error arises the build will stop and throw an npm error. Useful for builds that are going to prod mainly. 

To use hardquit simply add `-q` or `--hardquit` to the CLI or `hardquit: true` to the API

like so:

`sass-pack -o public/css -s src/app,public/scss/themes -m src/config/css_manifest.json -q`

OR

`sass-pack --output=public/css --source=src/app,public/scss/themes --manifest=src/config/css_manifest.json --hardquit`

And in the api: 

```js
const sassPack = require('sass-pack');
sassPack({
  source: [path.join('tests', '*.scss'), path.join('tests', 'srcTest', '*.scss')],
  output: path.join('tests', 'outputs'),
  manifest: path.join('tests', 'outputs', 'cssmanifest.json'),
  hardquit: true
}).then(() => {
  //Do some things once sass pack is finished
});
```
