# Table of Contents
* [Introduction](#introduction)
* [Tutorial to Using Citadel](#tutorial-to-using-citadel)
  * [Change Reinforcement Groups](#change-reinforcement-groups)
  * [Group Types](#group-types)
    * [Private](#private)
    * [Public](#public)
    * [Group Nesting](#group-nesting)
      * [Supergroups](#supergroups)
      * [Subgroups](#subgroups) 
* [Group Management](#group-management)
  * [Listing Groups](#listing-groups)
  * [PlayerTypes](#playertypes)
    * [Permissions Breakdown](#permissions-breakdown)
    * [Editing PlayerType Permissions](#editing-playertype-permissions)
  * [Adding People to a Group](#adding-people-to-a-group)
    * [Joining a Group](#joining-a-group)
    * [Leaving a Group](#leaving-a-group)
    * [Transferring a Group](#transferring-a-group)
  * [Removing People from a Group](#removing-people-from-a-group)
  * [Listing all Moderators or Members of a Group](#listing-all-moderators-or-members-in-a-group)
  * [Password Protected Groups](#password-protected-groups)   
  * [Merging Groups](#merging-groups)
  * [Disabling or Deleting Groups](#disabling-or-deleting-groups)
* [Insecure Mode](#insecure-mode)
* [Cleaning Reinforcement Grief With Acid Blocks](#cleaning-reinforcement-grief-with-acid-blocks)
  * [Warm-Up Time](#warm-up-time)
* [Non Reinforceable Blocks](#non-reinforceable-blocks)
  * [Reinforcing crops](#reinforcing-crops)
* [List of Commands](#list-of-commands)

#Introduction

Citadel allows you to make blocks difficult to break. When a block is reinforced, it must be broken many times before it is destroyed. The owner can bypass this, and can allow specific players to bypass it as well. There are three materials you can reinforce with: stone, iron ingots, and diamonds. The more expensive the material, the stronger the reinforcement, making it more difficult for griefers to break. You can reinforce almost any block. 

| Material      | Block Breaks  |
| ------------- |-------------  | 
| Stone         | 25            |
| Iron          | 250           |
| Diamond       | 1800          |

You can reinforce almost any block that already has no reinforcements. A block can only possess one reinforcement. You can't reinforce a block with 72 stone to make it require 1800 breaks. You can reinforce almost all blocks. For a list of blocks that are not reinforceable see [non reinforceable Blocks](#non-reinforceable-blocks).

> **Note:** TNT only counts as one break on a reinforced block, but it does have area of effect damage so it does one block break on multiple blocks. Regardless, TNT is rather weak and too expensive to waste on griefing.

> **Note:** Fire will destroy one reinforcement before it dies.

# Tutorial to Using Citadel

Before reinforcing, you will need to create a group. Citadel uses [NameLayer](https://github.com/Civcraft/NameLayer) groups, but we will go over it here.

* Type `nlgc group-name private` to create a group that you can add reinforcements to that is also private. A private group means that only members of the group can access it. Creating the group makes you the group owner.
* Type `/ctr group-name` in chat and left or right click the block with stone, iron, or diamond in hand to reinforce it.
* Type `/ctf group-name` in chat with stone, iron, or diamond in hand then right click to place blocks. This reinforces blocks as you place them for your convenience.
* Type `/cti` in chat and punch a block to check if a block is reinforced.
* Type `/ctb` in chat and and break the block to remove the reinforcement. 
* Type `/cto` in chat to turn off citadel mode, allowing you to access blocks normally.

> **Note:** When breaking a reinforced block, the breaks do not count against your tool health. For example: If I completely break a stone reinforced cobblestone block then only one break is counted against the pickaxe. Your client may show that the tool has taken more damage, but by **right-clicking** with the tool in hand, the health will refresh.

## Change Reinforcement Groups
You can also change the group that existing reinforcements are on to another group long as you have the block BLOCKS permission (moderator or above) by using `/ctr group-name` and right clicking on the block. You don't need any reinforcement materials as it costs nothing to change groups.

## Group Types

### Private

Type `nlgc group-name private` to create a group that you can add reinforcements to that is also private. A private group means that only members of the group can access it. Creating the group makes you the group owner.

Private groups restrict access to those who are members of the group and have the permissions for them.

### Public

All the above is all fine and dandy, but what if you want to make a mailbox?

The mailbox needs to be reinforced so a griefer can't break it easily, but publicly accessible. Adding everyone in the city to my personal mailbox group is too cumbersome. The solution is **publicly** reinforce it.

Type `/nlgc group-name public` to create a public group. This will allow anyone to access the container while not allowing them to bypass reinforcements if they try to break the container.

### Group Nesting
TODO: Feature not implemented yet

#### Supergroups
TODO: Feature not implemented yet

#### Subgroups
TODO: jawa is a jerk

# Group Management

## Listing Groups

Type `/nlgl page-number` to list groups you are on.

## PlayerTypes

PlayerTypes are the ranks in a citadel group. Owner is the highest rank and member the lowest. Owners have all permissions and can always edit permissions for other groups (even if they try to remove perms permission from owners).

1. Owner - DOORS, CHESTS, BLOCKS, ADMINS, MODS, MEMBERS, PASSWORD, SUBGROUP, PERMS, DELETE, MERGE LIST_PERMS, TRANSFER, CROPS
2. Admins - DOORS CHESTS BLOCKS MODS MEMBERS PASSWORD LIST_PERMS CROPS
3. Moderators - DOORS CHESTS BLOCKS MEMBERS CROPS
4. Members - DOORS CHESTS
5. Subgroup - TODO

### Permissions Breakdown

|Permission Name|Function|
|---|-------|
|DOORS|Can open and close reinforced doors|
|CHESTS|Can open and close reinforced chests|
|BLOCKS|Can reinforce blocks to the group or bypass existing reinforced blocks|
|ADMINS|Can add or remove admins|
|MODS|Can add or remove mods|
|MEMBERS|Can add or remove members|
|PASSWORD|Can add or remove password to the group|
|SUBGROUP|Can add subgroup|
|PERMS|**Warning:** Can modify the permissions a PlayerType has|
|DELETE|Can delete the group|
|JOIN_PASSWORD|Can specify which PlayerType a player will be, when they join with a password|
|MERGE|Can merge groups with another group they have MERGE permissions on|
|LIST_PERMS|Can list the permissions of any PlayerType|
|TRANSFER| Can transfer the group from one OWNER to another person. Does not affect other owners on the group|
|CROPS|Allows access to reinforced crops|

>**Note:** An owner can always edit permissions, even if they remove perms permission for playertype owners. 

### Editing PlayerType Permissions

You can list the permissions of a PlayerType with `/nlglp group-name`.

To add a permission to a PlayerType type `nlgmp group-name add PlayerType permission-name`. 

You can also remove a permission from a PlayerType with `/nlgmp group-name remove PlayerType permission-name`.

>**Example:** `/nlgmp Dr_Jawa_Farm add members crops
>
>This will allow members on the group to harvest crops that are reinforced to this group.

## Adding People to a Group

In order to add someone to a group you must invite them _and_ specify their rank/permission level (member, mod, admin, or owner).

Type `/nlgip group-name player-type player-name` to invite someone to the group. 

### Joining a group

The invited player will have to type `/nlga group-name` to accept the invitation. 

### Leaving a group

TODO: Feature not implemented yet

### Transferring a Group

If you own a group and would like to transfer ownership type `/nlgt group-name player-name` and it will transfer your ownership to that person. If there are multiple owners, then the other owners will not be affected.

## Removing People from a Group

Use `/nlgrm group-name player-name` to remove someone from the group.

## Listing People in a Group

You can list the people in a group with `/nlglm group-name` or you could can show a specific player type with `/nlglm group-name player-type`.

## Password Protected Groups

Though restricting access through a private group is safer, it may not always be very convenient. An alternative is to make a create private group with a password. Instead of manually adding people to the group, you give your friend a password and they add themselves to the group.

Type `/nlgc group-name private password123` to create a group with a password

Type `/nlgj group-name password123` to join a passworded group.

> **Note:** Password groups are very insecure, but work great with [ItemExchange](https://github.com/gmlaxfanatic/ItemExchange). Using ItemExhange, you can setup shops with that offer reduced prices for people in a group. You can use the group password as a promotion code so that those interested can enjoy a reduced price, while you enjoy increased business. TODO: Explain how to do this. Jawa is a jerk.

## Merging Groups

If you have multiple groups you would like to merge than you can do so with `/nlgm group-one group-to-merge-into-group1`.

## Disabling or Deleting Groups
If you would like to temporarily disable a group, then type `/nldg group-name`. To enable the group again, type `nldg group-name` to toggle it. Any reinforcements on this group will be inaccessible until the group is enabled. 

If you would like to delete a group then type `nlgdg group-name`. Doing this will also discipline the group, which will disable it until after server restart.  

>**Warning:** Any reinforcements made on a deleted group will be **inaccessible** once the group is deleted. Use with caution.

# Insecure Mode

Items can move from publicly reinforced containers to privately reinforced containers, but to perform the other way around requires use of `/ctinsecure` on the hopper. 

If you have a group reinforced container connected to a hopper that connects to a publicly reinforced container, then items will not move until /ctinsecure is toggled on the hopper. 

Type `/ctinsecure` or `/ctis` in chat and hit the reinforced _hopper_.

# Cleaning Reinforcement Grief With Acid Blocks
Reinforcement sounds all fine and dandy until a griefer decides it is easy to privately reinforce blocks within your home city. This is often called _reinforcement griefing_. Now, for stone reinforced blocks it is relatively easy to easy to clean up by simply breaking it with a diamond or gold pickaxe. However, cleaning up a block reinforced with iron or diamond takes forever, especially whenever numerous of them are scattered through. The solution is acid blocks.

> **Example:** A diamond reinforced obsidian block has been placed in front of your door. You could sit there and wait while you mine it out or you could use an acid block. 

Place a gold block underneath the obsidian and reinforce it to the same material (iron or diamond) as the block you wish to remove. Acid blocks have a warm-up time before you can activate them. Once the warp up time has passed, you at the acid block and type `/ctacid`. The block will pop leaving you with material you acid blocked, the gold block, and the material you reinforced the acid block with.

> **Note:** In order to acid block a stone reinforced block, you must use an iron reinforced acid block.

##Warm-Up Time
|Material                     |Warm-up Time|
|-----------------------------|------------|
|Iron reinforced acid block   |6 hours     |
|Diamond reinforced acid block|48 hours    |


# Non Reinforceable Blocks

These are the blocks that can't be reinforced at all due to in-game limitations, exploits, or admin crimes.

* BEDROCK
* ENDER_PORTAL_FRAME
* SAPLING
* LONG_GRASS
* DEAD_BUSH
* PISTON_EXTENSION
* PISTON_MOVING_PIECE
* RED_ROSE
* YELLOW_FLOWER
* BROWN_MUSHROOM
* RED_MUSHROOM
* TNT
* FIRE
* CROPS
* SNOW
* ICE
* CACTUS
* SUGAR_CANE_BLOCK
* PORTAL
* CAKE_BLOCK
* VINE
* NETHER_WARTS
* ENDER_PORTAL

## Reinforcing Crops

All crops are in the Non Reinforceable Block list, but their **underlying farmland** being reinforced protects them from being broken by non-group players. The crops may be harvested by their owners just like normal crops (no need for `/ctb`).  
If you built a farm with protected dirt/farmland/sand/soulsand, and you are going crazy because water does not break the crops, others cannot break it, or `/cti` keeps telling you that the crop is reinforced, then unprotect the farmland. The farmland and crops being unprotected is the price you pay for having a semiautomatic farm.


#List of Commands

|Name                                           |Usage                                          |Shortcut|
| -------------                                 |--------------                                 |-------| 
|Activate an Acid Block                         |/ctacid                                        |       |
|Bypass Mode                                    |/ctbypass                                      |/ctb   |
|Fortify Mode                                   |/ctfortify [security-level]                    |/ctf   |
|-                                              |/ctfortify group <group-name> 	                |-      |
|Reinforce Mode                                 |/ctreinforce [security-level]           	|/ctr   |
|- 	                                        |/ctreinforce <group-name>                |-      |
|Info Mode 	                                |/ctinformation	                                |/cti   |
|Toggle Modes Off                               |/ctoff 	                                |/cto   |
|Possible Reinforcement Materials  	        |/ctmaterials 	                                | |
|Insecure Mode                                 |/ctinsecure 	                                |/ctis  | 
|Help 	                                        |/help Citadel 	                                |       |
