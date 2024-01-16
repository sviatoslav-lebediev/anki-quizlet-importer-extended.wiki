## Audio download requires a license key (it's free until this feature is in beta)

* Audio fix discussion https://github.com/sviatoslav-lebediev/anki-quizlet-importer-extended/discussions/156

### Steps that you need to take to enroll in beta testing

1. Send an email to moro.programme@gmail.com and ask for a key (please add [key request] to the title)
2. When you receive a key add it to the add-on config. Open `Tools/Add-ons` and add a config object
```json
{
    "cookies": "",
    "license": "YOUR_KEY",
    "qlts": ""
}
```
   
![image](https://github.com/sviatoslav-lebediev/anki-quizlet-importer-extended/assets/19693768/a700da6f-71d0-47d1-ba36-7f7e7fea7f30)

3. Save
4. Try to import a deck with audio


### !!! It looks like each time when you update to the latest add-on version it can reset a config. You just need to set your key again. !!!