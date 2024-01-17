1. `I receive 403 error`.  - 99% that this is the audio issue. Cloudflare prevents you from downloading audio from your IP address. Possible solutions:

* If you don't need audio - uncheck the `Download audio` checkbox
* Try to use your mobile phone network connection 
* Try to check the `Skip errors` checkbox (It's possible that your final deck will not have audio)
* Take a look at the [discussion](https://github.com/sviatoslav-lebediev/anki-quizlet-importer-extended/discussions/156)

2. `I can't download a deck even with the checked 'Skip errors'.`
* Try to use an [HMTL mode](https://vimeo.com/830860191) and uncheck the `Download audio` checkbox

3. `Can I download a private deck` ?
* Yes, but you need to use the [HMTL mode](https://vimeo.com/830860191)

4. `How to fix an error with KeyError: 'BackText' or KeyError: 'FronText' text?
* You should not edit a `Basic Quizlet Extended` note type. This is the add-on system note type, which uses this note type during the import. Try to rename that note type, and the add-on will re-create it. [More info](https://github.com/sviatoslav-lebediev/anki-quizlet-importer-extended/issues/103#issuecomment-1629578103)

5. `I can't download a link like this ` [https://quizlet.com/_cccccc?x=1jqt&i=00000](https://quizlet.com/_cccccc?x=1jqt&i=00000)
* The add-on doesn't support a short links format. Try to open this link in a browser and use the final link