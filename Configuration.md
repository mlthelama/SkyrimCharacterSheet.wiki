# General

The configuration files in the source are [here](https://github.com/mlthelama/SkyrimCharacterSheet/tree/dev/config)

`SkyrimCharacterSheet_Champion.json`, `SkyrimCharacterSheet_Faction.json`, `SkyrimCharacterSheet_Player.json` and `SkyrimCharacterSheet_Thane.json`
support additional configuration. For Example SkyrimCharacterSheet_Champion.json will be read, but if there is a SkyrimCharacterSheet_Champion_Nazeem.json
the configuration will be appended to the already read. It will not be overwritten.

`SkyrimCharacterSheet_Keys.json` and `SkyrimCharacterSheet_Menu.json` do NOT support additional files as configuration.

In the following parts, keys written in **BOLD** are required and _ITALIC_ for optional

## SkyrimCharacterSheet_Champion

    {
      "key": "azura",
      "name": "$ShowAzura",
      "mod": "Skyrim.esm",
      "quest_form": "0x00028AD6",
      "quest_stage_favor": [
        100
      ],
      "quest_stage_alternate": [
        110
      ]
    }

* **key** [string]: used for internal handling, will be translated to the correct enum if the name matches. for custom it can be freely chosen, except [those](https://github.com/mlthelama/SkyrimCharacterSheet/blob/dev/src/setting/data/champion_data.h#L8)
* **name** [string]: can be a $whatever string or just a plain string. $whatever it will require an entry in [translation file](https://github.com/mlthelama/SkyrimCharacterSheet/blob/dev/swf/Translations/SkyrimCharacterSheet_english.txt) (beware of the used format in that file)
* **mod** [string]: name of the modfile the quest can be read from (not overwritten, defined)
* **quest_form** [string]: the from id of the quest without the modindex
* **quest_stage_favor**[int array]: the quest stage that needs to be completed to count the quest as done 
* _quest_stage_alternate_[int array]: if the quest has alternate endings but is also finished. This example, got the black star not the white star.