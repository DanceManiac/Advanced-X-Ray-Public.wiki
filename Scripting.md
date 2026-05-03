# Изменения в Lua-скриптах и экспортах из движка

## Новые функции для работы с актором

### Состояния актора
- `db.actor:hangover` - работа с похмельем
- `db.actor.narcotism` - работа с наркозависимостью
- `db.actor.withdrawal` - работа с ломкой
- `db.actor.alcohol` - работа с алкоголем
- `db.actor.psy_health` - работа с пси-здоровьем
- `db.actor.frostbite` - работа с обморожением
- `db.actor:actor_moving_state` - получить текущее состояния тела
- `db.actor:is_actor_normal` - проверка на обычное состояние
- `db.actor:is_actor_crouch` - проверка на присест
- `db.actor:is_actor_creep` - проверка на низкий присест
- `db.actor:is_actor_climb` - проверка нахождения на лестнице
- `db.actor:is_actor_walking` - проверка на ходьбу
- `db.actor:is_actor_running` - проверка на бег
- `db.actor:is_actor_sprinting` - проверка на спринт
- `db.actor:is_actor_crouching` - проверка на движение в присяде
- `db.actor:is_actor_creeping` - проверка на движение в низком присяде
- `db.actor:is_actor_climbing` - проверка на карапканье по лестнице
- `db.actor:is_actor_moving` - проверка на движение в принципе
 
### Управление временем
- `level.set_global_time_factor(<float>)` - установить скорость течения времени
- `level.get_global_time_factor()` - получить текущую скорость течения времени

### Управление вводом
- `game.only_allow_movekeys(true/false)` - заблокировать все кнопки, кроме управления
- `game.only_movekeys_allowed` - включена ли блокировка кнопок
- `game.set_actor_allow_ladder(true/false)` - разрешить использование лестниц героем
- `game.actor_ladder_allowed` - разрешено ли использование лестниц

### Управление оружием
- `hide_weapon(<int>)` - теперь имеет два режима работы:
  - `0` - прятать всё
  - `1` - прятать всё, кроме 3D КПК
  - Если аргументы пустые - считается как 0
- `restore_weapon(<int>)` - теперь имеет два режима работы:
  - `0` - достать всё
  - `1` - достать всё, кроме 3D КПК
  - Если аргументы пустые - считается как 0

### Блокировка передвижения
- `level.block_actor_movement(<bool>)` - заблокировать передвижения
- `level.is_actor_movement_blocked()` - заблокированы ли движения в данный момент

### Работа с погодой
- `level.set_past_weather` - установить предыдущую погоду
- `level.set_next_weather` - установить следующую погоду
- `level.get_weather_game_time` - получить погодное время
- `level.get_past_wdesc_execution_time`
- `level.get_next_wdesc_execution_time`
- `level.get_past_weather` - получить предыдущую погоду
- `level.get_next_weather` - получить следующую погоду
- `level.get_air_temperature_fs()` - Получить отформатированную строку температуры с символом единицы измерения (`±<значение>°C`)
- `level.get_air_temperature_f()` - Получить числовое значение температуры (float)
- `level.get_weather_type()` - Получить текущий тип погоды (string)
- `level.get_weather_type_icon()` - Получить внутреннее название иконки типа погоды из дескриптора текстур (string)

### Работа с артефактами
- `set_artefact_charge_level` - установить текущий уровень заряда артефакта
- `get_artefact_charge_level` - получить текущий уровень заряда артефакта
- `set_artefact_rank` - установить ранг артефакта
- `get_artefact_rank` - получить ранг артефакта

### Работа со звуком
- `sound_object.set_start_time` - Установить время, с которой звук начнёт воспроизводиться

### Фильтры и устройства
- `set_filter_condition` - установить чистоту фильтра
- `get_filter_condition` - получить чистоту фильтра
- `game.get_devices_psy_factor()` - получить текущий уровень помех девайса
- `game.set_devices_psy_factor(<float>)` - установить уровень помех девайса

