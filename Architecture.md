### Data Table:
| ****Model Name**** | ****Fields**** |
| :-- | :--: |
| Player | class[type], name[str], health[int], sprite[img], item[list], playerAchievements[Achievements] |
| Enemy | name[str], sprite[img], health[int], stats[list], enemyType[int] |
| Map | sprites[img], encounter[fit], items[list], itemPos[list], playerPos[list], npcLocation[list], bossLocation[list] |
| NPC | Name[str], sprite[img], description[str] |
| Save Data | playerData[player], mapData[map] |
| Items | name[str], sprite[img], description[str] |
| Music/SFX | musicTrack[media], soundEffects[media] |
| Achievement | Title[str], completion[bool], Dsescription[str] |
| Classes | stats[list], className[str], unlockable[items], unlockableStatus[bool], sprite[img], skillCheck[func] |

### Entity Relationship Diagram (ERD):
<img width="720" height="480" alt="erdplus(3)" src="https://github.com/user-attachments/assets/6d8f1698-0aa8-448d-a974-23c438334580" />



### Component Model:
![C4 Component Diagram](https://github.com/user-attachments/assets/6c7199c7-47d4-489d-ba69-bec12442ab78)
