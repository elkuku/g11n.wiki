## Parameters
```php
function g11n3t(string $original, array $parameters = []) : string
```
You can use named parameters in translatable strings like
```php
// Use parameters
echo g11n3t('The %company% headquarter', ['%company%' => 'ACME']);
```
Modify your language file
```po
msgid "The %company% headquarter"
msgstr "Das %company% Hauptquartier"
```
and run...

    Das ACME Hauptquartier
## Pluralisation

```php
function g11n4t(string $singular, string $plural, int $count, array $parameters = []) : string
```

[Information on pluralization](https://www.gnu.org/savannah-checkouts/gnu/gettext/manual/html_node/Plural-forms.html)

[translating plurals](https://www.gnu.org/software/gettext/manual/html_node/Translating-plural-forms.html)

