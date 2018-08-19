Modern web pages usually are made not only with PHP, so G11n has a subproject at

* https://github.com/elkuku/g11n-js

Just place your javascript language files at the same location as your PHP language files and add a suffix `.js` like `someExtension.js.po` and G11n will process them for Javascript usage.

## Installation

    npm i g11n-js

## Methods
Two method are provided:

```javascript
function g11n3t(original, [parameters])
```
For simple strings

```javascript
function g11n4t(singular, plural, count, [parameters])
```
For pluralized strings

## Integration
Currently we are *working* on two forms of integration:

### 1. Module loaders (recommended?)
Just `require` the methods you need:
```javascript
const g11n3t = require('g11n-js').g11n3t
const g11n4t = require('g11n-js').g11n4t
```
To load the language strings you can include an element in your HTML page
```html
<span id="g11n-setup" data-g11n-setup='<?php echo G11n::getJavaScriptJson() ?>'></span>
```
If you use Twig and have installed the Symfony bundle use
```twig
<span id="g11n-setup" data-g11n-setup='{{ getG11nJavascriptJson() }}'></span>
```
This way you can load it from Javascript **after the page has loaded**
```javascript
const g11n = require('g11n-js/dist/mloader-g11n')

$(function() {
  g11n.loadJsonData($('#g11n-setup').attr('data-g11n-setup'))
});
```

### 2. The "old fashioned" way (to be deprecated?)
Add this to your HTML code
```html
<script src="g11n-js/dist/g11n-pack.js"></script>

<script><?php echo G11n::getJavaScript() ?></script>
```
Adjust your path in the first line.

In the second line G11n will output the translated strings.

## Usage
```javascript
document.write(g11n3t('Hello test'));

for (i = 0; i < 4; i++) {
    document.write(g11n4t(
        'There is one monkey in the box.',
        'There are %d monkeys in the box.',
        i
    ).replace('%d', i));
}

```
Suppose you have a german language file like this
```po
msgid "Hello test"
msgstr "Hallo Test"

msgid "There is one monkey in the box."
msgid_plural "There are %d monkeys in the box."
msgstr[0] "Es ist ein Affe in der Schachtel."
msgstr[1] "Es sind %d Affen in der Schachtel."
```
Your output would be
```
Hallo Test

Es sind 0 Affen in der Schachtel.
Es ist ein Affe in der Schachtel.
Es sind 2 Affen in der Schachtel.
Es sind 3 Affen in der Schachtel.
```

Note that you can also use [[parameters|Advanced-Usage#parameters]] in Javascript. Just use a hash instead
```javascript
g11n3t('Hello %param% test', {'%param%': 'ACME'})
```