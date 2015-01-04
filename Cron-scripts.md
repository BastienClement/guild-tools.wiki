**globals.php**

```php
<?php

require "db.php";

// --- Realms ------------------------------------------------------------------

$realms = json_decode(file_get_contents("https://eu.api.battle.net/wow/realm/status?apikey=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"))->realms;

$sql = "INSERT INTO gt_realms (`slug`, `name`, `locale`) VALUES ";
foreach($realms as $idx => $realm):
	if($idx > 0)
		$sql .= ",";
	$slug = $db->escape_string($realm->slug);
	$name = $db->escape_string($realm->name);
	$locale = $db->escape_string($realm->locale);
	$sql .= "('$slug', '$name', '$locale')";
endforeach;

$sql .= " ON DUPLICATE KEY UPDATE `name` = VALUES(`name`), `locale` = VALUES(`locale`)";
$db->query($sql);

// --- Races -------------------------------------------------------------------

$races = json_decode(file_get_contents("https://eu.api.battle.net/wow/data/character/races?apikey=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"))->races;

$sql = "INSERT INTO gt_races (`id`, `mask`, `side`, `name`) VALUES ";
foreach($races as $idx => $race):
	if($idx > 0)
		$sql .= ",";
	$id = (int) $race->id;
	$mask = (int) $race->mask;
	$side = $db->escape_string($race->side);
	$name = $db->escape_string($race->name);
	$sql .= "($id, $mask, '$side', '$name')";
endforeach;

$sql .= " ON DUPLICATE KEY UPDATE `mask` = VALUES(`mask`), `side` = VALUES(`side`), `name` = VALUES(`name`)";
$db->query($sql);

// --- Classes -----------------------------------------------------------------

$classes = json_decode(file_get_contents("https://eu.api.battle.net/wow/data/character/classes?apikey=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"))->classes;

$sql = "INSERT INTO gt_classes (`id`, `mask`, `power`, `name`) VALUES ";
foreach($classes as $idx => $c):
	if($idx > 0)
		$sql .= ",";
	$id = (int) $c->id;
	$mask = (int) $c->mask;
	$power = $db->escape_string($c->powerType);
	$name = $db->escape_string($c->name);
	$sql .= "($id, $mask, '$power', '$name')";
endforeach;

$sql .= " ON DUPLICATE KEY UPDATE `mask` = VALUES(`mask`), `power` = VALUES(`power`), `name` = VALUES(`name`)";
$db->query($sql);

// --- Talents -----------------------------------------------------------------

$talents = json_decode(file_get_contents("https://eu.api.battle.net/wow/data/talents?apikey=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"));

$sql = "INSERT INTO gt_specs (`class`, `name`, `role`, `icon`, `desc`, `order`) VALUES ";
$first = true;
foreach($talents as $c => $infos):
	$c = (int) $c;
	foreach($infos->specs as $spec):
		if($first):
			$first = false;
		else:
			$sql .= ",";
		endif;
		$name = $db->escape_string($spec->name);
		$role = $db->escape_string($spec->role);
		$icon = $db->escape_string($spec->icon);
		$desc = $db->escape_string($spec->description);
		$order = (int) $spec->order;
		$sql .= "($c, '$name', '$role', '$icon', '$desc', $order)";
	endforeach;
endforeach;
$sql .= " ON DUPLICATE KEY UPDATE `class` = VALUES(`class`), `name` = VALUES(`name`), `role` = VALUES(`role`), `icon` = VALUES(`icon`), `desc` = VALUES(`desc`), `order` = VALUES(`order`)";
$db->query($sql);

//var_dump($talents);
```

**fetch_feed.php**

```php
<?php

require "db.php";

$stmt = $db->prepare("INSERT INTO gt_feed SET guid = ?, source = ?, title = ?, link = ?, time = FROM_UNIXTIME(?), tags = ? ON DUPLICATE KEY UPDATE title = VALUES(title), link = VALUES(link), time = VALUES(time), tags = VALUES(tags)");

$feed = simplexml_load_string(file_get_contents("http://www.mmo-champion.com/external.php?do=rss&type=newcontent&sectionid=1&days=120&count=10")); 
foreach ($feed->channel->item as $item) {
	$source = "MMO";
	$tags = "";
	$stmt->bind_param("ssssis", sha1($item->guid), $source, trim($item->title), trim($item->link), strtotime($item->pubDate), $tags);
	$stmt->execute();
	$stmt->fetch();
}

$feed = simplexml_load_string(file_get_contents("http://blue.mmo-champion.com/rss/")); 
foreach ($feed->channel->item as $item) {
	$source = "BLUE";
	$tags = "";
	$title = (string) $item->title;
	if (preg_match("/^\\[Blue Topic\\]/", $item->description)) $tags .= " BLIZZ";
	if (preg_match("/^\\[US\\]/", $title)) { $tags .= " US"; $title = substr($title, 4); }
	if (preg_match("/^\\[GB\\]/", $title)) { $tags .= " EU"; $title = substr($title, 4); }
	$stmt->bind_param("ssssis", sha1($item->guid), $source, trim($title), trim($item->link), strtotime($item->pubDate), trim($tags));
	$stmt->execute();
	$stmt->fetch();
}


$feed = simplexml_load_string(file_get_contents("http://eu.battle.net/wow/en/feed/news"));
foreach ($feed->entry as $item) {
	$source = "WOW";
	$tags = "";
	$stmt->bind_param("ssssis", sha1($item->id), $source, trim($item->title), trim($item->link["href"]), strtotime($item->updated), $tags);
	$stmt->execute();
	$stmt->fetch();
}
```

**db.php**

```php
<?php

$db = new mysqli("localhost", "xxxxxxxxxxxxx", "xxxxxxxxxxxxx", "xxxxxxxxxxxxx");
$db->set_charset("utf8");
```