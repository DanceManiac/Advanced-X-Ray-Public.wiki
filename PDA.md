# Параметры КПК

## Звуковые параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `snd_btn_press` | string | Путь к звуку нажатия кнопки |
| `snd_btn_release` | string | Путь к звуку отпускания кнопки |
| `snd_draw` | string | Путь к звуку доставания КПК |
| `snd_draw_empty` | string | Путь к звуку доставания разряженного КПК |
| `snd_holster` | string | Путь к звуку убирания КПК |
| `snd_holster_empty` | string | Путь к звуку убирания разряженного КПК |
| `snd_empty` | string | Путь к звуку разряженного КПК |

## Параметры освещения

| Параметр | Тип | Описание |
|----------|-----|----------|
| `light_enabled` | bool | Включение/выключение света |
| `light_shadow` | bool | Включение/выключение теней |
| `volumetric_lights` | bool | Включение/выключение объемного света |
| `volumetric_quality` | float | Качество объемного света (0.0-1.0) |
| `volumetric_distance` | float | Длина лучей объемного света |
| `volumetric_intensity` | float | Интенсивность объемного света |
| `light_type` | int | Тип источника света (0-direct, 1-point, 2-cone, 3-omnipart, 4-reflected) |
| `color_animator` | string | Название аниматора цвета света |
| `light_color` | FVector3 | Цвет света в формате RGB |
| `light_range` | float | Сила/дальность света |
| `glow_enabled` | bool | Включение/выключение свечения |
| `glow_texture` | string | Путь к текстуре свечения |
| `glow_radius` | float | Радиус свечения |

# Секция HUD

| Параметр | Тип | Описание |
|----------|-----|----------|
| `joystick_bone` | string | Название кости джойстика |

## Анимации

| Параметр | Тип | Описание |
|----------|-----|----------|
| `anm_show` | string | Анимация доставания КПК |
| `anm_show_empty` | string | Анимация доставания разряженного КПК |
| `anm_idle` | string | Стандартная анимация бездействия |
| `anm_hide` | string | Анимация убирания КПК |
| `anm_hide_empty` | string | Анимация убирания разряженного КПК |
| `anm_idle_aim` | string | Анимация приближения/прицеливания |
| `anm_idle_moving` | string | Анимация движения/ходьбы |
| `anm_idle_sprint` | string | Анимация бега |
| `anm_empty` | string | Анимация разряженного состояния |

---

[◄ На главную](./Home)