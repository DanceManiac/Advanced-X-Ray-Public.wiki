# Параметры предметов

## Общие параметры

### Кастомный текст предмета

| Параметр | Тип | Описание | Пример |
|----------|-----|----------|--------|
| `item_custom_text` | string | Текст из String Table | `st_item_custom_name` |
| `item_custom_text_clr_inv` | RGB | Цвет текста в инвентаре | `100,250,100` |
| `item_custom_text_clr_hud` | RGB | Цвет текста на HUD | `100,0,250` |
| `item_custom_text_font` | string | Шрифт текста | `graffiti22` |

**Примечания:**
- Если указан только `item_custom_text_clr_inv`, он будет использоваться везде
- Если параметры не указаны, берутся из XML-ноды

## Параметры еды

### Основные характеристики

| Параметр | Тип | Описание | Значение по умолчанию |
|----------|-----|----------|----------------------|
| `eat_portions_num` | int | Количество использований | - |
| `eat_thirst` | float | Влияние на жажду | - |
| `eat_intoxication` | float | Влияние на интоксикацию | - |
| `eat_sleepeness` | float | Влияние на сонливость | - |
| `has_anim` | bool | Наличие анимации | `false` |
| `use_cam_effector` | string | Секция эффекта камеры | - |
| `hud_section` | string | Секция HUD с анимациями | - |
| `can_use` | bool | Возможность использования | `true` |
| `unlimited_usage` | bool | Бесконечное использование | `false` |

### Влияние на состояния

| Параметр | Тип | Описание |
|----------|-----|----------|
| `eat_alcoholism` | float | Влияние на алкоголизм |
| `eat_hangover` | float | Влияние на похмелье |
| `eat_narcotism` | float | Влияние на наркозависимость |
| `eat_withdrawal` | float | Влияние на ломку |
| `eat_drugs` | float | Влияние на наркотическое опьянение |
| `eat_psy_health` | float | Влияние на пси-здоровье |
| `boost_time_factor` | float | Модификатор времени действия бустеров |

## HUD параметры еды

| Параметр | Тип | Описание |
|----------|-----|----------|
| `item_visual` | string | Путь к 3D модели |
| `hands_position` | Fvector3 | Позиция рук (x,y,z) |
| `hands_position_16x9` | Fvector3 | Позиция для 16:9 |
| `hands_orientation` | Fvector3 | Поворот рук (x,y,z) |
| `hands_orientation_16x9` | Fvector3 | Поворот для 16:9 |
| `anm_use` | string | Анимация использования |
| `snd_using` | string | Звук использования |
| `single_handed_anim` | int | Тип анимации (1-одноручная, 2-двуручная) |

## Параметры фонарей

| Параметр | Тип | Описание | Пример |
|----------|-----|----------|--------|
| `max_charge_level` | float | Макс. заряд | `1.0` |
| `uncharge_speed` | float | Скорость разрядки | `0.025` |
| `snd_turn_on` | string | Звук включения | `path\inv_torch` |
| `snd_turn_off` | string | Звук выключения | `path\inv_torch` |
| `light_section` | string | Секция освещения | `torch_definition` |
| `suitable_batteries` | list | Совместимые батареи | `bat_small, bat_large` |

**Важно:** Новые фонари нужно добавлять в `actor.ltx` в переменную `attachable_items`.

# Секции описания освещения (models/objects/light_night.ltx)

## Параметры освещения фонарей

| Параметр | Тип | Допустимые значения | Описание | Пример |
|----------|-----|---------------------|----------|--------|
| `volumetric_for_actor` | int | 0/1 | Включение объемного света для фонаря игрока | `0` |
| `volumetric` | int | 0/1 | Включение объемного света для фонарей NPC | `0` |
| `volumetric_quality` | float | 0.0-1.0 | Качество объемного освещения | `0.5` |
| `volumetric_intensity` | float | 0.0-1.0 | Интенсивность объемного света | `0.5` |
| `volumetric_distance` | float | >0.0 | Дальность распространения объемного света | `0.5` |

**Пример секции:**
```ini
[torch_definition]
volumetric_for_actor = 1
volumetric = 1
volumetric_quality = 0.7
volumetric_intensity = 0.6
volumetric_distance = 1.2
```

**Примечания:**

- Параметры используются при указании секции в переменной `light_section` секции фонаря
- Значения от `0.0` до `1.0` обычно соответствуют минимальному и максимальному качеству/интенсивности
- Для отключения эффектов используйте значение `0`

---

[◄ На главную](./Home)