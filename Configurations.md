# General Notes
For fields with nil, they will not be shown in the .json file. If you need to specify value in the field, add the field name followed by the value.

# BaseConfigs
## JSON File
The default json configuration for the models used in the mod should look like this

    BaseConfigs = {
        Badges = {
            FileName = "ShineCredits_PlayerBadges.json",
            MaxBadgeRows = 8
        },
        Credits = {
            FileName = "ShineCredits_PlayerCredits.json"
        },
        Levels = {
            FileName = "ShineCredits_PlayerLevels.json"
        }
    }

## Descriptions
**Badges**  
**FileName:** The filename whereby players' badges are mirrored from UserConfig.json and stored.
**MaxBadgeRows:** The maximum number of badge rows.

***

**Credits**  
**FileName:** The filename whereby players' credits are stored.

***

**Levels**  
**FileName:** The filename whereby players' Experience Points (XP) and Levels are stored.

# Config: Notification
## JSON Settings
The default json config for the notification system should look like this

    Notification =
    {
            Enabled = true,
            Message = {
                Default = "",
                MessageRGB = {255,255,255}
            },
            Sender = {
                DefaultName = "[Shine Credits]",
                NameRGB = {255,20,30}
            }

        }
    }

## Message
**Default:** The default text to display in any message  

**MessageRGB:** The default color of any chat message sent (Values are in {Red,Green,Blue})

## Sender
**DefaultName** The default name of the sender of any chat message sent. Used to identify the mod owner.

**NameRGB:** The default color of the name of the sender (Values are in {Red,Green,Blue})

# Config: Player Leveling
## JSON Settings
The default json config for the player leveling system should look like this

    PlayerLeveling =
    {
        Enabled = true,
        Formula = {
            PowerFactor = 1,
            CustomFormula = nil
        },
        Levels = {
            Minimum = 1,
            Maximum = 55,
            LevelBadgeNamePrefix = "level",
            LevelBadgeNameSuffix = nil,
            CustomLevelOrder = nil
        },
        Permissions = {
            SuspendLevelingForGroup = nil,
            AllowLevelingForGroup = nil
        },
        Notifications = {
            LevelChange = "Leveled to %s! (badge will be refreshed when map changes)"
        }
    }

## Formula
**CustomFormula:** Amount of credits to be accumulated to attain level x  
_Example - "x^2+500", leave nil to use the default exponential formula_  
_i.e. x^PowerFactor_

## Ranks
**Minimum:** The highest Level attainable. Must be a positive integer  

**Maximum:** The lowest Level attainable. Must be a positive integer  

**LevelBadgeNamePrefix:** String that precedes the Level number  
_Example - "level" would mean the badge name is "level1" for level 1 badge_  
_Leave nil to not use prefixes_  

**LevelBadgeNameSuffix:** String that follows the Level number  
Example - "level" would mean the badge name is "1level" for level 1 badge._  
_Leave nil to not use suffixes_  

**CustomRankOrder:** Specify the badges used in the order of  
_Example - {"heart", "weed", ... , "unicorn"}, where the leftmost badge is for level 1_  
_Leave nil to use the sequence generated using the parameters_  

## Permissions (Only 1 should be set)
**SuspendLevelingForGroup:** Specify groups where players in the group are suspended from leveling. Set nil to disable  

**AllowLevelingForGroup:** Specify groups where players in the group are allowed to level. Set nil to disable  