### Лазерные целеуказатели и фонари
- `weapon_is_laser_designator` - проверяет, присоединён ли к оружию ЛЦУ
- `weapon_laser_designator_status` - возвращает текущий laser_designator_status оружия
- `cast_LaserDesignator` - кастует ЛЦУ
- `is_laser_designator` - проверяет, является ли предмет лазерным целеуказателем
- `weapon_is_tactical_torch` - проверяет, присоединён ли к оружию тактический фонарь
- `weapon_tactical_torch_status` - возвращает текущий tactical_torch_status оружия
- `cast_TacticalTorch` - кастует тактический фонарь
- `is_tactical_torch` - проверяет, является ли предмет тактическим фонарём

### Управление сохранениями
- `game.set_lock_saves(<bool>)` - заблокировать/разблокировать сохранение игры
- `game.get_saves_lock_status()` - получить текущий статус блокировки сохранений

### Управление глобальными достижениями
- `global_achievements.create(<string>, <string>, <string>)` - добавить новое достижение. Именно это необходимо для получения достижения. Список достижений дополняется новым. Аргументы: название, описание, иконка
- `global_achievements.create(<string>)` - удалить достижение с указанным именем. Аргументы: название
- `global_achievements.get(<string>)` - получить объект достижения с указанным именем. Аргументы: название
- `global_achievements.get_all_lua_table()` - получить все достижения в виде таблицы Lua.

### Системная информация
- `GetAxrPlatform()` - получить текущую архитектуру движка в формате строки

### Отладочные проверки
- `level.is_developer()` - проверяет, активирован ли режим разработчика

### Методы предметов инвентаря
- `is_quest_item` - вернёт true, если в секции предмета указано `quest_item = true`. Вызывается от объекта предмета.

**Пример:**

```lua
function on_item_use(item)
	if item:is_quest_item() then
		-- Действие, если предмет квестовый
	end
end
```

### Методы управления элементами UI

- `game_indicators_shown` - Проверка видимости игровых индикаторов
- `get_hud_flags` - Получение флагов HUD
- `SetColorA()` - Установка прозрачности альфа-канала для статиков. В качестве аргумента - `u8` значение.
- `SetTextColorA()` - Установка прозрачности альфа-канала для текста
- `SetTextColorEx()` - Установка прозрачности альфа-канала для текста
- `SetVTextAlign()` - Вертикальное выравнивание текста
- `GetVTextAlignment` - Получение текущего выравнивания по вертикали
- `GetTextAlignment` - Получение текущего выравнивания
- `SetWndRect` - Установка позиции и размера окна
- `DetachAll` - Отсоединение всех дочерних элементов
- `game_indicators_shown` - Проверка видимости игровых индикаторов
- `get_hud_flags` - Получение флагов HUD
- `SetColorA()` - Установка прозрачности альфа-канала для статиков. В качестве аргумента - `u8` значение.
- `SetTextColorA()` - Установка прозрачности альфа-канала для текста
**CUIStatic:**
- `SetNoShaderCache` - Установка принудительного запрета кэширования шейдера для данного элемента

### Методы работы с файловой системой

- `get_as_string` - Возвращает весь ini как он выглядит в файле в виде строки
- `readonly` - Установка флага только на чтение. Необходимо для сохранения ini
- `save_spawn_ini` - Сохраненяет spawn ini (где сейчас NPC/моб, его данные, куда хочет идти и т.д.)

### Проверки действий NPC

- `is_weapon_reloading` - возвращает true, если НПС перезаряжает оружие
- `start_weapon_shoot` - Заставляет НПС стрелять
- `start_weapon_reload` - Заставляет НПС перезаряжаться

#### Примеры использования:

**Проверка перезарядки оружия NPC:**

```lua
function npc_reloading(actor, npc)
	return npc:is_weapon_reloading()
end
```

**Заставить NPC сделать выстрел:**

```lua
function shoot_npc_weapon(actor, npc)
	npc:start_weapon_shoot()
end
```

**Заставить NPC перезарядить оружие:**

```lua
function reload_npc_weapon(actor, npc)
	npc:start_weapon_reload()
end
```

## Скриптовый апдейтер пролёта пуль около актора

