# Параметры детекторов артефактов

## Основные параметры

| Параметр | Тип | Описание | Значение по умолчанию |
|----------|-----|----------|----------------------|
| `max_charge_level` | float | Максимальный уровень заряда | - |
| `uncharge_speed` | float | Скорость разрядки | - |
| `suitable_batteries` | list | Список совместимых секций батареек | `torch_battery` |

## Настройки освещения

| Параметр | Тип | Описание |
|----------|-----|----------|
| `light_enabled` | bool | Включение света |
| `light_always` | bool | Постоянный свет (иначе только при обнаружении артефакта) |
| `light_shadow` | bool | Включение теней |
| `volumetric_lights` | bool | Объемный свет |
| `volumetric_quality` | float | Качество объемного света (0.0-1.0) |
| `volumetric_distance` | float | Дальность объемного света |
| `volumetric_intensity` | float | Интенсивность объемного света |
| `light_type` | int | Тип источника света (0-4) |
| `color_animator` | string | Аниматор изменения цвета |
| `light_color` | Fvector3 | Цвет света (RGB) |
| `light_range` | float | Дальность/сила света |
| `glow_enabled` | bool | Включение свечения |
| `glow_texture` | string | Текстура свечения |
| `glow_radius` | float | Радиус свечения |
| `light_flash_mode` | bool | Режим мигания |
| `flash_bone` | string | Кость для мигающего света |
| `spot_texture` | string | Путь к текстуре светового пятна |
| `light_spot_angle` | int | Угол/размер светового пятна |
| `suitable_batteries` | list | Совместимые секции батареек (по умолчанию torch_battery) |

## Настройки в HUD-секции

| Параметр | Тип | Описание |
|----------|-----|----------|
| `fire_dir` | Fvector3 | Направление света (в HUD-секции) |
| `hud_fov` | float | Пользовательское значение FOV (переопределяет консольное) |

# Ручные фонари

**Автор:** @DanceManiac
**Статус:** Активно

## Описание

Ручные фонари в Advanced X-Ray не требуют новых классов. Их можно сделать прямо на классе детектора артефактов.
Для этого, необходимо настроить только базовые параметры, параметры освещения, HUD и энергопотребления.

## Пример реализации

```ini
;;Flashlight
[device_flashlight]:tch_detector
class                                                  = DET_SIMP
cform                                                  = skeleton
visual                                                 = dynamics\devices\dev_flashlight\dev_tactical_torch.ogf
hud                                                    = device_flashlight_hud
slot                                                   = 8
animation_slot                                         = 7
cost                                                   = 200
inv_weight                                             = 0.484
inv_grid_width                                         = 1
inv_grid_height                                        = 1
inv_grid_x			                                   = 10
inv_grid_y			                                   = 8
description			                                   = st_device_flashlight_descr
inv_name			                                   = st_device_flashlight
inv_name_short		                                   = st_device_flashlight

;Заряд
max_charge_level		= 1.0 	;; Максимальный уровень заряда
uncharge_speed			= 0.05  ;; Скорость разрядки

light_enabled = true
light_always = true
light_type = 2
light_color = 0.6,0.55,0.55
light_range = 40
light_flash_mode = false
flash_bone = light_bone_2
spot_texture = internal\internal_light_torch_r2
light_spot_angle = 50

upgr_icon_path								           = ui\actor_items\ui_actor_items_1
upgr_icon_x								 	           = 0
upgr_icon_y								 	           = 100
upgr_icon_width						 	 	           = 150
upgr_icon_height						 	           = 100

attach_angle_offset                                    = -1.303,0.107,-1.702
attach_position_offset                                 = 0.14,0.001,0.02
attach_bone_name                                       = bip01_l_hand
auto_attach                                            = false

attach_angle_offset                                    = 3.062, 0.008, -1.532
attach_position_offset                                 = 0.134, -0.007, 0.09

[device_flashlight_hud]:detector_base_hud
item_position 							               = -0.053, 0.027, 0.015
item_orientation 						               = -8, -11.5,50

aim_hud_offset_pos         							   = -0.175, 0.058, -0.01
aim_hud_offset_pos_16x9								   = -0.175, 0.058, -0.01

item_visual                                            = dynamics\devices\dev_flashlight\dev_tactical_torch_hud
fire_point                                             = 0,0,-0.25
fire_direction							               = 0,0,1			;Note: engine default is 0,0,1
fire_bone                                              = light_bone_2
fire_point2                                            = 0,0,0
fire_bone2                                             = light_bone_2

anm_show                                               = tactical_torch_draw, idle_tactical_torch
anm_show_fast                                          = tactical_torch_draw, idle_tactical_torch
anm_hide                                               = tactical_torch_holster, idle_tactical_torch
anm_hide_fast                                          = tactical_torch_holster_fast, idle_tactical_torch
anm_idle                                               = tactical_torch_idle, idle_tactical_torch
anm_idle_moving                                        = tactical_torch_moving, idle_tactical_torch
anm_idle_sprint                                        = tactical_torch_sprint, idle_tactical_torch

anm_show_16x9											= tactical_torch_draw, idle_tactical_torch
anm_show_fast_16x9										= tactical_torch_draw, idle_tactical_torch
anm_hide_16x9											= tactical_torch_holster, idle_tactical_torch
anm_hide_fast_16x9										= tactical_torch_holster_fast, idle_tactical_torch
anm_idle_16x9											= tactical_torch_idle, idle_tactical_torch
anm_idle_moving_16x9									= tactical_torch_moving, idle_tactical_torch
anm_idle_sprint_16x9									= tactical_torch_sprint, idle_tactical_torch

onoff_light_range		= 0.0
```

