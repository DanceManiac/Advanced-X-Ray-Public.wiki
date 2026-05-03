# Основной файл конфигурации: `configs/mfs_team/adv_xr_params.ltx`

## Секция `[global]`

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `engine_mode` | `string` | `"cop"` | Режим работы движка (`"cop"` - Зов Припяти, `"cs"` - Чистое Небо), `"soc"` - Тень Чернобыля |
| `discord_app_id` | `uint64` | `745606008499601438` | ID приложения Discord Rich Presence |
| `discord_show_task` | `bool` | `true` | Отображение текущего квеста в Discord |
| `ls_tips_enabled` | `bool` | `true` | 100 советов по выживанию в Зоне |
| `developer_mode` | `bool` | `false` | Режим разработчика (доп. команды, телепортация) |
| `block_console` | `bool` | `false` | Блокировка консоли |
| `auto_snd_targets` | `bool` | `true` | Автоопределение источников звука |

## Секция `[gameplay]`

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `death_camera_mode` | `int` | `1` | Камера после смерти: `1`-freelook, `2`-fixedlook, `3`-firsteye |
| `poltergeist_visible_corpse` | `bool` | `false` | Классическая смерть полтергейстов |
| `autoreload_enabled` | `bool` | `true` | Автоперезарядка оружия |
| `distant_snd_distance` | `float` | `150.0` | Дистанция приглушения звуков (метры) |
| `torch_use_battery` | `bool` | `false` | Ограниченный заряд фонаря |
| `artefact_detector_use_battery` | `bool` | `false` | Ограниченный заряд детектора артефактов |
| `anomaly_detector_use_battery` | `bool` | `false` | Ограниченный заряд детектора аномалий |
| `limited_bolts` | `bool` | `false` | Лимитированные болты |
| `actor_thirst_enabled` | `bool` | `false` | Система жажды |
| `actor_intoxication_enabled` | `bool` | `false` | Система интоксикации |
| `actor_sleepeness_enabled` | `bool` | `false` | Система потребности во сне |
| `actor_alcoholism_enabled` | `bool` | `false` | Система алкоголизма |
| `actor_narcotism_enabled` | `bool` | `false` | Система наркозависимости |
| `actor_frostbite_enabled` | `bool` | `false` | Система обморожения |
| `artefacts_degradation` | `bool` | `false` | Деградация артефактов |
| `artefacts_degradation_mode` | `string` | `"from_belt"` | Режим деградации (`from_belt`, `from_ruck`) |
| `enable_artefacts_ranks` | `bool` | `false` | Система рангов артефактов |
| `multi_item_pickup` | `bool` | `true` | Подбор нескольких предметов |
| `show_wpn_info` | `bool` | `true` | Отображение характеристик оружия |
| `jump_and_speed_weight_calc` | `bool` | `false` | Влияние веса на скорость и прыжки |
| `hide_weapon_in_inventory` | `bool` | `false` | Скрытие оружия в инвентаре |
| `stop_actor_sprint_if_shoot` | `bool` | `false` | Остановка спринта при стрельбе |
| `enable_reload_if_sprint` | `bool` | `true` | Перезарядка во время спринта |
| `enable_antigas_filters` | `bool` | `false` | Фильтры для противогазов |
| `artefacts_infl_mode` | `string` | `"from_belt"` | Воздействие артефактов (`from_belt`, `from_ruck`, `from_ruck_only_rad`) |
| `hide_hud_on_master` | `bool` | `false` | Скрытие HUD на максимальной сложности |
| `actor_skills_enabled` | `bool` | `false` | Система навыков ГГ |
| `sleepeness_infl_on_psy_health` | `bool` | `false` | Влияние сонливости на пси-здоровье |
| `enable_limited_inventory` | `bool` | `false` | Лимитированный инвентарь |
| `enable_limited_inv_boxes` | `bool` | `false` | Включение системы лимитированных ящиков |
| `items_auto_volume` | `bool` | `false` | Авторасчёт объёма предметов (экспериментально) |
| `enable_food_irradiation` | `bool` | `false` | Облучение пищи |
| `enable_food_rotting` | `bool` | `false` | Порча еды со временем |
| `ogse_weapons_zoom_system` | `bool` | `false` | OGSE система зума |
| `enable_quick_throw_grenades` | `bool` | `true` | Быстрый бросок гранат |
| `disable_stopping_empty` | `bool` | `true` | Вкл.\выкл. отключение стоппинга, если руки пусты (Только ТЧ-режим) |
| `disable_stopping_bolt` | `bool` | `true` | Вкл.\выкл. отключение стоппинга, если в руке болт (Только ТЧ-режим) |
| `disable_stopping_grenade` | `bool` | `true` | Вкл.\выкл. отключение стоппинга, если в руке граната (Только ТЧ-режим) |

