```SQL
-- phpMyAdmin SQL Dump
-- version 4.3.2
-- http://www.phpmyadmin.net
--
-- Host: localhost
-- Generation Time: Jan 04, 2015 at 04:16 PM
-- Server version: 5.6.20
-- PHP Version: 5.6.3

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";

-- --------------------------------------------------------

--
-- Table structure for table `gt_answers`
--

CREATE TABLE IF NOT EXISTS `gt_answers` (
  `user` mediumint(8) unsigned NOT NULL,
  `event` mediumint(8) unsigned NOT NULL,
  `date` datetime NOT NULL,
  `answer` tinyint(4) unsigned NOT NULL,
  `note` varchar(255) COLLATE utf8_bin DEFAULT NULL,
  `char` int(10) unsigned DEFAULT NULL,
  `promote` tinyint(1) NOT NULL DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_bosses`
--

CREATE TABLE IF NOT EXISTS `gt_bosses` (
  `id` mediumint(8) unsigned NOT NULL,
  `instance` mediumint(8) unsigned NOT NULL,
  `name` varchar(50) COLLATE utf8_bin NOT NULL,
  `short_name` varchar(15) COLLATE utf8_bin NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=18 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_bugsack`
--

CREATE TABLE IF NOT EXISTS `gt_bugsack` (
  `key` varchar(40) NOT NULL,
  `user` mediumint(8) unsigned NOT NULL,
  `date` datetime NOT NULL,
  `rev` varchar(40) NOT NULL,
  `error` text NOT NULL,
  `stack` text NOT NULL,
  `navigator` varchar(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `gt_chars`
--

CREATE TABLE IF NOT EXISTS `gt_chars` (
  `id` int(10) unsigned NOT NULL,
  `name` varchar(30) COLLATE utf8_bin NOT NULL,
  `server` varchar(30) COLLATE utf8_bin NOT NULL,
  `owner` mediumint(8) unsigned NOT NULL,
  `main` tinyint(1) NOT NULL,
  `active` tinyint(1) NOT NULL,
  `class` tinyint(3) unsigned NOT NULL,
  `race` tinyint(3) unsigned NOT NULL,
  `gender` tinyint(3) unsigned NOT NULL,
  `level` tinyint(3) unsigned NOT NULL,
  `achievements` smallint(5) unsigned NOT NULL,
  `thumbnail` varchar(100) COLLATE utf8_bin NOT NULL,
  `ilvl` smallint(5) unsigned NOT NULL,
  `role` enum('TANK','HEALING','DPS') COLLATE utf8_bin NOT NULL,
  `failures` tinyint(3) unsigned NOT NULL DEFAULT '0',
  `invalid` tinyint(1) NOT NULL,
  `last_update` bigint(20) unsigned NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=361 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_chat_channels`
--

CREATE TABLE IF NOT EXISTS `gt_chat_channels` (
  `id` int(10) unsigned NOT NULL,
  `title` varchar(30) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `gt_chat_members`
--

CREATE TABLE IF NOT EXISTS `gt_chat_members` (
  `channel` int(10) unsigned NOT NULL,
  `user` mediumint(8) unsigned NOT NULL,
  `unread` tinyint(1) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `gt_chat_messages`
--

CREATE TABLE IF NOT EXISTS `gt_chat_messages` (
  `id` int(10) unsigned NOT NULL,
  `channel` int(10) unsigned DEFAULT NULL,
  `from_id` mediumint(8) unsigned DEFAULT NULL,
  `from` varchar(40) NOT NULL,
  `date` datetime NOT NULL,
  `text` text NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=119 DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `gt_chat_whispers`
--

CREATE TABLE IF NOT EXISTS `gt_chat_whispers` (
  `id` int(10) unsigned NOT NULL,
  `from` mediumint(8) unsigned NOT NULL,
  `to` mediumint(8) unsigned NOT NULL,
  `date` datetime NOT NULL,
  `text` varchar(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `gt_classes`
--

CREATE TABLE IF NOT EXISTS `gt_classes` (
  `id` tinyint(4) unsigned NOT NULL,
  `mask` int(11) NOT NULL,
  `power` varchar(15) COLLATE utf8_bin NOT NULL,
  `name` varchar(25) COLLATE utf8_bin NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_composer_groups`
--

CREATE TABLE IF NOT EXISTS `gt_composer_groups` (
  `id` int(10) unsigned NOT NULL,
  `lockout` int(10) unsigned NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=167 DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `gt_composer_lockouts`
--

CREATE TABLE IF NOT EXISTS `gt_composer_lockouts` (
  `id` int(11) unsigned NOT NULL,
  `title` varchar(50) NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=24 DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `gt_composer_slots`
--

CREATE TABLE IF NOT EXISTS `gt_composer_slots` (
  `group` int(10) unsigned NOT NULL,
  `char` int(10) unsigned NOT NULL,
  `role` enum('TANK','HEALING','DPS') NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `gt_events`
--

CREATE TABLE IF NOT EXISTS `gt_events` (
  `id` mediumint(8) unsigned NOT NULL,
  `title` varchar(50) COLLATE utf8_bin NOT NULL,
  `desc` text COLLATE utf8_bin NOT NULL,
  `owner` mediumint(8) unsigned NOT NULL,
  `date` date NOT NULL,
  `time` mediumint(9) NOT NULL,
  `type` tinyint(4) unsigned NOT NULL,
  `state` tinyint(3) unsigned NOT NULL,
  `garbage` tinyint(1) NOT NULL DEFAULT '0'
) ENGINE=InnoDB AUTO_INCREMENT=322 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_events_slots`
--

CREATE TABLE IF NOT EXISTS `gt_events_slots` (
  `tab` mediumint(8) unsigned NOT NULL,
  `slot` tinyint(3) unsigned NOT NULL,
  `owner` mediumint(8) unsigned NOT NULL,
  `name` varchar(50) COLLATE utf8_bin NOT NULL,
  `class` tinyint(3) unsigned NOT NULL,
  `role` set('TANK','HEALING','DPS') COLLATE utf8_bin NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_events_tabs`
--

CREATE TABLE IF NOT EXISTS `gt_events_tabs` (
  `id` mediumint(8) unsigned NOT NULL,
  `event` mediumint(10) unsigned NOT NULL,
  `title` varchar(50) COLLATE utf8_bin NOT NULL,
  `note` text COLLATE utf8_bin,
  `order` smallint(5) unsigned NOT NULL,
  `locked` tinyint(1) NOT NULL,
  `undeletable` tinyint(1) NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=244 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_feed`
--

CREATE TABLE IF NOT EXISTS `gt_feed` (
  `guid` varchar(40) NOT NULL,
  `source` enum('MMO','WOW','GUILD','BLUE') NOT NULL,
  `title` varchar(255) NOT NULL,
  `link` varchar(255) NOT NULL,
  `time` datetime NOT NULL,
  `tags` varchar(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `gt_instances`
--

CREATE TABLE IF NOT EXISTS `gt_instances` (
  `id` mediumint(8) unsigned NOT NULL,
  `name` varchar(30) COLLATE utf8_bin NOT NULL,
  `xpac` tinyint(3) unsigned NOT NULL,
  `type` enum('raid','dungeon') COLLATE utf8_bin NOT NULL,
  `order` tinyint(3) unsigned NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=35 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_profiles`
--

CREATE TABLE IF NOT EXISTS `gt_profiles` (
  `id` mediumint(8) unsigned NOT NULL,
  `battletag` varchar(30) COLLATE utf8_bin NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_races`
--

CREATE TABLE IF NOT EXISTS `gt_races` (
  `id` tinyint(4) unsigned NOT NULL,
  `mask` int(11) NOT NULL,
  `side` enum('alliance','horde','neutral') COLLATE utf8_bin NOT NULL,
  `name` varchar(25) COLLATE utf8_bin NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_realms`
--

CREATE TABLE IF NOT EXISTS `gt_realms` (
  `slug` varchar(30) COLLATE utf8_bin NOT NULL,
  `name` varchar(30) COLLATE utf8_bin NOT NULL,
  `locale` varchar(10) COLLATE utf8_bin NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_sessions`
--

CREATE TABLE IF NOT EXISTS `gt_sessions` (
  `token` varchar(40) CHARACTER SET latin1 NOT NULL,
  `user` mediumint(8) unsigned NOT NULL,
  `ip` varchar(39) CHARACTER SET latin1 NOT NULL,
  `created` datetime NOT NULL,
  `last_access` datetime NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_slacks`
--

CREATE TABLE IF NOT EXISTS `gt_slacks` (
  `id` int(10) unsigned NOT NULL,
  `user` mediumint(8) unsigned NOT NULL,
  `from` date NOT NULL,
  `to` date NOT NULL,
  `reason` varchar(255) NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=67 DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `gt_specs`
--

CREATE TABLE IF NOT EXISTS `gt_specs` (
  `id` tinyint(4) unsigned NOT NULL,
  `class` tinyint(4) unsigned NOT NULL,
  `name` varchar(30) COLLATE utf8_bin NOT NULL,
  `role` enum('TANK','HEALING','DPS') COLLATE utf8_bin NOT NULL,
  `icon` varchar(50) COLLATE utf8_bin NOT NULL,
  `desc` varchar(255) COLLATE utf8_bin NOT NULL,
  `order` tinyint(4) NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=255 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Table structure for table `gt_xpacs`
--

CREATE TABLE IF NOT EXISTS `gt_xpacs` (
  `id` tinyint(3) unsigned NOT NULL,
  `title` varchar(30) COLLATE utf8_bin NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- Structure for view `gt_bugsack_view`
--

CREATE ALGORITHM=UNDEFINED DEFINER=`root`@`localhost` SQL SECURITY DEFINER VIEW `gt_bugsack_view` AS select `gt_bugsack`.`date` AS `date`,`phpbb_users`.`username` AS `username`,`gt_bugsack`.`rev` AS `rev`,`gt_bugsack`.`stack` AS `stack`,`gt_bugsack`.`navigator` AS `navigator` from (`gt_bugsack` left join `phpbb_users` on((`phpbb_users`.`user_id` = `gt_bugsack`.`user`))) order by `gt_bugsack`.`date` desc;

-- --------------------------------------------------------

--
-- Structure for view `gt_events_visible`
--

CREATE ALGORITHM=MERGE DEFINER=`root`@`localhost` SQL SECURITY INVOKER VIEW `gt_events_visible` AS select `gt_events`.`id` AS `id`,`gt_events`.`title` AS `title`,`gt_events`.`desc` AS `desc`,`gt_events`.`owner` AS `owner`,`gt_events`.`date` AS `date`,`gt_events`.`time` AS `time`,`gt_events`.`type` AS `type`,`gt_events`.`state` AS `state`,`gt_events`.`garbage` AS `garbage` from `gt_events` where (`gt_events`.`garbage` = 0);

--
-- Indexes for dumped tables
--

--
-- Indexes for table `gt_answers`
--
ALTER TABLE `gt_answers`
  ADD PRIMARY KEY (`event`,`user`), ADD KEY `user` (`user`), ADD KEY `char` (`char`);

--
-- Indexes for table `gt_bosses`
--
ALTER TABLE `gt_bosses`
  ADD PRIMARY KEY (`id`), ADD KEY `instance` (`instance`);

--
-- Indexes for table `gt_bugsack`
--
ALTER TABLE `gt_bugsack`
  ADD PRIMARY KEY (`key`);

--
-- Indexes for table `gt_chars`
--
ALTER TABLE `gt_chars`
  ADD PRIMARY KEY (`id`), ADD UNIQUE KEY `name` (`name`,`server`), ADD KEY `class` (`class`), ADD KEY `race` (`race`), ADD KEY `owner` (`owner`,`main`), ADD KEY `last_update` (`last_update`), ADD KEY `active` (`active`,`main`);

--
-- Indexes for table `gt_chat_channels`
--
ALTER TABLE `gt_chat_channels`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `gt_chat_members`
--
ALTER TABLE `gt_chat_members`
  ADD PRIMARY KEY (`user`,`channel`), ADD KEY `gt_chat_members_ibfk_1` (`channel`);

--
-- Indexes for table `gt_chat_messages`
--
ALTER TABLE `gt_chat_messages`
  ADD PRIMARY KEY (`id`), ADD KEY `channel` (`channel`,`date`), ADD KEY `from_id` (`from_id`);

--
-- Indexes for table `gt_chat_whispers`
--
ALTER TABLE `gt_chat_whispers`
  ADD PRIMARY KEY (`id`), ADD KEY `from` (`from`,`to`,`date`), ADD KEY `to` (`to`,`date`);

--
-- Indexes for table `gt_classes`
--
ALTER TABLE `gt_classes`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `gt_composer_groups`
--
ALTER TABLE `gt_composer_groups`
  ADD PRIMARY KEY (`id`), ADD KEY `lockout` (`lockout`);

--
-- Indexes for table `gt_composer_lockouts`
--
ALTER TABLE `gt_composer_lockouts`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `gt_composer_slots`
--
ALTER TABLE `gt_composer_slots`
  ADD PRIMARY KEY (`group`,`char`), ADD KEY `char` (`char`);

--
-- Indexes for table `gt_events`
--
ALTER TABLE `gt_events`
  ADD PRIMARY KEY (`id`), ADD KEY `owner` (`owner`), ADD KEY `date` (`date`,`time`), ADD KEY `hidden` (`garbage`);

--
-- Indexes for table `gt_events_slots`
--
ALTER TABLE `gt_events_slots`
  ADD PRIMARY KEY (`tab`,`slot`), ADD KEY `owner` (`owner`);

--
-- Indexes for table `gt_events_tabs`
--
ALTER TABLE `gt_events_tabs`
  ADD PRIMARY KEY (`id`), ADD KEY `event` (`event`);

--
-- Indexes for table `gt_feed`
--
ALTER TABLE `gt_feed`
  ADD PRIMARY KEY (`guid`), ADD KEY `time` (`time`);

--
-- Indexes for table `gt_instances`
--
ALTER TABLE `gt_instances`
  ADD PRIMARY KEY (`id`), ADD KEY `xpac` (`xpac`);

--
-- Indexes for table `gt_profiles`
--
ALTER TABLE `gt_profiles`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `gt_races`
--
ALTER TABLE `gt_races`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `gt_realms`
--
ALTER TABLE `gt_realms`
  ADD PRIMARY KEY (`slug`);

--
-- Indexes for table `gt_sessions`
--
ALTER TABLE `gt_sessions`
  ADD PRIMARY KEY (`token`), ADD KEY `user` (`user`);

--
-- Indexes for table `gt_slacks`
--
ALTER TABLE `gt_slacks`
  ADD PRIMARY KEY (`id`), ADD KEY `user` (`user`), ADD KEY `from` (`from`,`to`);

--
-- Indexes for table `gt_specs`
--
ALTER TABLE `gt_specs`
  ADD PRIMARY KEY (`id`), ADD UNIQUE KEY `spec-qualifier` (`class`,`name`);

--
-- Indexes for table `gt_xpacs`
--
ALTER TABLE `gt_xpacs`
  ADD PRIMARY KEY (`id`);

--
-- Constraints for dumped tables
--

--
-- Constraints for table `gt_answers`
--
ALTER TABLE `gt_answers`
ADD CONSTRAINT `gt_answers_ibfk_1` FOREIGN KEY (`user`) REFERENCES `phpbb_users` (`user_id`),
ADD CONSTRAINT `gt_answers_ibfk_2` FOREIGN KEY (`event`) REFERENCES `gt_events` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
ADD CONSTRAINT `gt_answers_ibfk_3` FOREIGN KEY (`char`) REFERENCES `gt_chars` (`id`) ON DELETE SET NULL ON UPDATE CASCADE;

--
-- Constraints for table `gt_bosses`
--
ALTER TABLE `gt_bosses`
ADD CONSTRAINT `gt_bosses_ibfk_1` FOREIGN KEY (`instance`) REFERENCES `gt_instances` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `gt_chars`
--
ALTER TABLE `gt_chars`
ADD CONSTRAINT `gt_chars_ibfk_2` FOREIGN KEY (`class`) REFERENCES `gt_classes` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
ADD CONSTRAINT `gt_chars_ibfk_3` FOREIGN KEY (`race`) REFERENCES `gt_races` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
ADD CONSTRAINT `gt_chars_ibfk_5` FOREIGN KEY (`owner`) REFERENCES `phpbb_users` (`user_id`);

--
-- Constraints for table `gt_chat_members`
--
ALTER TABLE `gt_chat_members`
ADD CONSTRAINT `gt_chat_members_ibfk_1` FOREIGN KEY (`channel`) REFERENCES `gt_chat_channels` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
ADD CONSTRAINT `gt_chat_members_ibfk_2` FOREIGN KEY (`user`) REFERENCES `phpbb_users` (`user_id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `gt_chat_messages`
--
ALTER TABLE `gt_chat_messages`
ADD CONSTRAINT `gt_chat_messages_ibfk_1` FOREIGN KEY (`channel`) REFERENCES `gt_chat_channels` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
ADD CONSTRAINT `gt_chat_messages_ibfk_2` FOREIGN KEY (`from_id`) REFERENCES `phpbb_users` (`user_id`) ON DELETE SET NULL ON UPDATE SET NULL;

--
-- Constraints for table `gt_chat_whispers`
--
ALTER TABLE `gt_chat_whispers`
ADD CONSTRAINT `gt_chat_whispers_ibfk_1` FOREIGN KEY (`to`) REFERENCES `phpbb_users` (`user_id`) ON DELETE CASCADE ON UPDATE CASCADE,
ADD CONSTRAINT `gt_chat_whispers_ibfk_2` FOREIGN KEY (`from`) REFERENCES `phpbb_users` (`user_id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `gt_composer_groups`
--
ALTER TABLE `gt_composer_groups`
ADD CONSTRAINT `gt_composer_groups_ibfk_1` FOREIGN KEY (`lockout`) REFERENCES `gt_composer_lockouts` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `gt_composer_slots`
--
ALTER TABLE `gt_composer_slots`
ADD CONSTRAINT `gt_composer_slots_ibfk_1` FOREIGN KEY (`group`) REFERENCES `gt_composer_groups` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
ADD CONSTRAINT `gt_composer_slots_ibfk_2` FOREIGN KEY (`char`) REFERENCES `gt_chars` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `gt_events`
--
ALTER TABLE `gt_events`
ADD CONSTRAINT `gt_events_ibfk_1` FOREIGN KEY (`owner`) REFERENCES `phpbb_users` (`user_id`);

--
-- Constraints for table `gt_events_slots`
--
ALTER TABLE `gt_events_slots`
ADD CONSTRAINT `gt_events_slots_ibfk_1` FOREIGN KEY (`tab`) REFERENCES `gt_events_tabs` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
ADD CONSTRAINT `gt_events_slots_ibfk_3` FOREIGN KEY (`owner`) REFERENCES `phpbb_users` (`user_id`);

--
-- Constraints for table `gt_events_tabs`
--
ALTER TABLE `gt_events_tabs`
ADD CONSTRAINT `gt_events_tabs_ibfk_1` FOREIGN KEY (`event`) REFERENCES `gt_events` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `gt_instances`
--
ALTER TABLE `gt_instances`
ADD CONSTRAINT `gt_instances_ibfk_1` FOREIGN KEY (`xpac`) REFERENCES `gt_xpacs` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `gt_profiles`
--
ALTER TABLE `gt_profiles`
ADD CONSTRAINT `gt_profiles_ibfk_2` FOREIGN KEY (`id`) REFERENCES `phpbb_users` (`user_id`);

--
-- Constraints for table `gt_sessions`
--
ALTER TABLE `gt_sessions`
ADD CONSTRAINT `gt_sessions_ibfk_1` FOREIGN KEY (`user`) REFERENCES `phpbb_users` (`user_id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `gt_slacks`
--
ALTER TABLE `gt_slacks`
ADD CONSTRAINT `gt_slacks_ibfk_1` FOREIGN KEY (`user`) REFERENCES `phpbb_users` (`user_id`);

--
-- Constraints for table `gt_specs`
--
ALTER TABLE `gt_specs`
ADD CONSTRAINT `gt_specs_ibfk_1` FOREIGN KEY (`class`) REFERENCES `gt_classes` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

DELIMITER $$
--
-- Events
--
CREATE DEFINER=`fsguildnetwp`@`localhost` EVENT `Cleanup Sessions` ON SCHEDULE EVERY 1 DAY STARTS '2014-10-22 22:40:06' ON COMPLETION PRESERVE ENABLE DO DELETE FROM gt_sessions WHERE last_access < DATE_SUB(NOW(), INTERVAL 7 DAY)$$

DELIMITER ;
```