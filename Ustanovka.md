[[/images/headers/ustanovka.png|Установка и совместимость]]

# Установка и совместимость

[Главная](Home) · [Правила забега](Pravila-zabega) · [Задания](Zadaniya) · [Усложнения](Usloshneniya) · [Модификаторы](Modifikatory) · [Руководство](Rukovodstvo) · [Интерфейс](Interfeis) · [FAQ](FAQ) · [Установка](Ustanovka)

---

## Перед установкой

ChallengeMod предназначен для **Minecraft Java Edition** и работает на Fabric. Перед скачиванием проверь, что файл мода выпущен именно для твоей версии Minecraft.

[[/images/screens/install-modrinth-version.png|Страница загрузок ChallengeMod на Modrinth]]

## Что понадобится

| Компонент | Для чего нужен |
|---|---|
| Fabric Loader | Загрузка Fabric-модификаций |
| Fabric API | Библиотека, необходимая ChallengeMod |
| ChallengeMod | Сама модификация |
| Mod Menu | Доступ к настройкам ChallengeMod через меню модификаций |

Все компоненты должны соответствовать выбранной версии Minecraft. Mod Menu нужно для доступа к интеграции настроек; не путай его с самим Fabric Loader.

## Установка по шагам

1. Выбери релиз ChallengeMod для своей версии Minecraft на [Modrinth](https://modrinth.com/mod/challengemod/versions).
2. Установи Fabric Loader для той же версии игры.
3. Скачай совместимую версию Fabric API.
4. Помести файл ChallengeMod и Fabric API в папку `mods`.
5. Для доступа к настройкам через меню модификаций добавь совместимую версию Mod Menu.
6. Запусти Minecraft через профиль Fabric.

[[/images/screens/install-mods-folder.png|Пример папки mods с необходимыми файлами]]

## Если мод не запускается

- Убедись, что скачан файл именно для установленной версии Minecraft.
- Проверь, что Fabric Loader и Fabric API подходят к этой версии игры.
- Удали дубликаты старых файлов ChallengeMod из папки `mods`.
- Если проблема связана с меню настроек, проверь совместимость Mod Menu.
- При вылете сохрани лог и crash-report.

[[/images/screens/install-version-check.png|Пример проверки версии Minecraft и списка модификаций]]

## Где проверять совместимость

Поддерживаемые версии могут меняться от релиза к релизу. Ориентируйся на список файлов и описание конкретной версии:

- [Все версии ChallengeMod на Modrinth](https://modrinth.com/mod/challengemod/versions)
- [Исходный код на GitHub](https://github.com/lumenecore/ChallengeMod)
- [Сообщить об ошибке](https://github.com/lumenecore/ChallengeMod/issues)
