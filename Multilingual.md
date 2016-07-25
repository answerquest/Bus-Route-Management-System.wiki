Multilingual support : to discuss language tool : specific to PHP
Different strategies:
1. Just have 2 languages, default English & Marathi, so each text input has an -EN and -MR field.
2. At system-wide level we define the languages we are using, keep a language switcher, and systems takes text/descr field input in that language. Keep a default for fallback in case text hasn't been entered for a lang. eg: gTranslate plugin in wordpress. At view side also, there would be a language switcher.