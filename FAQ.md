# FAQ

**Q: Does the mod need to be installed on the client?**
Yes. The mod is required on both the server and the client because it uses mixins to block item pickup and drop on both sides.

**Q: I ran `/adminmode add` but the player still can't use `/adminmode enable`. Why?**
Make sure the position exists (check with `/adminmode list`). Also verify in LuckPerms that the player actually received `adminmode.<position>`. If LuckPerms is slow to sync, ask the player to relog.

**Q: What happens if the server restarts while a player is in admin mode?**
Sessions are stored in memory only. After a restart, the session is gone. The player will be in a normal state on reconnect, but their LuckPerms groups from the session may still be attached — remove them manually with `/lp user <name> group remove <position>` if needed.

**Q: Can a player have multiple positions?**
Yes. A player can hold any number of positions. All of them are activated at once when using `/adminmode enable`.

**Q: Does `/adminmode delete` remove the position from players who already have it?**
Yes. The position is removed from all players in the mod's data. Their LuckPerms `adminmode.<position>` permission is also removed. If they were in admin mode, it is force-disabled.

**Q: What does `adminmode.bypass` actually bypass?**
Only the action restrictions: breaking/placing blocks, picking up/dropping items, and interacting with blocks and entities. Group assignment, logging, and all other mechanics still work normally.

**Q: Where is the log file stored?**
In the server's `config/` folder as `adminmode_log.log`.

---

# FAQ

**В: Нужно ли устанавливать мод на клиент?**
Да. Мод требуется и на сервере, и на клиенте, так как использует миксины для блокировки подбора и выброса предметов на обеих сторонах.

**В: Я выдал должность через `/adminmode add`, но игрок не может использовать `/adminmode enable`. Почему?**
Убедитесь что должность существует (проверьте через `/adminmode list`). Также проверьте в LuckPerms что игрок действительно получил право `adminmode.<должность>`. Если LuckPerms медленно синхронизируется — попросите игрока перезайти.

**В: Что произойдёт если сервер перезапустится пока игрок в админ-моде?**
Сессии хранятся только в памяти. После перезапуска сессия пропадёт. При входе игрок будет в обычном состоянии, но LuckPerms-группы от сессии могут остаться — удалите их вручную через `/lp user <ник> group remove <должность>`.

**В: Может ли у игрока быть несколько должностей?**
Да. Игрок может иметь любое количество должностей. Все они активируются одновременно при `/adminmode enable`.

**В: Удаляет ли `/adminmode delete` должность у игроков которые её уже имеют?**
Да. Должность удаляется у всех игроков в данных мода, а право `adminmode.<должность>` снимается в LuckPerms. Если кто-то был в админ-моде с этой должностью — он принудительно из него выходит.

**В: Что именно обходит `adminmode.bypass`?**
Только ограничения на действия: ломание/установку блоков, подбор/выброс предметов и взаимодействие с блоками и сущностями. Выдача групп, логирование и все остальные механики работают в штатном режиме.

**В: Где хранится лог-файл?**
В папке `config/` сервера, файл называется `adminmode_log.log`.
