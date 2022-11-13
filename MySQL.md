## テーブル

### idols

    CREATE TABLE `idols` (
        `id` int NOT NULL,
        `name` varchar(32) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
        `kana` varchar(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
        PRIMARY KEY (`id`),
        KEY `kana` (`kana`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;