Для включения функционала, в `mfs_functions.script` необходимо создать функцию `on_play_whine_sound`. Внутри функции можно реализовывать то, что должно происходить при свисте пули, пролетающей мимо актора.

## Скриптовые проверки классов

### Из Call of Chernobyl:
- `is_entity_alive`
- `is_inventory_item`
- `is_inventory_owner`
- `is_actor`
- `is_custom_monster`
- `is_weapon`
- `is_outfit`
- `is_helmet` (Только в ЗП режиме)
- `is_scope`
- `is_silencer`
- `is_grenade_launcher`
- `is_weapon_magazined`
- `is_space_restrictor`
- `is_stalker`
- `is_anomaly`
- `is_monster`
- `is_trader`
- `is_hud_item`
- `is_artefact`
- `is_ammo`
- `is_weapon_gl`
- `is_inventory_box`

### Новые проверки:
- `is_food`
- `is_detector`
- `is_anomaly_detector`
- `is_torch`
- `is_antigas_filter`

## Скриптовые коллбеки

- `hud_animation_end` - окончание HUD анимации
- `key_press` - нажатие клавиши
- `key_release` - отпускание клавиши
- `key_hold` - удержание клавиши
- `mouse_move` - движение мыши
- `mouse_wheel` - колёсико мыши
- `weapon_fired` - стрельба из оружия
- `weapon_jammed` - клин оружия
- `weapon_zoom_in` - вход в зум
- `weapon_zoom_out` - выход из зума
- `weapon_magazine_empty` - пустой магазин
- `item_to_belt` - перенос предмета на пояс
- `item_to_slot` - перенос предмета в слот
- `item_to_ruck` - перенос предмета в рюкзак
- `on_foot_step` - шаг
- `on_actor_jump` - прыжок ГГ
- `on_actor_land` - приземление ГГ

## Функционал скриптового транспорта

Теперь транспорт поддерживает логические схемы.

Пример логики:
```ini
[logic]
active = ph_carfire

[ph_carfire]
path_walk = pri_wave3_btr_walk
path_fire = pri_wave3_btr_look
fire_repeat = inf
auto_fire = true
on_target_vis = actor | ph_carfight_actor2
on_death_info = pri_wave3_btr_dead
on_signal = arrived | ph_carhunt_actor %+pri_wave3_btr_arrived%
```

## Модифицированный метод start_particles

### Описание

Скриптовая функция запуска партикла `start_particles` теперь поддерживает новые аргументы.

### Новые аргументы в start_particles

| Аргумент | Тип | Описание | Значение по умолчанию |
|----------|-----|----------|-----------------------|
| **auto_stop** | `bool` | Автоматическая остановка частиц | false |
| **hud_mode** | `bool` | Установка HUD-режима | false |
| **ignore_playing** | `bool` | Игнорирование уже играющих партиклов | false |

## Прочие модифицированные методы

- Метод `play_sound` теперь возвращает `float` значение длинны звука в миллисекундах.

# Новые скриптовые методы и функции

## Метод `is_weapon_shooting()`
Проверяет, стреляет ли NPC в данный момент.

### Пример использования:
```lua
function npc_shoot(actor, npc)
    return npc:is_weapon_shooting()
end
```

Возвращает true, если NPC ведет стрельбу.

## Отладочная система `Log1`
### Настройка дебаг-логирования
```lua
-- В _g.script заменить:
function printf(fmt,...)
    log1(string.format(fmt, ...))  -- было: log(...)
end

-- Настройка отслеживаемых скриптов:
local scripts_to_print = {
    "your_script1",
    "important_script2"
    -- Удалить ненужные
}
```

### Пример использования

log1("Debug message")  -- Вывод сообщения
log1(variable)         -- Логирование переменной

**Метод is_ActorHide()** - Проверка что ГГ в укрытии (помещении)
`local check_hide = db.actor:is_ActorHide()`

**Работа с порционными предметами**  
`obj:get_portions_num()` - Получить текущее кол-во порций  
`obj:set_portions_num(u32)` - Установить кол-во порций (u32 - число)

