============================================================================
# sc_playerleveling.lua
============================================================================
## Formula
CustomFormula: Amount of credits to be accumulated to attain level x
      Example - "x^2+500", leave nil to use the default exponential formula
                i.e. x^PowerFactor

## Ranks
Minimum: The highest Level attainable. Must be a positive integer

Maximum: The lowest Level attainable. Must be a positive integer

LevelBadgeNamePrefix: String that precedes the Level number
      Example - "level" would mean the badge name is "level1"
                for level 1 badge
                Leave nil to not use prefixes

LevelBadgeNameSuffix: String that follows the Level number
      Example - "level" would mean the badge name is "1level"
                for level 1 badge
                Leave nil to not use suffixes

CustomRankOrder: Specify the badges used in the order of
      Example - {"heart", "weed", ... , "unicorn"}, where the leftmost
                badge is for level 1
                Leave nil to use the sequence generated using the parameters

## Permissions (Only 1 should be set)

      SuspendLevelingForGroup: Specify groups where players in the group are
          suspended from leveling. Set nil to disable

      AllowLevelingForGroup: Specify groups where players in the group are
          allowed to level. Set nil to disable