## Секция `[inventory]`

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `enable_knife_slot` | `bool` | `false` | Отображение слота для ножа |
| `enable_binocular_slot` | `bool` | `false` | Отображение слота для бинокля |
| `enable_torch_slot` | `bool` | `false` | Отображение слота для фонарика |
| `enable_backpack_slot` | `bool` | `false` | Отображение специального слота для рюкзака |
| `enable_helmet_slot` | `bool` | `false` | Отображение слота шлема. **Только для режимов Чистого Неба и Тени Чернобыля** |
| `enable_second_helmet_slot` | `bool` | `false` | Отображение слота для второго шлема |
| `enable_dosimeter_slot` | `bool` | `false` | Отображение слота для дозиметра |
| `enable_pants_slot` | `bool` | `false` | Отображение слота для штанов |
| `enable_pda_slot` | `bool` | `false` | Отображение слота для КПК |
| `enable_pistol_slot` | `bool` | `false` | Отображение слота для пистолета |
| `artefacts_count` | `int` | `5` | Количество доступных слотов для артефактов |

**Важные примечания:**
1. Для корректной работы слотов необходимо отредактировать:
   - Количество слотов под артефакты: `ui_actor_menu.xml` и `ui_actor_menu_16.xml` - параметры `dragdrop_belt` (rows_num, cols_num)
   - Слоты экипировки: `system.ltx` - параметр `slot_persistent` отключает контекстное меню и возможность выброса предметов клавишей "G"
   - Создать подходящую текстуру инвентаря, учитывающую все включенные слоты
   - Настроить правильное положение слотов на экране

## Секция `[ui_settings]`

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `colorize_values` | `bool` | `false` | Цветовое выделение значений артефактов/бустеров |
| `colorize_values_red` | `color` | `255,0,0,255` | Цвет негативных значений (RGBA) |
| `colorize_values_green` | `color` | `0,255,0,255` | Цвет позитивных значений (RGBA) |
| `colorize_values_neutral` | `color` | `170,170,170,255` | Цвет нейтральных значений (RGBA) |
| `hq_icons` | `bool` | `false` | Использование HD-иконок 100x100 (требует правок ui_icon_equipment.xml) |
| `enable_artefact_panel` | `bool` | `false` | Активация панели артефактов на HUD |
| `enable_hud_used_item_text` | `bool` | `true` | Отображение уведомлений об использовании предметов |
| `enable_pda_info_icons` | `bool` | `false` | Иконки новых сообщений в КПК |
| `enable_new_task_icon` | `bool` | `false` | Иконки новых заданий |
| `show_saved_game_name` | `bool` | `false` | Вкл.\выкл. отображение имени сделанного сохранения на экране |
| `gamesave_screenshot_size` | `u32` | `128` | Размер превью сохранений. **Не рекомендуется устанавливать значения выше 512** |
| `disable_center_cursor_global` | `bool` | `false` | Вкл.\выкл. глобальное центрирование курсора при открытии новых диалоговых окон |
| `disable_16_xml` | `bool` | `false` | Вкл.\выкл. глобальное отключение чтения `_16.xml` файлов в UI |
| `enable_smooth_scrolling` | `bool` | `false` | Вкл.\выкл. плавный скролл |
| `enable_monsters_inventory` | `bool` | `false` | Вкл.\выкл. инвентарь монстров. **Для отображения подсказки при наведении на труп монстра, необходимо внести правки в bind_monster.script** |
| `enable_mini_map` | `bool` | `true` | Вкл.\выкл. миникарту |
| `enable_compass_panel` | `bool` | `false` | Вкл.\выкл. панель компаса |

### Настройка панели артефактов
Для активации панели артефактов требуется правка `configs/ui/maingame(_16).xml`:

```xml
<artefact_panel 
  x="<int>" y="<int>" 
  width="<int>" height="<int>"
  cell_width="<int>" cell_height="<int>"
  scale="<float>"
  indent="<int>"
  vert="<0|1>"
  show_in_inv="<0|1>"
/>
```

## Система HQ-иконок 100x100

### Требования для активации:
1. Установить параметр в конфиге:
   ```ini
   hq_icons = true
   ```

2. Отредактировать файл текстур:
   ```
   gamedata\configs\ui\textures_descr\ui_icon_equipment.xml
   ```

### Пример конфигурации (ui\ui_icon_equipment.xml):
```xml
<w>
  <file name="ui\ui_icon_equipment">
    <texture id="ui_upgrade_arrow1" x="30" y="4024" width="44" height="44"/>
    <texture id="ui_upgrade_arrow2" x="142" y="4034" width="32" height="32"/>
  </file>
</w>
```

### Дополнительно:
- Исходные HQ-атласы:  
  `Game/Raw/*.tga` (Автор: Hrusteckiy)