**Смена имени ГГ**  
```lua
local new_name = game.translate_string("st_name")
db.actor:set_character_name(new_name)
local sobj = alive():object(db.actor:id())
local trader = sobj:get_trader()
trader.character_name = new_name
```

**Возможность устанавливать иконку ГГ через скрипты**
`db.actor:set_character_icon("название_иконки")`

# Работа с перекрестием прицела

## Основные методы
`level.get_target_obj()` - возвращает объект, в который сейчас целится игрок (или nil)  
`level.get_target_dist()` - возвращает расстояние до цели в метрах

Пример:
```lua
local sects = {"m_controller_e","m_controller_normal","controller_tubeman",}
local s_obj = level.get_target_obj()
if s_obj and s_obj:id() then
    sect = s_obj:section()
    local len = #sects
    for i = len, 1, -1 do 
        if sects[i] == sect then
            <<действие>>
        end
    end
end
```

# Методы работы с обморожением и температурой воздуха

## Бустеры
`eBoostFrostbiteRestore` - получить текущий статус бустера обморожения
`BoostFrostbiteRestore` - применить бустер обморожения

## Пользовательский интерфейс
`m_ind_boost_frostbite` - получить HUD-индикатор бустера обморожения

**Только Зов Припяти:**

`m_ind_frostbite` - получить HUD-индикатор текущего обморожения

## Температура воздуха

`level.air_temperature()` - метод получения текущей температуры воздуха

# Методы работы с переносимым весом

## Базовые параметры веса
`get_actor_max_weight()` - получить максимальный переносимый вес  
`set_actor_max_weight(value)` - установить максимальный переносимый вес  

## Параметры передвижения  
`get_actor_max_walk_weight()` - получить вес, при котором ГГ не может ходить  
`set_actor_max_walk_weight(value)` - установить вес, при котором ГГ не может ходить  

## Дополнительные модификаторы  
`get_additional_max_weight()` - получить добавляемый предел веса  
`set_additional_max_weight(value)` - установить добавляемый предел веса  

`get_additional_max_walk_weight()` - получить добавляемый предел веса для ходьбы  
`set_additional_max_walk_weight(value)` - установить добавляемый предел веса для ходьбы  

## Текущие значения  
`get_total_weight()` - получить текущий вес в инвентаре  
`weight()` - получить вес предмета  

### Пример использования:
```lua
-- Установка новых лимитов
db.actor:set_actor_max_weight(80)
db.actor:set_actor_max_walk_weight(70)

-- Проверка текущего веса
local current_weight = db.actor:get_total_weight()
```

# Управление вводом через скрипты

## Имитация нажатия клавиш
`send_event_key_press(key)` - имитирует нажатие клавиши  
`send_event_key_release(key)` - имитирует отпускание клавиши  
`send_event_key_hold(key)` - имитирует зажатие клавиши  
`send_event_mouse_wheel(key)` - имитирует прокрутку колеса мыши  

## Блокировка действий игрока
```lua
-- Блокировка стрельбы
level.block_player_action(key_bindings.kWPN_FIRE)

-- Разблокировка стрельбы
level.unblock_player_action(key_bindings.kWPN_FIRE)
```

## Блокировка консольных команд

```lua
-- Запрет выполнения команды
disable_command("command_name")

-- Разрешение выполнения команды
enable_command("command_name")
```

## Возможность создания новых вкладок в КПК

Пример в gamedata\scripts\pda.script. Функция `set_active_subdialog`.

## Метод SetHint(string) 
- Устанавливает текст подсказки.

# Методы level.patrol_path_add() и level.patrol_path_remove()

`level.patrol_path_remove(patrol_name)` - удаляет путь с указанным именем. Используется для удаления путей, добавленных через `level.patrol_path_add()`.

## Пример использования:

```lua
db.test_path = CPatrolPath()
db.test_path:add_point(db.actor:position())
local pp = db.test_path:point(0)
log3("dsh: level_vertex_id = %s", pp.m_level_vertex_id)
log3("dsh: test_path = %s", level.patrol_path_exists("test_path"))
level.patrol_path_add("test_path", db.test_path)
log3("dsh: test_path = %s", level.patrol_path_exists("test_path"))
local path = patrol("test_path")
log3("dsh: level_vertex_id = %s", path:level_vertex_id(0))
level.patrol_path_remove("test_path")
```

