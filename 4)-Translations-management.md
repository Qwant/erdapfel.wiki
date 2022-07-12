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

- Disable MO file generation: File > Settings > disable the MO checkbox

![](https://user-images.githubusercontent.com/1225909/153230698-603c81b0-242a-424e-b77d-d9036c58036c.png)

- Add the *xgettext* `--no-location` parameter in Translation > Settings > Translation Properties > Advanced Extraction Settings

![Screenshot_2022-07-12_11-47-32](https://user-images.githubusercontent.com/1173464/178462628-52b2e91e-296b-4cad-b3c2-4cee7865628c.png)

- Check the paths in Translation > Settings > Paths
The correct paths are: /src, /views, /public/build/javascript/bundle.js and /public/build/javascript/map.js
(they should already be correct, if not you can select the correct folders again)

![](https://user-images.githubusercontent.com/1225909/153232236-4c70ab6b-60e7-4dce-a877-75ecbcc9d5df.png)

- Update the PO file by clicking "Update from the code":

![](https://user-images.githubusercontent.com/1225909/153233138-eef493c1-507a-406d-9d97-345b20d5fe91.png)

### Translating

- Show the untranslated strings first using the Display > "Errors first" / "Untranslated first" options:

![](https://user-images.githubusercontent.com/1225909/153234012-2997e746-7007-4416-b524-2dfaffef1c34.png)

- Fill all the blanks in the PO files (except en.po) using your native tongue or [DeepL](https://www.deepl.com/fr/translator)
- Create a branch with these edits, push the updated PO files, and open a Pull Request on Github
- A teammember will merge the PR.
