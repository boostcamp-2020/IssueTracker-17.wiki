# DataBase 명세서
### 개요
- Mysql 사용

## ERD
![db image](https://user-images.githubusercontent.com/41230031/97823175-82195780-1cfb-11eb-9d18-767620ba21e4.jpg)
## Schema SQL
```
CREATE TABLE IF NOT EXISTS `issuetracker`.`comments` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `user_id` INT(11) NOT NULL,
  `issue_id` INT(11) NOT NULL,
  `contents` VARCHAR(1000) NOT NULL,
  `emoji` VARCHAR(1000) NOT NULL,
  `created` DATETIME NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `user_id` (`user_id` ASC),
  INDEX `issue_id` (`issue_id` ASC),
  CONSTRAINT `comments_ibfk_1`
    FOREIGN KEY (`user_id`)
    REFERENCES `issuetracker`.`users` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `comments_ibfk_2`
    FOREIGN KEY (`issue_id`)
    REFERENCES `issuetracker`.`issues` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
```

```
CREATE TABLE IF NOT EXISTS `issuetracker`.`issues` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `user_id` INT(11) NOT NULL,
  `milestone_id` INT(11) NULL DEFAULT NULL,
  `title` VARCHAR(500) NOT NULL,
  `contents` VARCHAR(4000) NOT NULL,
  `status` INT(11) NOT NULL,
  `created` DATETIME NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `user_id` (`user_id` ASC),
  INDEX `issues_ibfk_2` (`milestone_id` ASC),
  CONSTRAINT `issues_ibfk_1`
    FOREIGN KEY (`user_id`)
    REFERENCES `issuetracker`.`users` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `issues_ibfk_2`
    FOREIGN KEY (`milestone_id`)
    REFERENCES `issuetracker`.`milestones` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
```

```
CREATE TABLE IF NOT EXISTS `issuetracker`.`labels` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(500) NOT NULL,
  `contents` VARCHAR(2000) NOT NULL,
  `color` VARCHAR(200) NOT NULL,
  PRIMARY KEY (`id`))
```

```
CREATE TABLE IF NOT EXISTS `issuetracker`.`milestones` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(500) NOT NULL,
  `contents` VARCHAR(2000) NOT NULL,
  `until` DATETIME NOT NULL,
  `status` INT(11) NOT NULL,
  PRIMARY KEY (`id`))
```

```
CREATE TABLE IF NOT EXISTS `issuetracker`.`users` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `type` INT(11) NOT NULL,
  `identifier` VARCHAR(300) NOT NULL,
  `name` VARCHAR(120) NOT NULL,
  `profile_url` VARCHAR(1000) NOT NULL,
  PRIMARY KEY (`id`))
```

```
CREATE TABLE IF NOT EXISTS `issuetracker`.`has_assignees` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `issue_id` INT(11) NOT NULL,
  `user_id` INT(11) NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `issue_id` (`issue_id` ASC),
  INDEX `user_id` (`user_id` ASC),
  CONSTRAINT `has_assignees_ibfk_1`
    FOREIGN KEY (`issue_id`)
    REFERENCES `issuetracker`.`issues` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `has_assignees_ibfk_2`
    FOREIGN KEY (`user_id`)
    REFERENCES `issuetracker`.`users` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
```

```
CREATE TABLE IF NOT EXISTS `issuetracker`.`has_labels` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `issue_id` INT(11) NOT NULL,
  `label_id` INT(11) NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `issue_id` (`issue_id` ASC),
  INDEX `label_id` (`label_id` ASC),
  CONSTRAINT `has_labels_ibfk_1`
    FOREIGN KEY (`issue_id`)
    REFERENCES `issuetracker`.`issues` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `has_labels_ibfk_2`
    FOREIGN KEY (`label_id`)
    REFERENCES `issuetracker`.`labels` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
```