# Проигрывание скриптовых функций при взаимодействии с КПК (из ЗП)

## Настройка предмета
В секции предмета класса `D_PDA` добавить:
```ini
play_function = script_file_name.your_func
```

## Реализация функции

В скриптовом файле:

```lua
function your_func()
    xr_sound.set_sound_play(db.actor:id(), "snd_from_themes")
end
```

## Требования к sound theme

В секции звуковой темы необходимо указать:

```ini
shuffle = rnd
npc_prefix = false
play_always = true
idle = 0,0,3
```

# Метод reload_damage_and_animations для CBaseMonster

**reload_damage_and_animations()** - перезагружает анимации и секцию damage монстра.

Пример использования:
```lua
function reload(actor, npc, p)
    npc:reload_damage_and_animations()
end
```

**Примечания:**
- Вызывается для NPC-монстров
- Обязателен после изменения визуала
- Перезагружает все связанные анимации и параметры урона
- Работает только для объектов класса CBaseMonster

# Экспорт класса контейнера артефактов в Lua

**Методы работы с классом:**

```lua
-- Получить вместительность контейнера:
local size = container:get_container_size()
```

```lua
-- Установить вместительность контейнера:
container:set_container_size(5)
```

```lua
-- Проверка наличия\отсутствия места в контейнере:
if container:is_full() then
    print("Artefact container is full")
else
    print("Artefact container is empty")
end
```

```lua
-- Получение всех объектов артефактов внутри контейнера:
local artefacts_obj_list = container:get_artefacts_inside()
for artefact in artefacts_obj_list do
    print("Artefact: " .. artefact:Name())
end
```

```lua
-- Положить объект артефакта в контейнер
local artefact = level.object_by_name("af_medusa")
container:put_artefact_to_container(artefact)
```

```lua
-- Вытащить артефакт из контейнера (по объекту)
container:take_artefact_from_container(artefact)
```

```lua
-- Вытащить артефакт из контейнера (по секции)
container:take_artefact_from_container("af_medusa")
```

# Скриптовый апдейтер стрельбы ГГ
Функция `on_actor_shoot` в `mfs_functions.script` - если отсутствует, система игнорируется.

# Работа с вертексами

### Метод `level.nearest_vertex_id(Fvector)`
Возвращает ближайший level_vertex_id к указанной позиции (через перебор всех вертексов).

### Метод `cross_table():vertex(lvid):game_vertex_id()`
Для заданного level_vertex_id возвращает соответствующий game_vertex_id (работает только для текущей локации).

**Пример использования:**
```lua
local gv = cross_table():vertex(lv):game_vertex_id()
```

**Особенности:**
- `level.nearest_vertex_id` требует точный `Fvector` в качестве параметра
- Преобразование вертексов работает только в рамках текущего уровня
- Для корректной работы методов требуется загруженная cross-таблица локации

### Методы `level.valid_vertex_id()` и `level.vertex_count()`:

**level.valid_vertex_id(вертекс)**  
Проверяет валидность указанного вертекса  
Возвращает: true/false

**level.vertex_count()**  
Возвращает общее количество вертексов на уровне  
Возвращает: число

### Примеры использования:
```lua
-- Проверка вертекса
if level.valid_vertex_id(my_vertex) then
    -- Действия с валидным вертексом
end

-- Получение количества вертексов
local total_vertices = level.vertex_count()
```

## Скриптовые коллбэки

**action_wpn_fire**  
Коллбэк, вызываемый при стрельбе из оружия

## Поддержка std::string и u64 для luabind

- Добавлена возможность использования типов `std::string` и `u64` в системе привязки Lua (luabind).

# Кастомные таймеры

## Общее описание
Кастомные таймеры позволяют создавать скриптовыми методами неограниченное количество таймеров под разные цели и задачи.

## Методы работы с таймерами

