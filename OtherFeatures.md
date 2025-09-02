# Описание и инструкции для прочих нововведений:

## Название окна игры:

В `text/rus/advanced_xray.xml` можно задать название окна игры в `st_game_window_name`.

## Правки по Сидоровичу:

Теперь Сидорович поворачивает голову в пределах разумного и не будет её выворачивать. Также взята правка из OGSR Engine, для проигрывания звука непосредственно из рта торговца (с доработками от @Hrusteckiy).

## Чистое Небо: Разделены действия по аналогии с Зовом Припяти:

Движковые файлы `UIActorMenu` теперь совпадают по своей структуре с аналогичными файлами Зова Припяти.

## Поддержка отслеживания CObject`ов детекторами:

Если прописать среди артефактов какой-либо предмет в секции детекторов детектора, то прибор будет реагировать и на него.

**Демонстрация:**

https://www.youtube.com/watch?v=u1WX-8XQgww

## Поддержка дополнительных типов шейдерного ПНВ

Теперь разработчик не ограничен тремя типами шейдерных ПНВ и может создать любое количество своих собственных.

## Создание нового типа ПНВ

1. **Задание типа в броне/шлеме**  
   Укажите значение переменной `night_vision_type` больше `3` (первые три зарезервированы):  

   ```ini
   night_vision_type = 4
   ```

2. **Создание файла реализации**  
   Создайте файл с эффектом (например, `shaders\r3\nightvision_gen_4.h`).

3. **Изменения в шейдере**  
   В файле `shaders\r3\nightvision_gen_main.ps`:

   - Подключите заголовочный файл:  
     ```hlsl
     #include "nightvision_gen_4.h"
     ```

   - `night_vision_type` будет содержать значение из секции брони

   - В функции `main` добавьте условие перед `else`:  
     ```hlsl
     else if (night_vision_type.x == 4) 
         return process_night_vision_4(I);
     ```

После этого новый ПНВ будет работать.

## Возможность смотреть точки переходов в режиме bDebug

Активируется на `Mixed/Debug` сборке после нажатия кнопки `Enter` при активированной команде `dbg_draw_lchangers`.

## Опциональный урон по мутантам без учёта `protections_sect`

Если в секции монстра не найдена `protections_sect` - устанавливается `m_bSkinArmorEnabled` равное `false`.
Если `m_bSkinArmorEnabled` равен `false`, то будет считаться урон по мутантам не основываясь на `protections_sect`.

## Настройки звуков броска болта

| Параметр               | Описание                          | Пример значения          |
|-------------------------|-----------------------------------|--------------------------|
| **snd_throw_start**     | Звук начала броска                | `<путь_до_звука>`        |
| **snd_throw**          | Звук самого броска                | `<путь_до_звука>`        |

## Поддержка переключения языка в игре

Игра теперь поддерживает опцию с выбором языка. Параметром является название папки с дескрипторами внутри папки `gamedata\configs\text`, например `rus`.
Чтобы в меню название языка отображалось корректно, необходимо добавить дескриптор, id которого должен соответствовать названию папки локализации.

**Пример:**

```xml
<string id="rus">
	<text>Русский</text>
</string>
```

**Важно:**

При первом старте игры, обязательно должен быть выбран какой-то из языков. Для этого, необходимо прописать команду в дефолтные настройки файла `configs\default_controls.ltx`:

```xml
g_language rus
```

## Кнопка сна в инвентаре

**Статус:** Добавлено ✅  
**Версия:** Добавлено в vX.X.X  
**Связанные файлы:** `ui_inventory.script`, `mfs_functions.script`

### Описание

Добавлена поддержка кнопки сна непосредственно из интерфейса инвентаря. Реализация выполнена через безопасный механизм `critical = false`, что гарантирует отсутствие вылетов при отсутствии статика.

### Принцип работы
Кнопка реализована как элемент интерфейса с callback-функцией:
- **Безопасное создание:** `critical = false` предотвращает вылеты при отсутствии необходимых элементов
- **Callback-механизм:** При нажатии вызывается соответствующая функция-обработчик

### Функция обработки
В файле `mfs_functions.script` доступна функция для обработки нажатия:

```lua
function on_sleep_button()
    -- Ваш код обработки нажатия кнопки сна
    -- Пример: переключение на режим сна
    level.add_cam_effector("sleep.anm", 999, false, "")
end
```

### Пример использования

**Добавление функции:**

По умолчанию функция `on_sleep_button()` не определена. Для использования необходимо добавить её в `mfs_functions.script`:

```lua
function on_sleep_button()
    -- Реализация функционала сна
end
```

### XML-разметка кнопки
Для отображения кнопки необходимо добавить в `ui_inventory.xml` следующий код:

```xml
<sleep_button x="384" y="736" width="256" height="24" stretch="1" hint="ui_st_sleep_hint">
    <window_name>sleep_button</window_name>
    <texture>ui_inGame2_big_inventory_button</texture>
    <text font="graffiti22" align="c">ui_inv_sleep</text>
    <text_color>
        <e color="ui_6"/>
        <t color="ui_black"/>
        <d color="ui_5"/>
        <h color="ui_black"/>
    </text_color>
</sleep_button>
```