- Гайд по редактированию:  
  [Правильная работа с атласами иконок](https://www.amk-team.ru/forum/topic/14734-pravilnaja-rabota-s-atlasami-ikonok/)

## Секция `[hud_movement_layers]`

| Тип движения | Путь к анимации камеры | Скорость | Интенсивность | Описание |
|--------------|------------------|----------|---------------|----------|
| 0 (aim_walk) | `aim_walk.anm` | 1.0 | 0.85 | Эффект при прицеливании во время ходьбы |
| 1 (aim_crouch) | `aim_walk.anm` | 0.75 | 0.5 | Эффект при прицеливании в положении сидя |
| 2 (crouch) | `newwalk.anm` | 1.0 | 0.1 | Эффект при движении в положении сидя |
| 3 (walk) | `newwalk.anm` | 1.0 | 0.1 | Эффект при обычной ходьбе |
| 4 (run) | `newwalk.anm` | 1.25 | 0.125 | Эффект при беге |
| 5 (sprint) | `newrunreload.anm` | 1.0 | 0.15 | Эффект при спринте |

## Секция `[vis_shaders_replace]`

| Исходный шейдер | Заменяющий шейдер | Тип замены | Описание |
|-----------------|-------------------|------------|----------|
| `dynamics\weapons\wpn_hand` | `models\model_pn` | Полная замена | Замена шейдера тесселяции для оружия в руках |
| `models\model` | `models\model_pn` | Частичная замена | Замена базового шейдера моделей |
| `models\weapons` | `models\model_pn` | Частичная замена | Замена шейдера для моделей оружия |

### Метод замены групп шейдеров

**Описание:**
Система замены шейдеров позволяет динамически подменять одни шейдеры на другие через конфигурационные файлы. Основное применение - замена стандартных шейдеров на расширенные версии с поддержкой дополнительных функций, таких как тесселяция.

#### Активация
Для использования системы необходимо добавить секцию `vis_shaders_replace` в конфигурационный файл.

### Конфигурация

#### Пример использования
```ini
[vis_shaders_replace]
; Замена стандартного шейдера моделей на версию с тесселяцией
models\model = models\model_pn
```

### Основное применение

#### Включение тесселяции
```ini
[vis_shaders_replace]
; Активация тесселяции для основных шейдеров
models\model = models\model_pn
```

#### Замена устаревших шейдеров
```ini
[vis_shaders_replace]
; Миграция на новые версии шейдеров (названия в качестве примера)
models\old_shader = models\new_shader
effects\legacy_effect = effects\modern_effect
```

#### Оптимизация производительности
```ini
[vis_shaders_replace]
; Замена тяжелых шейдеров на оптимизированные версии (названия в качестве примера)
models\hard = models\light
```

### Секция `[ssfx_dof]`

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `default_dof` | `float4` | `0.1, 0.25, 0.0, 0.0` | Базовые параметры глубины резкости (ближняя граница, дальняя граница, интенсивность, дополнительный параметр) |
| `focus_dof` | `float4` | `0.1, 0.25, 1.0, 0.0` | Параметры DoF при фокусировке |
| `bore_dof_enabled` | `bool` | `true` | Активация DoF при анимации входа в прицел (bore) |

### Секция `[custom_commands]`

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `integer_cmd_count` | `int` | `1` | Количество доступных целочисленных команд |
| `bool_cmd_count` | `int` | `1` | Количество доступных булевых команд |

### Секция `[color_drag_presets]`

| Пресет | ID | Описание |
|--------|----|----------|
| `clr_default` | 0 | Стандартная цветовая схема |
| `clr_sepia` | 1 | Сепия (коричневатый оттенок) |
| `clr_gray_moss` | 2 | Серо-зеленый (моховой) |
| `clr_graphite_gray` | 3 | Графитово-серый |
| `clr_zone` | 4 | Стандартная зонная цветопередача |
| `clr_warm_tone` | 5 | Теплые тона |
| `clr_blue` | 6 | Холодные синие тона |

**Важные примечания:**
1. Добавлять можно любое количество пользовательских пресетов

### Секция `[start_settings]`

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `Camera_FOV` | `float` | `55.0` | Начальное поле зрения камеры |
| `HUD_FOV` | `float` | `0.55` | Модификатор FOV для HUD |
| `color_grading_es` | `float3` | `0.5, 0.5, 0.5` | Баланс цветокоррекции Enhanced Shaders (RGB коэффициенты) |
| `r2_aref_strength` | `float` | `300.0` | Начальная сила альфы |
| `r4_normal_strength` | `Fvector4` | `0.25, 0.25, 0.85, 0.5` | Начальная сила карт нормалей. Может оказывать влияние на параллакс. **Fvector4: x - world, y - hud, z - terrain, w - trees** |
| `r__tf_mipbias` | `float` | `0.0` | Начальная чёткость текстур. Значения от -0.3 до 3.0, где -0.3 - максимальная чёткость |
| `r4_pseudo_pbr` | `int` | `1` | Вкл.\выкл. псевдо-пбр. По умолчанию 1. |
<!-- | `r4_water_waves_koef` | `float` | `0.2` | Начальный коэффициент влияния ветра на воду | -->

---

[◄ Назад](./Configuration)