Modern web pages usually are made not only with PHP so G11n has a subproject at

* https://github.com/elkuku/g11n-js

Just place your javascript language files at the same location as your PHP language files and add a suffix `.js` like `someExtension.js.po` and G11n will process them for Javascript usage.

## Methods
Two method are provided:

### g11n3t
```javascript
function g11n3t(original)
```
For simple strings

### g11n4t
```javascript
function g11n4t(singular, plural, count)
```
For pluralized strings

## Javascript
Add this to your HTML code
```php
<script src="g11n-js/dist/g11n-pack.js"></script>

<script><?php echo G11n::getJavaScript() ?></script>
```
Adjust your path in the first line.

In the second line G11n will output the translated strings.

## Usage
```javascript
g11n3t('Hello test');

for (i = 0; i < 4; i++) {
    document.write(g11n4t(
        'There is one monkey in the box.',
        'There are %d monkeys in the box.',
        i
    ).replace('%d', i));
}

```