**Основные параметры кнопки:**

- Позиция: `x="384" y="736"`
- Размер: `width="256" height="24"`
- Текстура: `ui_inGame2_big_inventory_button`
- Шрифт: `graffiti22` с выравниванием по центру
- Локализация: Использует строки `ui_st_sleep_hint` (подсказка) и `ui_inv_sleep` (текст на кнопке)

## Поддержка HUD из Зова Припяти для режима Тени Чернобыля

**Авторы:** @Xottab_DUTY, @xrSimpodin
**Статус:** Активно
**Актуально для:** Режима "Тень Чернобыля" (engine_mode = soc)  

### Описание

Добавлена поддержка системы HUD из "Зова Припяти" для режима "Тень Чернобыля". Функционал позволяет использовать улучшенные модели рук и анимации из ЗП в рамках ТЧ-режима.

### Требования для активации

#### 1. Ресурсы
- Модели рук и оружия от Зова Припяти
- Анимации худа от Зова Припяти
- HUD-секции из Зова Припяти
- Текстуры и материалы в соответствующем формате

#### 2. Конфигурация actor.ltx
```ini
[actor_hud]
hands_position             = 0.0, 0.0, 0.0
hands_orientation          = 0.0, 0.0, 0.0
item_position              = 0.0, 0.0, 0.0
item_orientation           = 0.0, 0.0, 0.0

[actor_hud_0]
; базовые настройки худа
```

#### 3. Настройка брони
В секции брони необходимо добавить:
```ini
player_hud_section = section_name_hud
```

#### 4. Конфигурация оружия
Для оружия требуется указать или заменить HUD-секцию на вариант, подходящий к Зову Припяти:
```ini
[wpn_ak74]
...
hud_section = wpn_hud_ak74

[wpn_hud_ak74]
...
```

### Пример полной настройки

#### actor.ltx
```ini
[actor_hud]
hands_position             = 0.0, -0.05, 0.1
hands_orientation          = 0.0, 0.0, 0.0

[actor_hud_0]
item_position              = 0.0, 0.0, 0.0
item_orientation           = 0.0, 0.0, 0.0
```

#### Броня (outfit.ltx)
```ini
[novice_outfit]
...
player_hud_section         = actor_hud_0
```

#### Оружие (wpn_ak74.ltx)
```ini
[wpn_ak74]
...
hud_section                = wpn_hud_ak74

[wpn_hud_ak74]
zoom_hide_crosshair        = true
attach_place_idx        = 0
item_visual                = dynamics\weapons\wpn_ak74\wpn_ak74_hud.ogf

hands_position				= -0.120500,-0.180999,0.132501
hands_orientation			= -2.599998,0.000000,-2.549999

hands_position_16x9				= -0.119500,-0.199000,0.091000
hands_orientation_16x9			= -0.750000,1.700000,-4.199999

item_position				= 0.004111,0.008527,-0.005906
item_orientation			= -15.488927,-3.320898,367.220154

shell_point                = 0.017,0.054,0.17
shell_dir               = 0.0, 1.0, 0.0
shell_bone                = wpn_body

fire_point			= 0,0.042,0.684
fire_bone                            = wpn_body
fire_point2                        = 0.0,-0.011,0.553
fire_bone2                = wpn_body

anm_show						= ak74_draw
anm_hide                = ak74_holster
anm_idle                = ak74_idle
anm_idle_sprint         = ak74_idle_sprint
anm_idle_moving         = ak74_idle_moving
anm_shots               = ak74_shoot
anm_reload              = ak74_reload
anm_idle_aim            = ak74_idle_aim

anm_switch              = ak74_switch_off           ;abakan_switch_off
anm_switch_g            = ak74_switch_on           ;abakan_switch_on
anm_bore                = ak74_idle_bore

anm_hide_w_gl           = ak74_holster_w_gl
anm_show_w_gl           = ak74_draw_w_gl
anm_idle_w_gl           = ak74_idle_w_gl
anm_shots_w_gl          = ak74_shoot_w_gl
anm_reload_w_gl         = ak74_reload_w_gl
anm_idle_w_gl_aim       = ak74_idle_aim_w_gl
anm_idle_sprint_w_gl    = ak74_idle_sprint_w_gl
anm_idle_moving_w_gl    = ak74_idle_moving_w_gl
anm_bore_w_gl           = ak74_idle_bore_w_gl

anm_show_g              = ak74_draw_w_gl							;abakan_draw_grenade
anm_hide_g              = ak74_holster_w_gl						;abakan_holster_grenade
anm_idle_g              = ak74_idle_w_gl							;abakan_idle_grenade
anm_reload_g            = ak74_reload_grenade
anm_idle_g_aim          = ak74_idle_aim_w_gl						;abakan_idle_grenade
anm_shots_g             = ak74_shoot_grenade
anm_idle_sprint_g       = ak74_idle_sprint_w_gl					;abakan_idle_sprint_grenade
anm_idle_moving_g       = ak74_idle_moving_w_gl					;abakan_idle_moving_grenade
anm_bore_g              = ak74_idle_bore_w_gl


aim_hud_offset_pos				= -0.101500,0.012500,-0.018000
aim_hud_offset_rot				= -0.032500,-0.032500,0.020000

aim_hud_offset_pos_16x9                = -0.101500,0.033500,0.029000
aim_hud_offset_rot_16x9				= 0.002500,-0.002500,-0.007500

gl_hud_offset_pos               = 0,0,0;-0.053000,-0.059000,0.000000
gl_hud_offset_rot               = 0,0,0;-0.145000,0.000000,0.000000

gl_hud_offset_pos_16x9            = 0,0,0;-0.130000,0.003500,0.000500
gl_hud_offset_rot_16x9            = 0,0,0;0.052500,0.045000,-0.010000

lean_hud_offset_pos        = 0,0,0
lean_hud_offset_rot        = 0,0,0
```

