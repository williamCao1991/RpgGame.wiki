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
<img width="3723" height="1809" alt="erdplus(2)" src="https://github.com/user-attachments/assets/b817f865-555a-4f6a-9858-6d2824c3ab21" />


### Component Model: