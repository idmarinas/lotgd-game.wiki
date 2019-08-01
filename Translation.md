# Translations files
In folder `data/translation` go all the translation files for the different languages following the following structure:
-   Used `.yaml` files to store translations.
    -   Files are in `data/translation/[LOCALE]/[SCOPE]/[DOMAIN].yaml` This is de main structure.
        -   `[LOCALE]` It's a folder with the name of the location. The game uses by default languages with two characters. Example "en", "es", "fr"...
        -   `[SCOPE]` It's a folder with name for a scope of file.
            -   > You can look at the other folders created to get an idea of how they are used. It is mainly for organization and identification of the translation file.
        -   `[DOMAIN]` It is the name of the file with the extension `.yaml`
        -   By default have six scopes:
            -   `app` This is where the translation files from main of game.
            -   `module` This is where the translation files are stored in the modules.
            -   `navigation` This is where the translation files from the navigation menu are stored.
            -   `page` This is where the translation files from the main pages are stored.
            -   `partial` This is where the translation files from partials (Example, deathmessages, taunts).
            -   `popup` This is where the translation files from popup text.
    -   The translations are automatically loaded by the translation factory.
        -   It is possible to have more scopes besides `page`, `module` ... but remember the structure of the folder `translation`.
    -   In addition, scopes can be nested to better organize translation files. Example:
        -   You can use this text domain in your module: `module-village-navigation`, which would be equivalent to the file `data/translation/[LOCALE]/module/village/navigation.yaml`
        -   `[LOCALE]` is the code of the language to be translated, according to the default language and the language chosen by the user.

-   Example of use of Translator system
    > `\LotgdTranslator::t('key.key2.key3', ['params' => 'that you need for translation'], 'page-home', 'en')`
    - The last parameter (language) `en` is optional, by default the translation system uses the default language that is configured.

-   Example for `yaml` file:
    >     The scheme used is:
    >          key:
    >              key2:
    >                  key3: 'value'
    >              key4:
    >                  - 'value1'
    >                  - 'value2'
    >              key5:
    >                  0: 'value3'
    >                  1: 'value4'
    >              key6:
    >                  '0': 'value5'
    >                  '1': 'value6'
    >              key7:
    >                  '00': 'value7'
    >                  '01': 'value8'
    >
    >     Becomes:
    >          'key.key2.key3' => 'value',
    >          'key.key4' => [
    >             0 => 'value1',
    >             1 => 'value2'
    >          ],
    >          'key.key5' => [
    >             0 => 'value3',
    >             1 => 'value4'
    >          ],
    >          'key.key6' => [
    >             0 => 'value5',
    >             1 => 'value6'
    >          ],
    >          'key.key7.00' => 'value7',
    >          'key.key7.01' => 'value8',
