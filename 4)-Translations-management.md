## In the source code

Erdapfel's js and jsx files contain strings that can be translated.
The source strings are in English.
We translate them in BR (breton), CA (catalan), DE (german), ES (spanish), FR (franch) and IT (italia).

Singular strings are used like this:

```
const { _ } = useI18n();
_('string', 'context')
```

Plural strings are used like this:

```
const { _n } = useI18n();
_n('%d item', '%d items', itemCount, 'context')
```

## In Poedit

Once the source strings have been pushed and merged on the main (master) branch, they can be translated using [Poedit](https://poedit.net/).

### Poedit configuration

TODO


### Translating

- Fill all the blanks in the PO files (except en.po) using your native tongue or [DeepL](https://www.deepl.com/fr/translator)
- Create a branch with these edits, push the updated PO files, and open a Pull Request on Github
- A teammember will merge the PR.