### Особенности реализации

### Рекомендации по использованию

#### Для модмейкеров
1. Начинайте с базового оружия из ЗП
2. Постепенно добавляйте кастомные модели
3. Тестируйте каждое изменение на предмет артефактов
4. Создавайте бэкапы конфигураций

#### Для игроков
- Используйте только проверенные наборы ресурсов
- Отключайте функционал при возникновении проблем
- Сообщайте о найденных багах разработчикам

## Регулировка размера шрифтов и тени

**Описание:**

Добавлена возможность регулировки размера шрифтов. Для этого можно использовать команды консоли для влияния сразу на все шрифты, или переменные в секциях шрифтов, для влияния на конкретные.

### Команды консоли

- `g_font_scale_x` - Регулировка размера шрифтов по ширине
- `g_font_scale_y` - Регулировка размера шрифтов по высоте

### Реализация через переменные

- `scale_x` - Регулировка размера шрифта по ширине
- `scale_y` - Регулировка размера шрифта по высоте
- `font_shadow_disabled` - Принудительно отключить тень для этого шрифта

#### Пример реализации через переменные

```ini
[ui_font_graff_32]
scale_x = 1.0
scale_y = 1.0
font_shadow_disabled = true
...
```

## Система индикации типа погоды

**Автор:** @DanceManiac
**Статус:** Активно

### Активация и настройка

#### Конфигурация погодных циклов
В секциях погодного цикла необходимо добавить параметр `weather_type`:

```ini
[14:00:00]
...
weather_type = clear

[15:00:00] 
...
weather_type = cloudy

[16:00:00]
...
weather_type = rainy

[17:00:00]
...
weather_type = stormy

[18:00:00]
...
weather_type = foggy
```

#### Добавление иконки на HUD
Для вывода иконки на HUD интерфейс, нужно добавить соответствующий блок в файлы `ui\maingame.xml` или `ui\maingame_16.xml`:

```xml
<indicator_weather_icon x="975" y="1" width="26" height="35" stretch="1"/>
```

#### Настройка текстур иконок

В файлах `ui\textures_descr` описать текстуры иконок:

```ini
ui_inGame2_WeatherTypeIcon_clear
{
	texture = ui\icons\weather_clear
}

ui_inGame2_WeatherTypeIcon_cloudy
{
	texture = ui\icons\weather_cloudy  
}

ui_inGame2_WeatherTypeIcon_rainy
{
	texture = ui\icons\weather_rainy
}

ui_inGame2_WeatherTypeIcon_stormy
{
	texture = ui\icons\weather_stormy
}

ui_inGame2_WeatherTypeIcon_foggy
{
	texture = ui\icons\weather_foggy
}
```

### Lua методы

#### Получение информации о погоде
```lua
-- Получить текущий тип погоды
local weather_type = level.get_weather_type()

-- Получить название иконки текущей погоды
local icon_name = level.get_weather_type_icon()
```

#### Пример использования в скриптах
```lua
function update_weather_display()
    local current_weather = level.get_weather_type()
    local weather_icon = level.get_weather_type_icon()
    
	news_manager.send_tip(db.actor, "Текущий тип погоды: " .. tostring(current_weather), 0, weather_icon, 5000) -- Выводим на экран сообщение с названием и иконкой типа погоды
end
```

### Редактор погоды

#### Редактирование типа погоды
В редакторе погоды добавлена возможность устанавливать и изменять параметр `weather_type` для каждого погодного цикла.

### Особенности реализации

#### Генерация имени иконки
Имя текстуры иконки формируется по шаблону:
```
ui_inGame2_WeatherTypeIcon_<weather_type>
```

#### Кастомные типы погоды
```ini
[weather_radioactive]
weather_type = radioactive

[weather_anomalous]
weather_type = anomalous

[weather_psy]
weather_type = psy_storm
```

**Примечание:**
- Количество типов погоды и их иконок не ограничено.

### Совместимость

#### Обратная совместимость
- Погодные циклы без `weather_type` работают как раньше
- Старые конфиги не требуют изменений
- Полная обратная совместимость

# См. также

[Погода](./Weather)
[Редактор погоды](./WeatherEditor)

---

[◄ На главную](./Home)