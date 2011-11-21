The template for translators to use when making or updating a translation of Omeka is currently called `Omeka.pot`, and lives in the root of the i18n branch.

To regenerate this file and pick up the latest strings and locations, you need the GNU gettext package, specifically the `xgettext` program. If you want the file to be completely regenerated, Omeka.pot should be a blank file before you run this command.

```
find . -iname "*.php" -print0 -o -iname "*.phtml" -print0 | xargs -0 xgettext -L php --from-code=utf-8 -k__ --flag=__:1:pass-php-format --copyright-holder="Roy Rosenzweig Center for History and New Media" --package-name=Omeka --package-version=1.5-dev --msgid-bugs-address=omeka-dev@googlegroups.com -j -o Omeka.pot -F
```