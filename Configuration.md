# General

The configuration files in the source are [here](https://github.com/mlthelama/SkyrimCharacterSheet/tree/dev/config)

`SkyrimCharacterSheet_Champion.json`, `SkyrimCharacterSheet_Faction.json`, `SkyrimCharacterSheet_Player.json` and `SkyrimCharacterSheet_Thane.json`
support additional configuration. For Example SkyrimCharacterSheet_Champion.json will be read, but if there is a SkyrimCharacterSheet_Champion_Nazeem.json
the configuration will be appended to the already read. It will not be overwritten.

`SkyrimCharacterSheet_Keys.json` and `SkyrimCharacterSheet_Menu.json` do NOT support additional files as configuration.

In the following parts, keys written in **BOLD** are required and _ITALIC_ for optional.

I suggest to check custom files first with a [json lint](https://jsonlint.com/) 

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

### champion object
* **key** [string]: used for internal handling, will be translated to the correct enum if the name matches. for custom it can be freely chosen, except [those](https://github.com/mlthelama/SkyrimCharacterSheet/blob/dev/src/setting/data/champion_data.h#L8)
* **name** [string]: can be just a plain string or $whatever it will require an entry in [translation file](https://github.com/mlthelama/SkyrimCharacterSheet/blob/dev/swf/Translations/SkyrimCharacterSheet_english.txt) (beware of the used format in that file)
* **mod** [string]: name of the modfile the quest can be read from (not overwritten, defined)
* **quest_form** [string]: the from id of the quest without the modindex
* **quest_stage_favor**[int array]: the quest stage(s) that needs to be completed to count the quest as done 
* _quest_stage_alternate_[int array]: if the quest has alternate endings but is also finished. This example, got the black star not the white star.

## SkyrimCharacterSheet_Faction.json

    {
      "key": "dark_brotherhood",
      "name": "$ShowDarkbrotherHood",
      "mod": "Skyrim.esm",
      "form_faction": "0x0001BDB3",
      "rank": [
        {
          "key": "assassin",
          "name": "$ShowAssassin"
        },
        {
          "key": "listener",
          "name": "$ShowListener",
          "quest": [
            {
              "mod": "Skyrim.esm",
              "form_quest": "0x0001EA59",
              "stages": [
                200,
                255
              ]
            }
          ]
        }
      ]
    },


### faction object
* **key** [string]: used for internal handling, will be translated to the correct enum if the name matches. for custom it can be freely chosen, except [those](https://github.com/mlthelama/SkyrimCharacterSheet/blob/dev/src/setting/data/faction_data.h#L21)
* **name** [string]: can be just a plain string or $whatever it will require an entry in [translation file](https://github.com/mlthelama/SkyrimCharacterSheet/blob/dev/swf/Translations/SkyrimCharacterSheet_english.txt) (beware of the used format in that file)
* **mod** [string]: name of the modfile the quest can be read from (not overwritten, defined)
* **form_faction** [string]: the from id of the faction without the modindex
* _rank_ [object array]: not required if the rank information is defined for the faction. In the following array ranks can be defined to set a name based on quests and stages

### rank object
the first entry is the default "rank" does not need a `quest` when the actor is in the faction 

* **key** [string]: can be freely chosen. I suggest an easy name, like in the examples
* **name** [string]: can be just a plain string or $whatever it will require an entry in [translation file](https://github.com/mlthelama/SkyrimCharacterSheet/blob/dev/swf/Translations/SkyrimCharacterSheet_english.txt) (beware of the used format in that file)
* _quest_ [object]: information about the quest that needs to be finished for the rank to set

### quest object
* **mod** [string]: name of the modfile the quest can be read from (not overwritten, defined)
* **form_quest** [string]: the from id of the quest without the modindex
* **stages** [int array]: the quest stage(s) that needs to be completed to count the quest as done 

## 