---

# Система анимаций детекторов с предметом во второй руке

**Автор:** @I-AmDead
**Статус:** Поддерживается в режимах Зова Припяти и Чистого Неба

## Общее описание

Данная система расширяет функционал детекторов. Она добавляет поддержку специальных HUD-анимаций для детектора, пока он активен, которые проигрываются параллельно действию предмета во второй руке.

---

## Активация функционала

Функционал по умолчанию **отключен**. Для его активации необходимо явно указать это в конфигурационном файле детектора.

**Параметр настраивается в секции детектора** (например, `[detector_advanced]`):

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `detector_actions_enabled` | `bool` | `false` | Включает или выключает использование расширенных анимаций для детектора. |

**Пример включения функционала:**

```ini
[detector_advanced]
detector_actions_enabled = true
; ... остальные параметры детектора
```

---

## Настройка анимаций

Все анимации настраиваются в **HUD-секции детектора** (например, `[detector_advanced_hud]`). Система ищет соответствующие анимации по их именам при выполнении определенных действий.

### Анимации броска

Данная группа анимаций проигрывается, когда игрок бросает гранату или болт, удерживая детектор в другой руке.

| Параметр | Описание |
|----------|----------|
| `anm_wpn_missile_throw_begin` | Анимация **начала** броска. Проигрывается в момент замаха. |
| `anm_wpn_missile_throw_idle` | Анимация **удержания** гранаты/болта в замахе. Проигрывается, если игрок удерживает кнопку броска. |
| `anm_wpn_missile_throw` | Анимация **непосредственно броска**. Проигрывается в момент отпускания кнопки. |
| `anm_wpn_missile_throw_end` | Анимация **окончания** действия. Проигрывается после завершения броска, возвращая детектор в исходное положение. |

### Анимации ударов ножом

Анимации для атаки холодным оружием, когда в основной руке — нож, а в другой — детектор.

| Параметр | Описание |
|----------|----------|
| `anm_wpn_knife_kick_1` | Анимация **основного удара** ножом. |
| `anm_wpn_knife_kick_2` | Анимация **альтернативного удара** ножом. |

### Анимации управления оружием

Анимации для взаимодействия с огнестрельным оружием в основной руке.

| Параметр | Описание |
|----------|----------|
| `anm_wpn_firemode` | Анимация **переключения режима стрельбы** на основном оружии. |

### Анимации прицеливания

Группа анимаций, которые проигрываются при прицеливании из оружия в основной руке.

| Параметр | Описание |
|----------|----------|
| `anm_wpn_idle_aim_start` | Анимация **начала прицеливания** (переход в режим Aim). |
| `anm_wpn_idle_aim` | Анимация **удержания детектора в режиме прицеливания**. Проигрывается циклично, пока активен прицел. |
| `anm_wpn_idle_aim_end` | Анимация **выхода из режима прицеливания**. |

### Анимации стрельбы

Анимации, связанные с ведением огня из основного оружия.

| Параметр | Описание |
|----------|----------|
| `anm_wpn_shoot` | Анимация **стрельбы** при наличии патронов в магазине. |
| `anm_wpn_fakeshoot` | Анимация **спуска курка при пустом магазине**. |

**Пример полной конфигурации HUD-секции детектора:**

```ini
[detector_advanced_hud]
; Анимации броска
anm_wpn_missile_throw_begin    = detector_throw_begin
anm_wpn_missile_throw_idle     = detector_throw_idle
anm_wpn_missile_throw          = detector_throw
anm_wpn_missile_throw_end      = detector_throw_end

; Анимации удара ножом
anm_wpn_knife_kick_1           = detector_knife_1
anm_wpn_knife_kick_2           = detector_knife_2

; Анимации управления
anm_wpn_firemode               = detector_firemode

; Анимации прицеливания
anm_wpn_idle_aim_start         = detector_aim_start
anm_wpn_idle_aim               = detector_aim_idle
anm_wpn_idle_aim_end           = detector_aim_end

; Анимации стрельбы
anm_wpn_shoot                  = detector_shoot
anm_wpn_fakeshoot              = detector_fakeshoot
```

---

## Принцип работы и использование

1.  **Приоритет анимаций:** Когда детектор активен и в другой руке находится предмет (нож, пистолет, граната), система пытается проиграть анимацию на модели детектора, соответствующую действию с этим предметом.
2.  **Автоматическое определение:** Система автоматически определяет контекст (бросок, удар, стрельба) и выбирает соответствующую анимацию из HUD-секции детектора.
3.  **Отсутствие анимаций:** Если для какого-либо действия анимация не найдена, система либо проигнорирует его.

**Важность:**
Данный функционал значительно повышает уровень иммерсивности и вариативность геймплея.

## Совместимость
- Полная обратная совместимость

---

[◄ На главную](./Home)