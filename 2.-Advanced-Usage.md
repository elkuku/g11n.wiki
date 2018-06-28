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
Try this:
```php
for ($count = 0; $count < 4; $count++) {
    echo sprintf(
            g11n4t(
                'There is one monkey in the box.',
                'There are %d monkeys in the box.',
                $count
            ),
            $count
        );
}
```
Add to your language file
```po
msgid "There is one monkey in the box."
msgid_plural "There are %d monkeys in the box."
msgstr[0] "Es ist ein Affe in der Schachtel."
msgstr[1] "Es sind %d Affen in der Schachtel."
```
The output should be
```
Es sind 0 Affen in der Schachtel.
Es ist ein Affe in der Schachtel.
Es sind 2 Affen in der Schachtel.
Es sind 3 Affen in der Schachtel.
```

You can also use named parameters with pluralization.
 
#### See also
* [Information on pluralization](https://www.gnu.org/savannah-checkouts/gnu/gettext/manual/html_node/Plural-forms.html)
* [translating plurals](https://www.gnu.org/software/gettext/manual/html_node/Translating-plural-forms.html)

# Note
This functionality is also available in Javascript.
