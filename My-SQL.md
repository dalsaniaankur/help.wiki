ALTER TABLE `ka_notification` ADD `class_id` INT NULL AFTER `receiver_id`;
ALTER TABLE `ka_notification` CHANGE `class_id` `class_id` INT(10) UNSIGNED NULL DEFAULT NULL;
ALTER TABLE `ka_notification` ADD KEY `ka_notification_class_id_foreign` (`class_id`);
ALTER TABLE `ka_notification` ADD  CONSTRAINT `ka_notification_class_id_foreign` FOREIGN KEY (`class_id`) REFERENCES `ka_class`(`class_id`) ON DELETE CASCADE;