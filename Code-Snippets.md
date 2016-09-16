
## Contributors

``` javascript
{
  "contributors": [
    "Benjamin Lupton <b@lupton.cc> (http://balupton.com)",
    "Peter Flannery (https://github.com/pflannery)",
    "Rob Loach <robloach@gmail.com> (http://robloach.net)",
    "Zearin (https://github.com/Zearin)",
    "vsopvsop (https://github.com/vsopvsop)",
    "Shahar Or <mightyiampresence@gmail.com> (http://mightyi.am)"
  ],
}
```

``` markdown

<h3>Contributors</h3>

These amazing people have contributed code to this project:

<ul><li><a href="http://balupton.com">Benjamin Lupton</a> — <a href="https://github.com/bevry/projectz/commits?author=balupton" title="View the GitHub contributions of Benjamin Lupton on repository bevry/projectz">view contributions</a></li>
<li><a href="https://github.com/pflannery">Peter Flannery</a> — <a href="https://github.com/bevry/projectz/commits?author=pflannery" title="View the GitHub contributions of Peter Flannery on repository bevry/projectz">view contributions</a></li>
<li><a href="http://robloach.net">Rob Loach</a> — <a href="https://github.com/bevry/projectz/commits?author=RobLoach" title="View the GitHub contributions of Rob Loach on repository bevry/projectz">view contributions</a></li>
<li><a href="https://github.com/Zearin">Zearin</a> — <a href="https://github.com/bevry/projectz/commits?author=Zearin" title="View the GitHub contributions of Zearin on repository bevry/projectz">view contributions</a></li>
<li><a href="https://github.com/vsopvsop">vsopvsop</a> — <a href="https://github.com/bevry/projectz/commits?author=vsopvsop" title="View the GitHub contributions of vsopvsop on repository bevry/projectz">view contributions</a></li>
<li><a href="http://mightyi.am">Shahar Or</a> — <a href="https://github.com/bevry/projectz/commits?author=mightyiam" title="View the GitHub contributions of Shahar Or on repository bevry/projectz">view contributions</a></li></ul>

<a href="https://github.com/bevry/projectz/blob/master/CONTRIBUTING.md#files">Discover how you can contribute by heading on over to the <code>CONTRIBUTING.md</code> file.</a>

<!-- /BACKERS -->
```

## Compilation

ES5:

``` javascript
var items = ['a', 'b', 'c']
for ( var i = 0, item; i < items.length; i++ ) {
    item = items[i]
    console.log(item)
}
```

CoffeeScript:

``` coffee
items = ['a', 'b', 'c']
for item in items
    console.log(item)
```

CoffeeScript Compiled:

``` javascript
var i, item, items, len;

items = ['a', 'b', 'c'];

for (i = 0, len = items.length; i < len; i++) {
  item = items[i];
  console.log(item);
}
```

ES6:

``` javascript
var items = ['a', 'b', 'c']
for ( var item of items ) {
    console.log(item)
}
```

Babel:

``` javascript
'use strict';

var items = ['a', 'b', 'c'];
var _iteratorNormalCompletion = true;
var _didIteratorError = false;
var _iteratorError = undefined;
try {
    for (var _iterator = items[Symbol.iterator](), _step; !(_iteratorNormalCompletion = (_step = _iterator.next()).done); _iteratorNormalCompletion = true) {
        var item = _step.value;
        console.log(item);
    }
} catch (err) {
    _didIteratorError = true;
    _iteratorError = err;
} finally {
    try {
        if (!_iteratorNormalCompletion && _iterator.return) {
            _iterator.return();
        }
    } finally {
        if (_didIteratorError) {
            throw _iteratorError;
        }
    }
}
```



## Add editions

``` javascript
{
  "main": "es2015/index.js",
  "browser": "es2015/index.js",
  "scripts": {
    "setup": "npm install",
    "clean": "rm -Rf ./docs ./es2015",
    "compile": "npm run compile:es2015",
    "compile:es2015": "babel ./source --out-dir ./es2015 --presets es2015",
    "meta": "npm run meta:projectz",
    "meta:projectz": "projectz compile",
    "prepare": "npm run compile && npm run test && npm run meta",
    "release": "npm run prepare && npm run release:publish && npm run release:tag && npm run release:push",
    "release:publish": "npm publish",
    "release:tag": "git tag v$npm_package_version -a",
    "release:push": "git push origin master && git push origin --tags",
    "pretest": "npm run test:eslint && npm run test:flow",
    "test:eslint": "eslint ./source",
    "test:flow": "flow check",
    "test": "node ./es2015/test.js"
  },
}
```

## Add editions standard

``` javascript
{
  "editions": [
    {
      "description": "Source + ESNext + Require + Flow Type Comments",
      "entry": "source/index.js",
      "directory": "source",
      "syntaxes": [
        "javascript",
        "esnext",
        "require",
        "const",
        "let",
        "flow type comments"
      ]
    },
    {
      "description": "Babel Compiled + ES2015 + Require",
      "entry": "es2015/index.js",
      "directory": "es2015",
      "syntaxes": [
        "javascript",
        "es2015",
        "require"
      ]
    }
  ],
}
```