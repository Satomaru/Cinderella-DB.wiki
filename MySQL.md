## テーブル

### idols

    CREATE TABLE `idols` (
        `id`    int         NOT NULL,
        `name`  varchar(64) NOT NULL,
        `kana`  varchar(64) NOT NULL,
        `type`  varchar(2)  NOT NULL,
        `birth` varchar(4)  DEFAULT NULL,
        `cv` varchar(64)    DEFAULT NULL,
        PRIMARY KEY (`id`),
        UNIQUE KEY `id_UNIQUE` (`id`),
        KEY `idx_idols_name`   (`name`,`type`),
        KEY `idx_idols_kana`   (`kana`,`type`),
        KEY `idx_idols_type`   (`type`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

### musics

    CREATE TABLE `musics` (
        `id`      int         NOT NULL,
        `name`    varchar(64) NOT NULL,
        `kana`    varchar(64) NOT NULL,
        `lyrics`  varchar(64) DEFAULT NULL,
        `compose` varchar(64) DEFAULT NULL,
        `cover`   tinyint     NOT NULL,
        `inst`    tinyint     NOT NULL,
        PRIMARY KEY (`id`),
        UNIQUE KEY `id_UNIQUE`   (`id`),
        KEY `idx_musics_cover`   (`cover`),
        KEY `idx_musics_name`    (`name`,`cover`),
        KEY `idx_musics_kana`    (`kana`,`cover`),
        KEY `idx_musics_lyrics`  (`lyrics`,`cover`),
        KEY `idx_musics_compose` (`compose`,`cover`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
