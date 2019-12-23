## Translate ##

1. Locate the translation files in the seafile-server-lastest/seahub/ directory:

  `For Seahub: /media/assets/scripts/i18n/<lang-code>/djangojs.js`
  `For Markdown editor: /media/locales/<lang-code>/seafile-editor.json`
  `For example, if you want to edit the Russion translation, you find the two files in /seafile-server-latest/seahub/media/assets/scripts/i18n/ru/djangojs.js and /seafile-server-latest/seahub/media/locales/ru/seafile-editor.json.`
  `If there is no translation for your language, create a new folder matching your language code and copy-paste the contents of another language folder in your newly created one. (Don't copy from the 'en' folder because it does not contain the strings to be translated.)` 

2. Edit the files using an UTF-8 editor

  `Non-ASCII-characters in the djangojs.js file need to be represented by their UTF-8 hexadecimal character code; you can use all UTF-8 supported characters in the seafile-editor.json. `

3. Save your changes. 

4. (Only necessary when you created a new language code folder) Add a new entry for your language to the language block in the /seafile-server-latest/seahub/seahub/settings.py file and save it.

5. Restart Seahub to load changes made in the djangojs.js file; reload the Markdown editor to check your modifications in the seafile-editor.json file.

## Submit Translation ##

Please submit translations via Transifex: https://www.transifex.com/projects/p/seahub/

Steps:

1. Create a free account on Transifex (https://www.transifex.com/).

2. Send a request to join the language translation.

3. After accepted by the project maintainer, then you can upload your file or translate online.