### Создание таймера
```lua
level.create_custom_timer("НазваниеТаймера", время, режим)
```
- Название таймера - любая строка на латинице
- Время - целочисленный аргумент
- Режимы:
  - 0: миллисекунды (по умолчанию)
  - 1: секунды
  - 2: минуты
  - 3: часы

### Управление таймерами
```lua
level.start_custom_timer("НазваниеТаймера", время, режим)
```
- Запускает таймер
- Если время и режим не указаны - использует предыдущие настройки

```lua
level.stop_custom_timer("НазваниеТаймера")
```
- Останавливает таймер

```lua
level.reset_custom_timer("НазваниеТаймера")
```
- Сбрасывает таймер

```lua
level.delete_custom_timer("НазваниеТаймера")
```
- Полностью удаляет таймер

```lua
level.get_custom_timer("НазваниеТаймера")
```
- Возвращает текущее значение таймера

## Обработка завершения таймера
После окончания работы таймера вызывается функция из `mfs_functions.script`:

```lua
function on_custom_timer_end(name)
```
- name - название завершившегося таймера
- Внутри функции нужно проверять name и выполнять соответствующие действия

## Примеры использования

### Создание таймеров
```lua
function create_timers()
    level.create_custom_timer("TestTimer1", 50000)
    level.create_custom_timer("TestTimer2", 120, 1)
    level.create_custom_timer("TestTimer3", 10, 2)
    level.create_custom_timer("TestTimer4", 8, 3)
end
```

### Запуск таймеров
```lua
function start_timers()
    level.start_custom_timer("TestTimer1")
    level.start_custom_timer("TestTimer2")
    level.start_custom_timer("TestTimer3")
    level.start_custom_timer("TestTimer4")
end
```

### Обработка завершения
```lua
function on_custom_timer_end(name)
    if (name == "TestTimer1") then
        -- Действия для TestTimer1
    elseif (name == "TestTimer2") then
        -- Действия для TestTimer2
    elseif (name == "TestTimer3") then
        -- Действия для TestTimer3
    elseif (name == "TestTimer4") then
        -- Действия для TestTimer4
    end
end
```

# Скриптовое хранилище переменных

**Автор:** Alexander Petrov

## Описание

Скриптовое хранилище предоставляет механизм для сохранения и загрузки глобальных переменных между сессиями игры. Все данные автоматически сохраняются в сейвгеймы и могут быть переданы по сети.

## Основные функции

- **Сохранение состояния**: Автоматическое сохранение всех переменных при создании сейвгейма
- **Поддержка типов данных**: Числа, строки, таблицы
- **Иерархическая структура**: Поддержка вложенных таблиц и сложных структур данных

## Использование в скриптах

### Получение доступа к хранилищу

```lua
local xvars = get_stored_vars()
```

### Базовые операции

```lua
-- Сохранение простых значений
xvars.test = 123
xvars.name = "player_name"

-- Работа с таблицами
xvars.test2 = {}
xvars.test2.value1 = 456
xvars.test2.value2 = "string_value"

-- Вложенные структуры
xvars.inventory = {}
xvars.inventory.weapon = "ak74"
xvars.inventory.ammo = 120
```

### Особенности работы со списками

```lua
-- Создание списка
xvars.items = { "medkit", "bandage", "antirad" }

-- Преобразование в Lua таблицу для итерации
local items_table = xvars.items()
for i, v in ipairs(items_table) do
    -- действия с элементами
end

-- Рекурсивное преобразование вложенных таблиц
local full_table = xvars.data(true)
```

## Ограничения и рекомендации

- **Типы данных**: Рекомендуется использовать простые типы (числа, строки, таблицы)
- **Userdata**: Избегайте хранения объектов, векторов и других сложных типов
- **Производительность**: Большие объемы данных могут замедлять сохранение/загрузку
- **Память**: Данные хранятся в оперативной памяти до выгрузки уровня
- **Скриптовый интерфейс**: Для удобства работы с хранилищем, рекомендуется использовать скриптовый интерфейс из OGSR (ogse_unist.script)

# Lua обработчик on_motion_mark

