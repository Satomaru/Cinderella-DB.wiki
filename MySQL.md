## テーブル

### idols

    CREATE TABLE `cinderella`.`idols` (
        `id`        int         NOT NULL,
        `name`      varchar(64) NOT NULL,
        `kana`      varchar(64) NOT NULL,
        `type`      varchar(2)  NOT NULL,
        `birth`     varchar(4)  DEFAULT NULL,
        `cv`        varchar(64) DEFAULT NULL,
        PRIMARY KEY (`id`),
        UNIQUE KEY  `id_UNIQUE`      (`id`),
        KEY         `idx_idols_kana` (`kana`),
        KEY         `idx_idols_type` (`type`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

### musics

    CREATE TABLE `cinderella`.`musics` (
        `id`        int         NOT NULL,
        `name`      varchar(64) NOT NULL,
        `kana`      varchar(64) NOT NULL,
        `lyrics`    varchar(64) DEFAULT NULL,
        `compose`   varchar(64) DEFAULT NULL,
        `cover`     tinyint     NOT NULL,
        `inst`      tinyint     NOT NULL,
        PRIMARY KEY (`id`),
        UNIQUE KEY  `id_UNIQUE`        (`id`),
        KEY         `idx_musics_kana`  (`kana`),
        KEY         `idx_musics_cover` (`cover`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

### discs

    CREATE TABLE `cinderella`.`discs` (
        `id`        int          NOT NULL,
        `name`      varchar(256) NOT NULL,
        `kana`      varchar(256)  NOT NULL,
        `label`     varchar(32)  DEFAULT NULL,
        `code`      varchar(16)  DEFAULT NULL,
        `site`      varchar(64)  DEFAULT NULL,
        PRIMARY KEY (`id`),
        UNIQUE KEY  `id_UNIQUE`      (`id`),
        KEY         `idx_discs_name` (`name`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

### tracks

    CREATE TABLE `cinderella`.`tracks` (
       `id`        int          NOT NULL,
       `name`      varchar(238) NOT NULL,
       `disc_id`   int          NOT NULL,
       `track`     int          NOT NULL,
       `music_id`  int          NOT NULL,
       PRIMARY KEY (`id`),
       UNIQUE KEY  `id_UNIQUE`        (`id`),
       KEY         `idx_tracks_disc`  (`disc_id`,`track`),
       KEY         `idx_tracks_music` (`music_id`,`disc_id`,`track`),
       CONSTRAINT  `fk_disc`  FOREIGN KEY (`disc_id`)  REFERENCES `discs`  (`id`),
       CONSTRAINT  `fk_music` FOREIGN KEY (`music_id`) REFERENCES `musics` (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

### track_idols

    CREATE TABLE `cinderella`.`track_idols` (
        `track_id`  int NOT NULL,
        `idol_id`   int NOT NULL,
        PRIMARY KEY (`track_id`,`idol_id`),
        KEY         `fk_idol_idx` (`idol_id`),
        CONSTRAINT  `fk_idol`  FOREIGN KEY (`idol_id`)  REFERENCES `idols`  (`id`),
        CONSTRAINT  `fk_track` FOREIGN KEY (`track_id`) REFERENCES `tracks` (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
