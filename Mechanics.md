# Mechanics

## Positions
Positions are custom roles created via `/adminmode create`. Each position corresponds to a LuckPerms group with the same name. When a position is deleted via `/adminmode delete`, it is removed from both the mod's data and LuckPerms.

## Granting access
When a player is given a position via `/adminmode add`, they automatically receive the `adminmode.use` and `adminmode.<position>` permissions in LuckPerms. When the position is revoked via `/adminmode remove`, those permissions are removed. If the player has no remaining positions, `adminmode.use` is also removed.

## Enabling admin mode
`/adminmode enable` saves the player's current position and inventory, grants all their LuckPerms position groups, and restricts the following actions:
- Breaking and placing blocks
- Picking up and dropping items
- Interacting with blocks and entities

## Disabling admin mode
`/adminmode disable` reverses everything done on enable:
- Teleports the player back to their position at the time of enabling
- Restores the saved inventory
- Removes the granted LuckPerms groups
- Sets gamemode to survival
- Runs `/god disable`, `/fly disable`, `/vanish disable`

## Disconnect behavior
If a player disconnects while in admin mode, the session is automatically ended: their LuckPerms groups are removed and the session is cleared. On reconnect, the player starts in a normal state.

## Bypass
Players with `adminmode.bypass` can use admin mode without any action restrictions. All other mechanics (group assignment, logging) still apply.

## Logging
Every enable and disable event is written to a log file on the server. The `/adminmode log` command shows all events from the last 6 hours. Older entries remain in the file but are not displayed.

---

# Механики

## Должности
Должности — это роли, создаваемые командой `/adminmode create`. Каждая должность соответствует группе LuckPerms с тем же именем. При удалении через `/adminmode delete` должность удаляется из данных мода и из LuckPerms.

## Выдача доступа
При выдаче должности через `/adminmode add` игрок автоматически получает права `adminmode.use` и `adminmode.<должность>` в LuckPerms. При снятии через `/adminmode remove` эти права забираются. Если у игрока не осталось ни одной должности — `adminmode.use` тоже снимается.

## Включение админ-мода
`/adminmode enable` сохраняет текущую позицию и инвентарь игрока, выдаёт LuckPerms-группы всех его должностей и блокирует следующие действия:
- Ломание и установка блоков
- Подбор и выброс предметов
- Взаимодействие с блоками и сущностями

## Выключение админ-мода
`/adminmode disable` отменяет всё что было сделано при включении:
- Телепортирует игрока на позицию включения
- Восстанавливает сохранённый инвентарь
- Снимает выданные LuckPerms-группы
- Устанавливает gamemode survival
- Выполняет `/god disable`, `/fly disable`, `/vanish disable`

## Выход с сервера
Если игрок выходит в активном админ-моде, сессия автоматически завершается: LuckPerms-группы снимаются, сессия очищается. При следующем входе игрок находится в обычном состоянии.

## Bypass
Игроки с правом `adminmode.bypass` могут использовать админ-мод без ограничений на действия. Все остальные механики (выдача групп, логирование) работают в штатном режиме.

## Логирование
Каждое включение и выключение записывается в лог-файл на сервере. Команда `/adminmode log` показывает события за последние 6 часов. Более старые записи остаются в файле, но не отображаются.
