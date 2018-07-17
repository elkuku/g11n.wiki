At a very minimal do the following:

1. Create a composer project
1. Add the library
1. Create a `/test.php` file at the root of your repository (for demo purpose)
1. Create the directories `/someDir/someExtension/g11n/de-DE`
1. Create a language file `de-DE.someExtension.po` (see screen shot)
1. Create a `/cache` directory

![files-2](https://user-images.githubusercontent.com/33978/41873132-b88f4572-7889-11e8-92d3-d802d03e7e72.png)

#### `test.php`

```php
#!/usr/bin/env php
<?php

use ElKuKu\G11n\G11n;
use ElKuKu\G11n\Support\ExtensionHelper;

include 'vendor/autoload.php';

// Set the language cache directory
ExtensionHelper::setCacheDir('cache');

// Set the language path(s)
ExtensionHelper::addDomainPath('someName', 'someDir');

// Set the current language
G11n::setCurrent('de-DE');

// Do a check here if you are in dev mode
if (true /* dev mode */)
{
    ExtensionHelper::cleanCache();
}

// Load the language file(s)
G11n::loadLanguage('someExtension', 'someName');

echo g11n3t('Hello test');
```

#### `de-DE.someExtension.po`

```po
msgid ""
msgstr ""
"Language: de-DE\n"

msgid "Hello test"
msgstr "Hallo Test"
```

Run the script.

```
$ ./test.php
Hallo Test
```
The output should be: `Hallo Test`

**Note** that language files will be parsed and cached, so you have to run the command

```php
ExtensionHelper::cleanCache();
```

To see the changes.

Read about some more [[advanced Usage|Advanced-usage]].
