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
<br>
<br>
### Entity Relationship Diagram (ERD):
<img width="2560" height="1440" alt="ERD_CSC450" src="https://github.com/user-attachments/assets/62b41fbf-9a33-4a0b-aa52-f392a0d8a529" />

### Component Model: