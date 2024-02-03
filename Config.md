<div align="center">
  <img alt="logo" height="100" src="https://github.com/Vxrpenter/Itemcustomizer/assets/110356385/de2b30d6-6b00-4536-a804-7b85e65180b3">
</div>

---


## Settings
> Some settings you can make in the config

With this setting you can turn the new version notification on and off
```ruby
#When true you will get notified in game when a new version comes out
notify_when_outdated: true
```

A list to block certain items from being edited. The items have to be in CAPS: `APPLE` or `IRON_SWORD`
```ruby
#FEATURE WIP
#Enter the item that you want to block in this way: item in caps example: APPLE or BARRIER
#list of all materials here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
blocked_items:
 -
```
---
## Messages
> Just some messages that you are able to edit
```ruby
#Is send when the player doesn't have the permission to use a certain feature
missing_permission: "&cYou are not permitted to use this feature"
#Is send when a feature cannot be used on a certain item or if the feature's
#still in development
feature_disabled: "&cThis feature is not available"
#Send when an item can't be edited because it is on the blocked items list
item_blocked: "&cThis type of item can't be edited, it has been blocked by the server owner"
```
---
## Permission
> A way to manage what a player with the `customize.edit` permission can do
```ruby
#Set's what features player's with the 'customize.edit' permission can use
customize_edit:
  set_itemFlags: true
  set_displayName: true
  set_enchants: true
  set_unbreakable: true
  set_attributeModifier: true
  set_color: true
  set_effects: true
```
