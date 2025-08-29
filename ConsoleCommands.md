# Консольные команды Advanced X-Ray

Список консольных команд для модификации Advanced X-Ray (AXR).

## Графика

### Основные настройки
- `r2_aa_mode` – режим сглаживания
- `r2_clr_preset` – пресет цветокоррекции
- `r2_mblur` – вкл\выкл Motion Blur
- `r2_mblur_enable` – интенсивность Motion Blur
- `r2_smaa_quality` – качество SMAA
- `r2_smap_size` – размер теневых карт
- `r2_shadow_cascede_old` – старые каскады
- `r2_sun_details` – тень от травы
- `r2_ss_sunshafts_length` – длинна SS лучей
- `r2_ss_sunshafts_radius` – радиус SS лучей
- `r2_sunshafts_mode` – режим солнечных лучей
- `r2_use_flares <1-3>` – режим солнечных бликов на экране:
  - `1` - выключить
  - `2` - всегда
  - `3` - в зависимости от шлема
- `r2_lfx 0/1` – блики на экране от источников света из SFZ Project
- `r2_gloss_min` – минимальный gloss factor

### Эффекты
- `r2_raindrops` – вкл\выкл капель на экране
- `r2_rain_drops_intensity` – интенсивность капель на экране
- `r2_rain_drops_speed` – скорость капель на экране
- `r2_vignette` – вкл\выкл виньетки
- `r4_chromatic_aberration on\off` – вкл\выкл эффект хроматической аберрации
- `r4_film_grain on\off` – вкл\выкл эффект зернистости
- `r4_es_pseudo_pbr 0\1` – вкл\выкл псевдо PBR (выключен по умолчанию)

### Освещение и тени
- `r2_ssao_mode` – режим затенения
- `r2_ssao_ssdo` – SSDO затенение
- `r__actor_shadow` – вкл.\выкл тень от ГГ
- `r2_ao_debug 0-1` – отладка Ambient Occlusion

### Трава и детализация
- `r__detail_radius` – радиус отрисовки травы
- `r__detail_scale` – высота травы
- `r__detail_collision_enabled 0-1` – вкл.\выкл коллизию травы
- `r__detail_collision_radius 0.1-3.5` – радиус вокруг объекта, в котором приминается трава
- `r__detail_collision_visible_radius 5.0-70.0` – дальность обработки коллизии травы
- `r__detail_collision_angles <Fvector>` – наклоны травы при коллизии
- `r_grass_shadows_dintance 0.01-1.0` – радиус отрисовки теней травы

### Вода и отражения
- `r4_ssr_samples` – качество отражений на воде
- `r3_reflections_dist 100-1000` – дальность отрисовки отражений

### Screen Space Shaders
- `r4_screen_space_shaders on\off` – почти полное отключение аддона Screen Space Shaders
- `r4_ss_sky_debanding` – вкл.\выкл сглаживание неба SSS
- `r4_ss_flora_fix` – вкл.\выкл улучшенное освещение флоры SSS
- `r4_ss_fog` – вкл.\выкл туман SSS
- `r4_ss_indirect_light` – вкл.\выкл непрямое освещение SSS
- `r4_ss_puddles on\off` - вкл.\выкл. лужи

### Оптимизация
- `r3_no_ram_textures` – вкл\выкл дублирование текстур в ОЗУ
- `r__optimize_dynamic_geom` – уровень оптимизации динамической геометрии
- `r__optimize_shadow_geom` – вкл./выкл оптимизации теневых карт
- `r__optimize_static_geom` – уровень оптимизации статической геометрии
- `r__mt_textures_load <bool>` – вкл.\выкл многопоточную загрузку текстур

### Цветокоррекция
- `r_color_b` – интенсивность синего в цветокоррекции
- `r_color_g` – интенсивность зелёного в цветокоррекции
- `r_color_r` – интенсивность красного в цветокоррекции
- `r_saturation` – насыщенность картинки
- `r_color_drag <Fvector4>` – альтернативная команда цветокоррекции

## Игровой процесс

### Основные настройки
- `hud_type` – тип интерфейса (пустая команда, пока только перезагружает интерфейс)
- `hud_fov` – худ фов
- `cam_fov` – фов камеры
- `g_3d_scopes` – вкл\выкл 3д прицелов
- `g_pnv_in_scope` – пнв в 3д прицеле
- `g_3d_pda` – вкл\выкл 3д КПК
- `g_simple_pda` – вкл\выкл передвижение, когда КПК в зуме
- `hud_collision` – коллизия худа
- `r2_hud_dyn_effects` – вкл\выкл динам. эффектов худа
- `r2_hud_mask` – вкл\выкл худа маски
- `g_crosshair_type` – тип перекрестия прицела
- `g_advanced_crosshair <bool>` – вкл.\выкл плавающее перекрестие из OGSR
- `svp_mouse_sens 0.001-0.6` – чувствительность мыши в 3D прицелах

## Звук
- `snd_efx` – вкл\выкл EFX (вместо snd_eax)
- `snd_precache_all` – загружать все звуки при старте игры
- `snd_use_distance_delay` – задержка звуков вдалеке
- `snd_sound_speed` – через сколько звук дойдёт до ГГ

## Разное
- `ph_corpse_collision` – коллизия трупов
- `quick_save_counter` – количество быстрых сохранений
- `rs_fps_limit` – ограничение кадров
- `rs_loadingstages` – вкл.\выкл. стадии загрузки игры
- `r__shader_nvg` – вкл.\выкл. шейдерный ПНВ
- `r__wallmarks_on_skeleton` – воллмарки на моделях
- `b_script_cmd<x>` – пустая скриптовая команда типа bool
- `i_script_cmd<x>` – пустая скриптовая команда типа int
- `shaders_preset` – пресет шейдеров (настраивает команды освещения и глосса автоматически)
- `g_animated_backpack` - вкл.\выкл. анимации рюкзака при открытии инвентаря

## Отладочные команды для разработки

### Общие команды
- `g_task <task_id>` – выдать квест
- `g_money <int>` – выдать деньги герою
- `time_factor` – скорость течения игрового времени
- `kill` – убивает живность по story_id, либо на которую смотрит перекрестие
- `g_death_cam_mode <freelook|fixedlook|firsteye>` – поведение камеры при смерти героя
- `dbg_ui_redraw` – перезагрузка интерфейсов
- `hud_adjust_mode` – режим худ аджаста
- `rs_draw_fps` – показать счётчик ФПС
- `reload_system_ltx` – перезагружает system.ltx
- `reload_axr_cfg` – перезагружает конфигурацию Advanced X-Ray
- `dbg_show_material_info` - Отладочный показ материала объекта на который направлен центр экрана
- `g_language <язык>` - переключает язык в игре

### Второй вьюпорт
- `svp_image_size_k`
- `svp_frame_delay` – задержка кадров во втором вьюпорте
- `svp_frame_delay <1-3>`
- `rs_debug_second_vp` – отладка второго вьюпорта

### Спавн предметов
- `g_spawn` – спавн объекта под ногами ГГ
- `g_spawn_to_inventory` – спавн предмета в инвентарь

### Информация
- `g_info` – выдача инфопорции
- `d_info` – удаление инфопорции

### Погода
- `set_weather` – установка погоды

---

[◄ На главную](./Home)