## Описание

Система обработки маркеров анимации позволяет выполнять скриптовые функции в точные моменты времени проигрывания анимации HUD. При достижении маркера в анимации автоматически вызывается функция `on_motion_mark` с передачей имени маркера.

# Конфигурация

## Добавление маркеров в анимации
1. Откройте OMF-файл анимации в **OMF Editor** или SDK Actor Editor
2. Расставьте маркеры в нужных временных позициях
3. Задайте уникальные имена маркерам (например, `test_mark`, `test_mark_2`)

## Требования к функции обработчика
Функция должна быть добавлена в `mfs_functions.script`:
```lua
function on_motion_mark(motion_mark_name)
    -- Ваш код обработки
end
```

## Использование

### Базовый пример
```lua
function on_motion_mark(motion_mark_name)
	if motion_mark_name == "test_mark" then
		скрипт.функция()
	elseif motion_mark_name == "test_mark_2" then
        скрипт.функция()
    end
end
```

## Особенности реализации

### Поддерживаемые объекты
- **CHudItem предметы**: Оружие, устройства
- **Скриптовые анимации**: Любые анимации, проигрываемые через скрипты

### Обработка ошибок
- Если функция `on_motion_mark` отсутствует в `mfs_functions.script`, система игнорирует маркеры
- Несуществующие имена маркеров обрабатываются без ошибок

## Рекомендации

### Именование маркеров
- Используйте понятные и уникальные имена:

### Оптимизация
- Избегайте тяжелых операций в обработчике
- Используйте простые проверки условий

# Метод скриптовой замены текстур

> **Авторы:** joye-ramone, xrSimpodin
> **Статус:** Активно

## Описание
Система предоставляет скриптовые методы для динамического поиска и замены текстур во время выполнения игры. Позволяет модифицировать внешний вид объектов без перезагрузки уровня или изменения исходных ресурсов.

## Доступные функции

### texture_find(pattern)
Поиск текстур по имени или маске. Возвращает таблицу с найденными текстурами.

**Параметры:**
- `pattern` - строка, имя текстуры или маска поиска (с поддеркой `*`)

**Возвращает:**
Таблицу, где ключ - имя текстуры, значение - объект текстуры

### texture:load(new_name)
Замена текстуры на новую. Изменения применяются глобально ко всем объектам, использующим данную текстуру.

**Параметры:**
- `new_name` - строка, имя новой текстуры для загрузки

## Примеры использования

### Базовая замена текстуры
```lua
-- Поиск конкретной текстуры
log1("Поиск текстуры: act\\act_arm_perchatka_cs")
local texture_table = texture_find("act\\act_arm_perchatka_cs")
 
if texture_table then
    local texture = texture_table["act\\act_arm_perchatka_cs"]
    log1("Найдена текстура: " .. texture:get_name())
    
    -- Замена на новую текстуру
    texture:load("act\\act_arm_perchatka_cs_black")
    log1("Текстура заменена")
end
```

### Поиск по маске
```lua
-- Поиск всех текстур по маске
log1("Поиск по маске: act\\act_arm_perchatka_cs*")
local textures = texture_find("act\\act_arm_perchatka_cs*")
 
if textures then
    for name, texture in pairs(textures) do
        log1("Найдена текстура: " .. texture:get_name())
        -- Можно выполнить массовую замену
    end
end
```

### Массовая замена текстур
```lua
-- Массовая замена группы текстур
function replace_gloves_textures(new_texture_name)
    local gloves_textures = texture_find("act\\act_arm_glove*")
    
    if gloves_textures then
        for name, texture in pairs(gloves_textures) do
            log1("Замена текстуры: " .. name)
            texture:load(new_texture_name)
        end
        log1("Все текстуры перчаток заменены")
    end
end

-- Использование
replace_gloves_textures("act\\act_arm_glove_black")
```

## Особенности работы

### Глобальная замена
- Изменения применяются ко всем объектам, использующим текстуру
- Работает в реальном времени без перезагрузки
- Сохраняется до перезапуска игры

