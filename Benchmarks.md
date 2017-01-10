* node v6.9.1
* module versions:
  * [`zup`](https://github.com/mscdex/zup) v0.0.1
  * [`ejs`](https://github.com/mde/ejs) v2.5.5
  * [`dot`](https://github.com/olado/doT) v1.1.1

Case 1 (short, simple template)
-------------------------------
  * Template

      ```html
    <html>
      <head>
        <title>My First Article</title>
      </head>
      <body>
        <h1>[[=z.heading.length > 16 ? z.heading.slice(0,16) + '...' : z.heading]]</h1>
        [[ if (z.alert) { ]]
          <h3>[[=z.alert]]</h3>
        [[ } ]]
        <pre>[[-z.content]]</pre>
      </body>
    </html>
      ```

  * Results

    |       | Compilation  | Rendering  |
    |------:|-------------:|-----------:|
    | `zup` | 1,200.607 ms |  78.434 ms |
    | `ejs` | 6,992.539 ms | 973.212 ms |
    | `dot` | 2,646.657 ms | 180.345 ms |


Case 2 (completely static template)
-----------------------------------
  * Template

      ```html
    <html>
      <head>
        <title>My First Article</title>
      </head>
      <body>
        <h1>This is definitely not truncated</h1>
          <h3>That's all folks</h3>
        <pre>Oh, hello!</pre>
      </body>
    </html>
      ```

  * Results

    |       | Compilation  | Rendering  |
    |------:|-------------:|-----------:|
    | `zup` |    33.535 ms |   2.747 ms |
    | `ejs` | 2,078.068 ms | 179.376 ms |
    | `dot` |   888.894 ms |   2.882 ms |



***


Benchmarking code
=================

```js
// `tpl` contains the template string

var n = 1e5;

var zupcompile = require('zup');
var zupopts = {};
console.time('zup compile');
for (var i = 0; i < n; ++i)
  zupcompile(tpl, zupopts);
console.timeEnd('zup compile');

var ejscompile = require('ejs').compile;
var ejstpl = tpl.replace(/\[\[/g, '<%')
                .replace(/\]\]/g, '%>');
var ejsopts = { localsName: 'z' };
console.time('ejs compile');
for (var i = 0; i < n; ++i)
  ejscompile(ejstpl, ejsopts);
console.timeEnd('ejs compile');

var dotcompile = require('dot').template;
var dottpl = tpl;
var dotopts = {
  evaluate: /\[\[([\s\S]+?)\]\]/g,
  interpolate: /\[\[-([\s\S]+?)\]\]/g,
  encode: /\[\[=([\s\S]+?)\]\]/g,
  varname: 'z',
  strip: false
};
console.time('doT compile');
for (var i = 0; i < n; ++i)
  dotcompile(dottpl, dotopts);
console.timeEnd('doT compile');

// ---

var vars = {
  heading: 'This title will be truncated',
  content: `
    My life story, and I'm not kidding this time...
  `,
  alert: '<b>HI MOM!</b>'
};

var zupfn = zupcompile(tpl, zupopts);
console.time('zup render');
for (var i = 0; i < n; ++i)
  zupfn(vars);
console.timeEnd('zup render');

var ejsfn = ejscompile(ejstpl, ejsopts);
console.time('ejs render');
for (var i = 0; i < n; ++i)
  ejsfn(vars);
console.timeEnd('ejs render');

var dotfn = dotcompile(dottpl, dotopts);
console.time('doT render');
for (var i = 0; i < n; ++i)
  dotfn(vars);
console.timeEnd('doT render');
```