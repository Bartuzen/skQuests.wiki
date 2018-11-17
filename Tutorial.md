# How to Use skQuests

It's usage is simple. Only thing you should do is to edit `quests.yml` in `skQuests` folder. Here, I will explain you how to edit it.
First we need to create a category.

```yaml
category1:
```

This is category's ID. This is no way shown in game but quests are saved with that ID.
Now we will set this category's name, desc and icon (item that will be shown on GUI).

```yaml
category1:
    name: First Category
    desc: First Category!
    icon: stone
 ```

With this code we set categorys name, desc and icon. Name and icon are required, desc is options.
Now it is time to add some quests.

```yaml
category1:
    name: First Category
    desc: First Category!
    icon: stone
    quests:
        quest1:
```
		
We created our first quest. We will add other quests under `quests` tag just like this one. Now time to finish the quest.

```yaml
category1:
    name: First Category
    desc: First Category!
    icon: stone
    quests:
        quest1:
            type: retrieve
            name: First Quest
            desc: This is your first quest!
            icon: diamond
            requirements:
                - 1 diamond as 1 Diamond
            complete:
                commands:
                    - command %player%
                items:
                    - 1 dirt as 1 Dirt
                money: 100
```

**Type:** Quest type. Available types:
- retrieve
- break
- kill

**Name:** Quest's name. Required.  
**Desc:** Quests desc. Optional.  
**Requirements:** Required things to finish quest. Optionally you can change item's name in desc after "as" just like in the example.  
**Complete:** Things that will happen after completing quest. All optional.  
- commands: Execute command from console. %player% is player, %id% is quest is (example: category1.quest1).
- items: Items that will be given to player. "as" system works just like "requirements".
- money: Money that will be given to player.

We created our first quest. Now I will create an other quest to show you a new feature.

```yaml
category1:
    name: First Category
    desc: First Category!
    icon: stone
    quests:
        quest1:
            type: retrieve
            name: First Quest
            desc: This is your first quest!
            icon: diamond
            requirements:
                - 1 diamond as 1 Diamond
            complete:
                commands:
                    - command %player%
                items:
                    - 1 dirt as 1 Dirt
                money: 100
        quest2:
            type: retrieve
            name: 2. Quest
            desc: 2. Quest
            icon: grass
            quests:
                - category1.quest1
            requirements:
                - 1 dirt as 1 Dirt
            complete:
                items:
                    - 10 stone as 10 Stone
```

As extra, you will see "quests" tag here. You can type quest that should be completed for opening that quest here. Used as "category.quest" (without quotes).
I explained everything about creating quests. Here is an example YAML with all features used:
```yaml
category1:
    name: First Category
    desc: First Category!
    icon: stone
    quests:
        quest1:
            type: retrieve
            name: First Quest
            desc: This is your first quest!
            icon: Diamond
            requirements:
                - 1 diamond as 1 Diamond
            complete:
                commands:
                    - command %player%
                items:
                    - 1 dirt as 1 Dirt
                money: 100
        quest2:
            type: retrieve
            name: 2. Quest
            desc: 2. Quest
            icon: grass
            quests:
                - category1.quest1
            requirements:
                - 1 dirt as 1 Dirt
            complete:
                items:
                    - 10 stone as 10 Stone
        quest3:
            type: break
            name: 3. Quest
            desc: 3. Quest
            icon: birch wood planks
            requirements:
                - 10 dirt as 10 Dirt
            complete:
                items:
                    - 10 stone as 10 Stone
        quest4:
            type: kill
            name: 4. Quest
            desc: 4. Quest
            icon: rotten flesh
            requirements:
                - 3 zombie as 3 Zombie
            complete:
                items:
                    - 10 stone as 10 Stone
```