### Поддержка масок
- `*` - любое количество любых символов
- `?` - один любой символ (если поддерживается)
- Поиск по частичному совпадению имени

### Производительность
- Поиск выполняется быстро по кэшированным текстурам
- Замена требует перезагрузки текстуры в видеопамяти
- Рекомендуется выполнять массовые замены во время загрузки

---

## Система глобальных достижений

> **Автор:** DanceManiac
> **Статус:** Активно

### Описание
Система глобальных достижений предоставляет возможность создания и управления достижениями, которые сохраняются между игровыми сессиями и доступны даже без запуска конкретной игры. Достижения можно получать в любом состоянии игры, включая главное меню.

### Архитектура системы

#### Хранение данных
Достижения сохраняются в бинарный файл в папке пользователя и автоматически загружаются при старте игры. Это обеспечивает сохранность прогресса между сессиями.

#### Интеграция с игровым процессом
Система полностью интегрирована в скриптовую систему игры, что позволяет гибко управлять достижениями через Lua-скрипты.

### Методы работы с достижениями

#### Создание достижения

```lua
global_achievements.create(<имя>, <описание>, <название_иконки>)
```

Создаёт и добавляет новое достижение. Этот метод необходимо вызывать для получения достижения.

#### Удаление достижения

```lua
global_achievements.delete(<имя>)
```

Удаляет достижение с указанным именем.

#### Получение объекта достижения

```lua
local achievement = global_achievements.get(<имя>)
```

Возвращает объект достижения с указанным именем для дальнейшей работы с ним.

#### Получение таблицы всех достижений

```lua
local achievements_table = global_achievements.get_all_lua_table()
```

Возвращает все зарегистрированные достижения в виде таблицы Lua.

### Формат таблицы достижений

Таблица достижений имеет следующую структуру:

```lua
achievements = {
    {
        name = "имя_достижения_1",
        description = "Описание первого достижения", 
        icon = "icon_name_1"
    },
    {
        name = "имя_достижения_2",
        description = "Описание второго достижения",
        icon = "icon_name_2" 
    }
    -- ... дополнительные достижения
}
```

### Примеры использования

#### Создание и получение достижения

```lua
-- Создаем новое достижение
global_achievements.create("first_blood", "Уничтожить первого противника", "kill_icon")

-- Получаем объект достижения для работы с ним
local achievement = global_achievements.get("first_blood")
```

#### Работа с таблицей достижений

```lua
-- Получаем полную таблицу достижений
local achievements = global_achievements.get_all_lua_table()

-- Итерируемся по таблице и работаем с каждым достижением
for i, achievement in ipairs(achievements) do
    local name = achievement.name        -- Имя достижения
    local descr = achievement.description -- Описание достижения
    local icon = achievement.icon        -- Название иконки
    
    -- Дополнительная логика обработки
    if name == "first_blood" then
        -- Выполняем действия для конкретного достижения
    end
end
```

#### Полный пример создания глобальных достижений

```lua
-- Проверка и выдача достижения в игровом процессе
function check_achievements()
    if story_completed then
        global_achievements.create("story_complete", "Пройти основную сюжетную линию", "story_icon")
    end
	
	if founded_10_arts then
        global_achievements.create("collector", "Собрать 100 артефактов", "artifact_icon")
    end
	
	if all_locations_founded then
        global_achievements.create("explorer", "Посетить все локации", "map_icon")
    end
end
```

### Особенности реализации

- **Глобальность**: Достижения доступны для всех сохранений и игровых сессий
- **Персистентность**: Данные сохраняются автоматически без необходимости ручного управления
- **Гибкость**: Система позволяет создавать достижения для любых аспектов игрового процесса
- **Интеграция**: Полная поддержка через скриптовую систему Lua
- **Визуализация**: Возможность создания окон со списком всех достижений, в том числе в главном меню игры

### Практическое применение

Система может использоваться для:
- Отслеживания прогресса прохождения сюжета
- Награждения за коллекционные достижения
- Фиксации статистических рекордов
- Создания системы наград за исследование мира
- Реализации скрытых (Easter egg) достижений

---

[◄ На главную](./Home)