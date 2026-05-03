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

> **Автор:** DanceManiac
> **Статус:** Активно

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

> **Автор:** I-AmDead  
> **Статус:** Поддерживается в режимах Зова Припяти и Чистого Неба

## Общее описание
Данная система расширяет функционал детекторов, добавляя поддержку специальных HUD-анимаций, которые проигрываются на модели детектора при выполнении действий с предметом в другой руке. Система обеспечивает синхронизацию анимаций детектора с различными игровыми действиями.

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

## Настройка анимаций

Все анимации настраиваются в **HUD-секции детектора** (например, `[detector_advanced_hud]`). Система автоматически определяет контекст действия и выбирает соответствующую анимацию.

#### Анимации броска метательных предметов
| Параметр | Описание |
|----------|----------|
| `anm_missile_throw_begin` | Анимация **начала** броска гранаты/болта |
| `anm_missile_throw_idle` | Анимация **удержания** в замахе |
| `anm_missile_throw_end` | Анимация **завершения** броска |

#### Анимации ближнего боя
| Параметр | Описание |
|----------|----------|
| `anm_knife_kick_1` | Анимация **основного удара** ножом |
| `anm_knife_kick_2` | Анимация **альтернативного удара** ножом |

#### Анимации управления оружием
| Параметр | Описание |
|----------|----------|
| `anm_firemode` | Анимация **переключения режима стрельбы** |

#### Расширенные анимации прицеливания
| Параметр | Описание |
|----------|----------|
| `anm_idle_aim_start` | Анимация **входа** в режим прицеливания |
| `anm_idle_aim` | Анимация **статичного** прицеливания |
| `anm_idle_aim_end` | Анимация **выхода** из режима прицеливания |
| `anm_idle_aim_moving` | Анимация **ходьбы** в режиме прицеливания |
| `anm_idle_aim_moving_slow` | Анимация **медленной ходьбы** в прицеливании |
| `anm_idle_aim_moving_crouch` | Анимация **ходьбы вприсядку** в прицеливании |
| `anm_idle_aim_moving_crouch_slow` | Анимация **ходьбы в низком приседе** в прицеливании |

#### Анимации стрельбы
| Параметр | Описание |
|----------|----------|
| `anm_shoot` | Анимация **стрельбы** от бедра |
| `anm_shoot_aim` | Анимация **стрельбы** в режиме прицеливания |
| `anm_fakeshoot` | Анимация **холоского выстрела** от бедра |
| `anm_fakeshoot_aim` | Анимация **холоского выстрела** в прицеливании |

#### Анимации устройств
| Параметр | Описание |
|----------|----------|
| `anm_headlamp_on` | Анимация **включения** налобного фонаря |
| `anm_headlamp_off` | Анимация **выключения** налобного фонаря |
| `anm_nv_on` | Анимация **включения** ПНВ |
| `anm_nv_off` | Анимация **выключения** ПНВ |
| `anm_clean_mask` | Анимация **протирания** маски |

#### Анимации убирания и доставания
| Параметр | Описание |
|----------|----------|
| `anm_wpn_show` | Анимация детектора **при доставании** правой руки |
| `anm_wpn_hide` | Анимация детектора **при убирании** правой руки |

---

## Полный пример конфигурации

```ini
[detector_advanced_hud]
; Метательные предметы
anm_missile_throw_begin = detector_throw_begin
anm_missile_throw_idle = detector_throw_idle  
anm_missile_throw_end = detector_throw_end

; Ближний бой
anm_knife_kick_1 = detector_knife_1
anm_knife_kick_2 = detector_knife_2

; Управление оружием
anm_firemode = detector_firemode

; Прицеливание
anm_idle_aim_start = detector_aim_start
anm_idle_aim = detector_aim_idle
anm_idle_aim_end = detector_aim_end
anm_idle_aim_moving = detector_aim_walk
anm_idle_aim_moving_slow = detector_aim_walk_slow
anm_idle_aim_moving_crouch = detector_aim_crouch
anm_idle_aim_moving_crouch_slow = detector_aim_crouch_slow

; Стрельба
anm_shoot = detector_shoot_hip
anm_shoot_aim = detector_shoot_aim
anm_fakeshoot = detector_dryfire_hip
anm_fakeshoot_aim = detector_dryfire_aim

; Устройства
anm_headlamp_on = detector_headlamp_on
anm_headlamp_off = detector_headlamp_off
anm_nv_on = detector_nv_on
anm_nv_off = detector_nv_off
anm_clean_mask = detector_clean_mask
```

---

## Принцип работы

1.  **Автоматическое определение контекста:** Система анализирует действие игрока (бросок, стрельба, прицеливание и т.д.)
2.  **Поиск анимации:** Осуществляется поиск соответствующей анимации в HUD-секции детектора
3.  **Приоритизация:** Если анимация не найдена, система игнорирует действие

## Совместимость
- Полная обратная совместимость

Система значительно повышает иммерсивность геймплея, создавая правдоподобное взаимодействие между детектором в одной руке и другими предметами в другой.

---

[◄ На главную](./Home)