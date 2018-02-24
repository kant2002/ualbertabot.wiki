Bot supports following commands

## Debug

| Command | Configuration | Description |
| --- | -- | --- |
| draw health | DrawUnitHealthBars |  This commands toggle drawing of the health over the units |
| draw enemy | DrawEnemyUnitInfo | This commands toggle drawing information about enemy units. |
| draw boss search | DrawBuildOrderSearchInfo | This command toggles displaying of the BOSS search. |
| draw production | DrawProductionInfo | This toggles drawing of the production information. |
| draw building | DrawBuildingInfo | This commands toggle drawing information about buildings. |
| draw boss state | DrawBOSSStateInfo | This commands toggle drawing BOSS state. |
| draw reserved tiles | DrawReservedBuildingTiles | This commands toggle drawing information about reserved tiles. |
| draw resources | DrawResourceInfo | This commands toggle drawing information about resources. |
| draw worker | DrawWorkerInfo | This commands toggle drawing information about workers. |
| draw base tiles | DrawBaseTiles | This commands toggle drawing information tiles around bases. |

## Strategy

| Command | Description |
| --- | --- |
| set strategy XXX | Sets current strategy under which bot is running to XXX. This allow override bot behavoiur in late game |

## Micro
| Command | Configuration | Description |
| --- | -- | --- |
| set retreat threshold 0.0 | RetreatThreshold | Threshold for combat simulation score so the units start retreating |
| set squad update period 10 | SquadUpdateFramePeriod | Set squad orders update period in frames. By default 10. |
| set squad move threshold 100 | MoveTargetThreshold | Specify what distance required for unit to start moving in the initial order direction, if there no other commands currently available. By default 100. |
| set combat estimation `<strategy>` | CombatEstimationStrategy | Specify combat estimation strategy for the but. By default "sparcraft". possible could be "fap" |

## Combat Management

| Command | Configuration | Description |
| --- | -- | --- |
| toggle combat manager trace | TraceCombatManagerLogic | Toggle tracing of the Melee and Ranged managers to the combatmanager.txt file |



