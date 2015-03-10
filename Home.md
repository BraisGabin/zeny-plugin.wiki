Welcome to the zeny-plugin wiki!

# Documentation about *athena
## Tables
### Storage
```SQL

CREATE TABLE IF NOT EXISTS `storage` (
  `id` int(11) unsigned NOT NULL auto_increment,
  `account_id` int(11) unsigned NOT NULL default '0',
  `nameid` smallint(5) unsigned NOT NULL default '0',
  `amount` smallint(11) unsigned NOT NULL default '0',
  `equip` int(11) unsigned NOT NULL default '0',
  `identify` smallint(6) unsigned NOT NULL default '0',
  `refine` tinyint(3) unsigned NOT NULL default '0',
  `attribute` tinyint(4) unsigned NOT NULL default '0',
  `card0` smallint(5) unsigned NOT NULL default '0',
  `card1` smallint(5) unsigned NOT NULL default '0',
  `card2` smallint(5) unsigned NOT NULL default '0',
  `card3` smallint(5) unsigned NOT NULL default '0',
  `expire_time` int(11) unsigned NOT NULL default '0',
  `bound` tinyint(3) unsigned NOT NULL default '0',
  `unique_id` bigint(20) unsigned NOT NULL default '0',
  PRIMARY KEY  (`id`),
  KEY `account_id` (`account_id`)
) ENGINE=MyISAM;
```
* `id` a numeric identifier of the row.
* `account_id` the account identifier of the owner of this item. It matches with `login.account_id`.
* `nameid` the identifier of the item. It matches with `item_db.id` or `item_db_re.id`
* `amount` the amount of items owned of this type. There're items "no stakables" (weapons, armors, pet eggs, pet armors and shadow armors) that this value is allways 1.
* `equip` this value is allways 0. It's used in the table `invetory` to check if the item is equipped or not.
* `identify` 0 implies not identified item otherwise it's identified (in practice is allways 0 or 1)
* `refine` the refine rate +7 Dagger => `refine = 7`
* `attribute` if the item is broken or not. 0 => no broken, 1 => broken
* `card0`, `card1`, `card2`, `card3` this values have diferent usages:
 * The id of the cards in those slots.
 * If `card0` is equal to 254 or 255 then we have "handmade" potions or weapons.
   * To know the "craftsman" id use this formula: `card3 * 2^16 + card2`.
    * To know how "very" strong is a weapon: `floor(card1 / 1280)`.
    * To know the weapon element: `card1 % 1280` you can see the map index-element [here][element].
 * Researching more usages...
* `expire_time` 0 implies that the item never expires.
 * Researching what means other values...
* `bound` if the item is bounded or not. 0 implies that the item is not bounded.
 * Researching what means other values...
* `unique_id` a unique_id to track this item while it moves in the database.

 [element]: https://github.com/rathena/FluxCP/blob/5ec2229324510beffff3aae78170486fa7738017/config/elements.php