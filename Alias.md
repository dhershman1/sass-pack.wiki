Alias adds the ability to shorten common paths down so you can have a cleaner import setup in your sass I added this because sass doesn't seem to support dynamic import support like LESS.

So assuming my test_home.scss lived two dirs above my importer I'd have this:

```scss
@import '../../test_home.scss';

a {
  margin: 1rem;
  .testing {
    font-weight: 400;
  }
}

```

You can set alias using `-a` and then replacing paths you want to alias with `@/` so for example my import path in the above code would become `@/test_home.scss` and my cli would have `-a src/sass/` in it (if this was where my sass lived)

In the API it would look a little like this:

```js
const sassPack = require('sass-pack');
sassPack({
  source: [path.join('tests', '*.scss'), path.join('tests', 'srcTest', '*.scss')],
  output: path.join('tests', 'outputs'),
  manifest: path.join('tests', 'outputs', 'cssmanifest.json'),
  alias: 'my/alias/path'
}).then(() => {
  //Do some things once sass pack is finished
});
```