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
<img width="2745" height="1809" alt="ERD_CSC450" src="https://github.com/user-attachments/assets/fd1c8c10-9574-41a6-b12c-27b4def95832" />

### Component Model: