# Оружейная конфигурация

## Параметры приближения к стене

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|----------------------|----------|
| `nearwall_on` | bool | false | Включение системы реакции на приближение к стене |
| `nearwall_target_hud_fov` | float | - | HUD FOV при полном приближении к стене |
| `nearwall_dist_min` | float | - | Минимальное расстояние до стены |
| `nearwall_dist_max` | float | - | Максимальное расстояние начала эффекта |
| `nearwall_speed_mod` | float | - | Скорость изменения HUD FOV |

## Настройки стрейфа

### Обычный режим (от бедра)

| Параметр | Тип | Значение | Описание |
|----------|-----|---------|----------|
| `strafe_enabled` | bool | true | Включение эффекта стрейфа |
| `strafe_transition_time` | float | 0.25 | Скорость эффекта |
| `strafe_hud_offset_pos` | Fvector3 | 0.015,0.0,0.00 | Смещение HUD при стрейфе |
| `strafe_hud_offset_rot` | Fvector3 | 0.0,0.0,4.5 | Поворот HUD при стрейфе |

### Режим прицеливания

| Параметр | Тип | Значение | Описание |
|----------|-----|---------|----------|
| `strafe_aim_enabled` | bool | false | Включение эффекта стрейфа в прицеле |
| `strafe_aim_transition_time` | float | 0.15 | Скорость эффекта |
| `strafe_aim_hud_offset_pos` | Fvector3 | 0.005,0.0,0.00 | Смещение HUD |
| `strafe_aim_hud_offset_rot` | Fvector3 | 0.0,0.0,2.5 | Поворот HUD |

## Коллизии HUD

| Параметр | Тип | Описание |
|----------|-----|----------|
| `hud_collision_enabled` | bool | Включение эффекта столкновения |
| `hud_collision_offset_pos` | Fvector3 | Смещение HUD при столкновении |
| `hud_collision_offset_pos_16x9` | Fvector3 | Смещение для 16:9 |
| `hud_collision_offset_rot` | Fvector3 | Поворот HUD при столкновении |
| `hud_collision_offset_rot_16x9` | Fvector3 | Поворот для 16:9 |

## Звуковые эффекты

| Параметр | Тип | Описание |
|----------|-----|----------|
| `snd_reflect` | string | Звук эха выстрела |
| `snd_shoot_dist` | bool | Включение далеких звуков |
| `snd_shoot_distant` | string | Звук выстрела на расстоянии |
| `snd_shoot_distant_far` | string | Звук очень далекого выстрела |

## Остальные звуки
| Параметр | Тип | Описание |
|----------|-----|----------|
| `snd_shoot_last` | string | Звук последнего выстрела |
| `snd_shoot_last_actor` | string | Альтернатива `snd_shoot_last`, если стреляет игрок |
| `snd_silncer_shoot_actor` | string | Альтернатива `snd_silncer_shoot`, если стреляет игрок |
| `snd_silncer_shoot_last` | string | Звук последнего выстрела с глушителем |
| `snd_silncer_shoot_last_actor` | string | Альтернатива `snd_silncer_shoot_last`, если стреляет игрок |
| **Звуки стрельбы в помещениях** |-----| Являются необязательными. Требуют включения параметра **`indoor_sounds_enabled`**, кроме предметов на базе класса `CExplosive` |
| `snd_shoot_indoor` | string | Звук выстрела в помещении |
| `snd_shoot_actor_indoor` | string | Альтернатива `snd_shoot_indoor`, если стреляет игрок |
| `snd_shoot_last_indoor` | string | Звук последнего выстрела в помещении |
| `snd_shoot_last_actor_indoor` | string | Альтернатива `snd_shoot_last_indoor`, если стреляет игрок |
| `snd_silncer_shoot_indoor` | string | Звук выстрела с глушителем в помещении |
| `snd_silncer_shoot_actor_indoor` | string | Альтернатива `snd_silncer_shoot_indoor`, если стреляет игрок |
| `snd_silncer_shoot_last_indoor` | string | Звук последнего выстрела с глушителем в помещении  |
| `snd_silncer_shoot_last_actor_indoor` | string | Альтернатива `snd_silncer_shoot_last_indoor`, если стреляет игрок |
| `snd_shoot_grenade_indoor` | string | Звук выстрела из пг в помещении |
| *Взрывчатые предметы* |-----| Предметы на базе класса `CExplosive` |
| `snd_explode_indoor` | string | Звук взрыва помещении |
| **Прочее** |-----|----------|
| `snd_changefiremode` | string | Звук смены режима огня |
| `snd_pump_gun` | string | Звук помпового механизма |
| `snd_change_zoom` | string | Звук изменения зума |
| `snd_zoom_in` | string | Звук входа в аим |
| `snd_zoom_out` | string | Звук выхода из аима |
| `snd_sprint_start` | string | Звук входа в спринт |
| `snd_sprint_end` | string | Звук выхода из спринта |
| `snd_sprint_idle` | string | Цикличный звук во время спринта |
| `snd_mag_shot` | string | Звук, громкость которого будет наращиваться при стрельбе, когда патронов осталось немного. |
| **Для ножей** |-----| Оружие на классе `CWeaponKnife` |
| `snd_shoot2` | string | Звук альтернативного удара. Если snd_shoot2 отсутствует, будет использоваться обычный snd_shoot |
| **Для ножей и метательных предметов** |-----| Оружие на классах `CWeaponKnife` и `CMissile` |
| `snd_draw` | string | Звук доставания |
| `snd_holster` | string | Звук убирания |
| **Для дробовиков** |-----| Оружие на классах `CWeaponShotgun` и `CWeaponAutomaticShotgun` |
| `snd_open_weapon_empty` | string | Звук начала перезарядки пустого дробовика |
| `snd_close_weapon_empty` | string | Звук окончания перезарядки пустого дробовика |
| **Для револьверов** |-----| Оружие со включенным параметром `is_revolver` |
| `snd_reload_empty` | string | Звук перезарядки, когда барабан пуст |
| `snd_reload_1` | string | Звук перезарядки, когда в барабане остался один патрон |
| `snd_reload_2` | string | Звук перезарядки, когда в барабане осталось два патрона |
| `snd_reload_3` | string | Звук перезарядки, когда в барабане осталось три патрона |
| `snd_reload_4` | string | Звук перезарядки, когда в барабане осталось четыре патрона |
| `snd_reload_5` | string | Звук перезарядки, когда в барабане осталось пять патронов |

## Прочие параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `show_ammo` | bool | Отображение информации о боеприпасах |
| `condition_shot_dec_on_hit` | float | Уменьшение прочности при попадании |
| `reload_dof` | Fvector4 | Параметры DoF при перезарядке |
| `empty_reload_dof` | Fvector4 | Параметры DoF при полной перезарядке |
| `suitable_repair_kits` | list | Совместимые ремкомплекты |
| `strap_position_alt` | Fvector3 | Позиция оружия в альт. слоте |
| `strap_orientation_alt` | Fvector3 | Поворот оружия в альт. слоте |
| `enable_bore_dof` | bool | DoF при анимациях осмотра |
| `enable_aim_anm_dir_dependency` | bool | Генерация анимаций по направлениям |
| `enable_scope_aim_move_anm` | bool | Вкл.\выкл. дополнительные анимации движения в прицеле |
| `enable_silencer_shoot_anm` | bool | Вкл.\выкл. дополнительные анимации стрельбы с глушителем |
| `enable_aim_scope_anims` | bool | Вкл.\выкл. дополнительные анимации при прицеливании с прицелом. По умолчанию true.
| `block_sil_if_gl` | bool | Блокирует установку глушителя, если установлен подствольный гранатомёт |
| `is_revolver` | bool | Является ли оружие револьвером. Включает альтернативную логику анимаций перезарядки и клина. По умолчанию false |
| `rpm_mode_2` | float | Скорострельность для первого выстрела или режимов стрельбы очередями |
| `cycle_down` | bool | Снижение скорострельности после двух выстрелов |
| `indoor_sounds_enabled` | bool | Вкл.\выкл. использование звуков стрельбы в помещениях |
| `misfire_bullet_remove` | bool | Удалять ли патрон при расклине. По умолчанию true |
| `mag_click_start_round` | int | Количество патронов, при котором начинает расти громкость щелчка при выстреле. По умолчанию 0 (автоматический режим). |
| **Для дробовиков** |-----| Оружие на классах `CWeaponShotgun` и `CWeaponAutomaticShotgun` |
| `is_bolt_riffle` | bool | Является ли оружие болтовой винтовкой. Если параметр включен, при пустом магазине будет использоваться стандартная анимация полной перезарядки, без `tri_state_reload`. **Необходимо прописать параметры anm_reload_empty и snd_reload_empty.** По умолчанию false |
| `only_tri_state_with_scope` | bool | В случае, если на болтовку повешен оптический прицел, будем всегда заряжать её по одному патрону через `tri_state_reload`. **Требует включения параметра `is_bolt_riffle`.** По умолчанию false |
| **Для метательных предметов** |-----| Оружие на классе `CMissile` |
| `is_contact_grenade` | bool | Является ли контактной гранатой. Если true - взрывается при контакте с поверхностью. По умолчанию false |
| `safe_dist_to_explode` | string | Расстояние, на котором контактные гранаты не будут взрываться. **Требует включения параметра `is_contact_grenade`** |
| **Для ручных гранатомётов** |-----| Оружие на классе `CWeaponRG6` |
| `use_add_cartridge_alt` | bool | Активирует альтернативное поведение при перезарядке, в котором заряжание каждой гранаты имеет свою анимацию. По умолчанию false. |

# Расширенные параметры оружия

## Поддержка неполной перезарядки

| Параметр | Тип | Описание |
|----------|-----|----------|
| `anm_reload_empty` | string | Анимация полной перезарядки (если не указана - используется `anm_reload`) |
| `snd_reload_empty` | string | Звук полной перезарядки |

**Логика работы:**
- Если `anm_reload_empty` указана - используется для полной перезарядки
- Если не указана - используется стандартная `anm_reload`
- Для неполной перезарядки используется `anm_reload`

## Поддержка расклина оружия

### В основной секции оружия

| Параметр | Тип | Описание |
|----------|-----|----------|
| `snd_reload_misfire` | string | Звук расклина оружия |
| `snd_reload_jammed` | string | Альтернатива `snd_reload_misfire` |
| `snd_reload_misfire_empty` | string | Звук расклина оружия, когда в магазине остаётся один патрон |
| `snd_reload_jammed_empty` | string | Альтернатива `snd_reload_misfire_empty` |
| **Двуствольные ружья** |-----|----------|
| `snd_reload_misfire_0` | string | Звук расклина разряженного оружия |
| `snd_reload_misfire_1` | string | Звук расклина оружия, когда остался один патрон |

### В HUD-секции оружия

| Параметр | Тип | Описание |
|----------|-----|----------|
| `anm_reload_misfire` | string | Анимация расклина |
| `anm_reload_misfire_empty` | string | Анимация расклина, когда в магазине остаётся один патрон |
| `anm_reload_jammed` | string | Альтернатива `anm_reload_misfire` |
| `anm_reload_jammed_empty` | string | Альтернатива `anm_reload_misfire_empty` |
| `anm_reload_w_gl_misfire` | string | Анимация расклина для оружия с подствольником |
| `anm_shots_when_aim` | string | Анимация стрельбы в режиме прицеливания |
| `anm_shots_w_gl_when_aim` | string | Анимация стрельбы из подствольника в прицеле |
| **Двуствольные ружья** |-----|----------|
| `anm_reload_misfire_0` | string | Анимация расклина разряженного оружия |
| `anm_reload_jammed_0` | string | Альтернатива `anm_reload_misfire_0` |
| `anm_reload_misfire_1` | string | Анимация расклина оружия, когда остался один патрон |
| `anm_reload_jammed_1` | string | Альтернатива `anm_reload_misfire_1` |

## Поддержка анимации заряда первого патрона (дробовики)

### В HUD-секции

| Параметр | Тип | Описание |
|----------|-----|----------|
| `anm_add_cartridge_empty` | string | Анимация заряжания первого патрона |

### В основной секции

| Параметр | Тип | Описание |
|----------|-----|----------|
| `snd_add_cartridge_empty` | string | Звук заряжания первого патрона |

**Особенности реализации:**
1. Для дробовиков с помповым механизмом
2. Анимация проигрывается только при полном отсутствии патронов
3. Звук синхронизирован с анимацией

# Расширенные анимации оружия (Gunslinger-style)

## Основные анимации

| Параметр | Описание |
|----------|----------|
| **Стрельба** |----------|
| `anm_shoot` | Базовая анимация выстрела |
| `anm_shoot_aim` | Анимация выстрела в прицеливании |
| `anm_shoot_aim_scope` | Анимация выстрела в прицеливании через оптический прицел |
| `anm_shoot_last` | Анимация последнего выстрела |
| `anm_shoot_aim_last` | Анимация последнего выстрела в прицеливании |
| `anm_shoot_aim_scope_last` | Анимация последнего выстрела в прицеливании через оптический прицел |
| `anm_shoot_jammed` | Анимация выстрела при клине |
| `anm_shoot_aim_jammed` | Анимация выстрела при клине в прицеливании |
| `anm_shoot_aim_scope_jammed` | Анимация выстрела при клине в прицеливании через оптический прицел |
| `anm_shoot_empty` | Анимация выстрела при пустом магазине |
| `anm_shoot_aim_empty` | Анимация выстрела при пустом магазине в прицеливании |
| `anm_shoot_aim_scope_empty` | Анимация выстрела при пустом магазине в прицеливании через оптический прицел |
| `anm_shoot_sil` | Анимация выстрела с глушителем |
| `anm_shoot_aim_sil` | Анимация выстрела с глушителем в прицеливании |
| `anm_shoot_aim_scope_sil` | Анимация выстрела с глушителем в прицеливании через оптический прицел |
| `anm_shoot_last_sil` | Анимация последнего выстрела с глушителем |
| `anm_shoot_aim_last_sil` | Анимация последнего выстрела с глушителем в прицеливании |
| `anm_shoot_aim_scope_last_sil` | Анимация последнего выстрела с глушителем в прицеливании через оптический прицел |
| `anm_shoot_jammed_sil` | Анимация выстрела с глушителем при клине |
| `anm_shoot_aim_jammed_sil` | Анимация выстрела с глушителем при клине в прицеливании |
| `anm_shoot_aim_scope_jammed_sil` | Анимация выстрела с глушителем при клине в прицеливании через оптический прицел |
| `anm_shoot_empty_sil` | Анимация выстрела с глушителем при пустом магазине |
| `anm_shoot_aim_empty_sil` | Анимация выстрела с глушителем при пустом магазине в прицеливании |
| `anm_shoot_aim_scope_empty_sil` | Анимация выстрела с глушителем при пустом магазине в прицеливании через оптический прицел |
| **Стрельба из ПГ** |----------|
| `anm_shoot_g` | Анимация выстрела из ПГ |
| `anm_shoot_aim_g` | Анимация выстрела из ПГ в прицеливании |
| `anm_shoot_jammed_g` | Анимация выстрела из ПГ при клине |
| `anm_shoot_aim_jammed_g` | Анимация выстрела из ПГ в прицеливании при клине |
| `anm_shoot_empty_g` | Анимация выстрела из ПГ с пустым магазином |
| `anm_shoot_aim_empty_g` | Анимация выстрела из ПГ с пустым магазином в прицеливании |
| **Стрельба с неактивным ПГ** |----------|
| `anm_shoot_w_gl` | Анимация выстрела с неактивным ПГ |
| `anm_shoot_aim_w_gl` | Анимация выстрела в прицеливании с неактивным ПГ |
| `anm_shoot_aim_scope_w_gl` | Анимация выстрела в прицеливании через оптический прицел с неактивным ПГ |
| `anm_shoot_last_w_gl` | Анимация последнего выстрела с неактивным ПГ |
| `anm_shoot_aim_last_w_gl` | Анимация последнего выстрела в прицеливании с неактивным ПГ |
| `anm_shoot_aim_scope_last_w_gl` | Анимация последнего выстрела в прицеливании через оптический прицел с неактивным ПГ |
| `anm_shoot_jammed_w_gl` | Анимация выстрела при клине с неактивным ПГ |
| `anm_shoot_aim_jammed_w_gl` | Анимация выстрела при клине в прицеливании с неактивным ПГ |
| `anm_shoot_aim_scope_jammed_w_gl` | Анимация выстрела при клине в прицеливании через оптический прицел с неактивным ПГ |
| `anm_shoot_empty_w_gl` | Анимация выстрела при пустом магазине с неактивным ПГ |
| `anm_shoot_aim_empty_w_gl` | Анимация выстрела при пустом магазине в прицеливании с неактивным ПГ |
| `anm_shoot_aim_scope_empty_w_gl` | Анимация выстрела при пустом магазине в прицеливании через оптический прицел с неактивным ПГ |
| `anm_shoot_sil_w_gl` | Анимация выстрела с глушителем с неактивным ПГ |
| `anm_shoot_aim_sil_w_gl` | Анимация выстрела с глушителем в прицеливании с неактивным ПГ |
| `anm_shoot_aim_scope_sil_w_gl` | Анимация выстрела с глушителем в прицеливании через оптический прицел с неактивным ПГ |
| `anm_shoot_last_sil_w_gl` | Анимация последнего выстрела с глушителем с неактивным ПГ |
| `anm_shoot_aim_last_sil_w_gl` | Анимация последнего выстрела с глушителем в прицеливании с неактивным ПГ |
| `anm_shoot_aim_scope_last_sil_w_gl` | Анимация последнего выстрела с глушителем в прицеливании через оптический прицел с неактивным ПГ |
| `anm_shoot_jammed_sil_w_gl` | Анимация выстрела с глушителем при клине с неактивным ПГ |
| `anm_shoot_aim_jammed_sil_w_gl` | Анимация выстрела с глушителем при клине в прицеливании с неактивным ПГ |
| `anm_shoot_aim_scope_jammed_sil_w_gl` | Анимация выстрела с глушителем при клине в прицеливании через оптический прицел с неактивным ПГ |
| `anm_shoot_empty_sil_w_gl` | Анимация выстрела с глушителем при пустом магазине с неактивным ПГ |
| `anm_shoot_aim_empty_sil_w_gl` | Анимация выстрела с глушителем при пустом магазине в прицеливании с неактивным ПГ |
| `anm_shoot_aim_scope_empty_sil_w_gl` | Анимация выстрела с глушителем при пустом магазине в прицеливании через оптический прицел с неактивным ПГ |
| **Анимации бездействия** |----------|
| `anm_idle_aim_start` | Вход в режим прицеливания |
| `anm_idle_aim_start_g` | Вход в режим прицеливания с активным ПГ |
| `anm_idle_aim_start_w_gl` | Вход в режим прицеливания с неактивным ПГ |
| `anm_idle_aim_start_jammed` | Вход в режим прицеливания, когда оружие заклинило |
| `anm_idle_aim_start_jammed_g` | Вход в режим прицеливания, когда оружие заклинило с активным ПГ |
| `anm_idle_aim_start_jammed_w_gl` | Вход в режим прицеливания, когда оружие заклинило с неактивным ПГ |
| `anm_idle_aim_start_empty` | Вход в режим прицеливания, когда оружие разряжено |
| `anm_idle_aim_start_empty_g` | Вход в режим прицеливания, когда оружие разряжено с активным ПГ |
| `anm_idle_aim_start_empty_w_gl` | Вход в режим прицеливания, когда оружие разряжено с неактивным ПГ |
| `anm_idle_aim_end` | Выход из режима прицеливания |
| `anm_idle_aim_end_g` | Выход из режима прицеливания с активным ПГ |
| `anm_idle_aim_end_w_gl` | Выход из режима прицеливания с неактивным ПГ |
| `anm_idle_aim_end_jammed` | Выход из режима прицеливания, когда оружие заклинило |
| `anm_idle_aim_end_jammed_g` | Выход из режима прицеливания, когда оружие заклинило с активным ПГ |
| `anm_idle_aim_end_jammed_w_gl` | Выход из режима прицеливания, когда оружие заклинило с неактивным ПГ |
| `anm_idle_aim_end_empty` | Выход из режима прицеливания, когда оружие разряжено |
| `anm_idle_aim_end_empty_g` | Выход из режима прицеливания, когда оружие разряжено с активным ПГ |
| `anm_idle_aim_end_empty_w_gl` | Выход из режима прицеливания, когда оружие разряжено с неактивным ПГ |
| `anm_idle_moving_crouch` | Ходьба в присяде |
| `anm_idle_moving_slow` | Медленная ходьба |
| `anm_idle_aim_moving` | Ходьба в прицеливании |
| `anm_idle_aim_scope_moving` | Ходьба в прицеле с оптикой |

## Альтернативные названия анимаций

| Параметр | Эквивалент |
|----------|-----------|
| `anm_idle_aim_g` | `anm_idle_g_aim` |
| `anm_idle_aim_w_gl` | `anm_idle_w_gl_aim` |

## Анимации смены режима огня

| Параметр | Описание |
|----------|----------|
| `anm_changefiremode_from_1_to_a` | Переключение режима стрельбы |

## Анимации при клине оружия

### Общие анимации клина
| Параметр | Описание |
|----------|----------|
| `anm_idle_jammed` | Бездействие при клине |
| `anm_idle_moving_jammed` | Ходьба при клине |
| `anm_idle_moving_slow_jammed` | Медленная ходьба при клине |
| `anm_idle_moving_crouch_jammed` | Ходьба в присяде при клине |
| `anm_idle_moving_crouch_slow_jammed` | Ходьба в низком присяде при клине |
| `anm_idle_sprint_jammed` | Бег при клине |
| `anm_reload_jammed` | Перезарядка при клине |
| `anm_show_jammed` | Доставание при клине |
| `anm_hide_jammed` | Убирание при клине |
| `anm_idle_aim_jammed` | Прицеливание при клине |

### Анимации с подствольником (неактивным)
| Параметр | Описание |
|----------|----------|
| `anm_show_jammed_w_gl` | Доставание с неактивным подствольником |
| `anm_hide_jammed_w_gl` | Убирание с неактивным подствольником |
| `anm_idle_jammed_w_gl_aim` | Прицеливание с неактивным подствольником |
| `anm_idle_jammed_w_gl` | Бездействие с неактивным подствольником |
| `anm_idle_sprint_jammed_w_gl` | Бег с неактивным подствольником |
| `anm_idle_moving_jammed_w_gl` | Ходьба с неактивным подствольником |
| `anm_idle_moving_crouch_jammed_w_gl` | Ходьба в присяде с неактивным подствольником |
| `anm_idle_moving_crouch_slow_jammed_w_gl` | Медленная ходьба в присяде с неактивным подствольником |
| `anm_idle_moving_slow_jammed_w_gl` | Медленная ходьба с неактивным подствольником |

### Анимации с подствольником (активным)
| Параметр | Описание |
|----------|----------|
| `anm_idle_jammed_g` | Доставание с активным подствольником |
| `anm_idle_sprint_jammed_g` | Бег с активным подствольником |
| `anm_idle_sprint_moving_g` | Бег с активным подствольником (без клина) |
| `anm_idle_moving_crouch_jammed_g` | Ходьба в присяде с активным подствольником |
| `anm_idle_moving_crouch_slow_jammed_g` | Медленная ходьба в присяде с активным подствольником |
| `anm_idle_moving_slow_jammed_g` | Медленная ходьба с активным подствольником |

## Анимации с пустым магазином
| Параметр | Описание |
|----------|----------|
| `anm_idle_moving_slow_empty` | Медленная ходьба с пустым магазином |
| `anm_idle_moving_crouch_empty` | Ходьба в присяде с пустым магазином |
| `anm_idle_moving_crouch_slow_empty` | Медленная ходьба в присяде с пустым магазином |

## Специальные анимации стрельбы
| Параметр | Описание |
|----------|----------|
| `anm_shots_aim_scope` | Стрельба с оптическим прицелом |
| `anm_shots_aim` | Стрельба с обычным прицелом |
| `anm_shots_sil` | Стрельба с глушителем |
| `anm_shots_last` | Выстрел последним патроном |
| `anm_shots_last_aim_scope` | Последний выстрел с оптикой |
| `anm_shots_last_aim` | Последний выстрел с обычным прицелом |
| `anm_shots_last_sil` | Последний выстрел с глушителем |

## Анимации стрельбы для двуствольных ружей
| Параметр | Описание |
|----------|----------|
| `anm_shoot_1` | Выстрел, когда заряжен 1 патрон |
| `anm_shoot_aim_1` | Выстрел в прицеле, когда заряжен 1 патрон |
| `anm_shoot_2` | Выстрел, когда заряжено 2 патрона |
| `anm_shoot_aim_2` | Выстрел в прицеле, когда заряжено 2 патрона |
| `anm_shots_1` | Альтернатива `anm_shoot_1` |
| `anm_shots_aim_1` | Альтернатива `anm_shoot_aim_1` |
| `anm_shots_2` | Альтернатива `anm_shoot_2` |
| `anm_shots_aim_2` | Альтернатива `anm_shoot_aim_2` |
| `anm_shots_last_aim_scope` | Последний выстрел с оптикой |
| `anm_shots_last_aim` | Последний выстрел с обычным прицелом |
| `anm_shots_last_sil` | Последний выстрел с глушителем |

### Анимации стрельбы с подствольником
| Параметр | Описание |
|----------|----------|
| `anm_shots_aim_scope_w_gl` | Стрельба с оптикой и подствольником |
| `anm_shots_aim_w_gl` | Стрельба с обычным прицелом и подствольником |
| `anm_shots_sil_w_gl` | Стрельба с глушителем и подствольником |
| `anm_shots_last_w_gl` | Последний выстрел с подствольником |
| `anm_shots_last_aim_scope_w_gl` | Последний выстрел с оптикой и подствольником |
| `anm_shots_last_aim_w_gl` | Последний выстрел с обычным прицелом и подствольником |
| `anm_shots_last_sil_w_gl` | Последний выстрел с глушителем и подствольником |

## Анимации осмотра оружия (bore)
| Параметр | Описание |
|----------|----------|
| `anm_bore_empty` | Осмотр с пустым магазином |
| `anm_bore_jammed` | Осмотр при клине |
| `anm_bore_g_empty` | Осмотр с активным подствольником и пустым магазином |
| `anm_bore_g_jammed` | Осмотр с активным подствольником и клином |
| `anm_bore_w_gl_empty` | Осмотр с неактивным подствольником и пустым магазином |
| `anm_bore_w_gl_jammed` | Осмотр с неактивным подствольником и клином |

## Анимации переключения режимов
| Параметр | Описание |
|----------|----------|
| `anm_switch_jammed` | Переключение патронов при клине |
| `anm_switch_empty` | Переключение патронов с пустым магазином |
| `anm_switch_g_jammed` | Переключение на подствольник при клине |
| `anm_switch_g_empty` | Переключение на подствольник с пустым магазином |
| `anm_switch_w_gl` | Gunslinger-style переключение подствольника |

## Специальные анимации для дробовиков
| Параметр | Описание |
|----------|----------|
| `anm_reload_misfire` | Перезарядка при клине (дробовики) |
| `anm_open_weapon` | Альтернатива `anm_open` |
| `anm_open_empty` | Открытие затвора с пустым магазином (дробовики) |
| `anm_open_weapon_empty` | Альтернатива `anm_open_empty` |
| `anm_close_empty` | Окончание перезарядки пустого дробовика |
| `anm_close_weapon_empty` | Альтернатива `anm_close_empty` |

## Специальные анимации ручных гранатомётов
| Параметр | Описание |
|----------|----------|
| **Для ручных гранатомётов** |-----| Оружие на классе `CWeaponRG6` при включении параметра `use_add_cartridge_alt` |
| `anm_add_cartridge_1` | Анимация заряжания первой гранаты |
| `anm_add_cartridge_2` | Анимация заряжания второй гранаты |
| `anm_add_cartridge_3` | Анимация заряжания третьей гранаты |
| `anm_add_cartridge_4` | Анимация заряжания четвёртой гранаты |
| `anm_add_cartridge_5` | Анимация заряжания пятой гранаты |
| `anm_add_cartridge_6` | Анимация заряжания шестой гранаты |

## Специальные анимации для револьверов

| Параметр | Описание |
| **Для револьверов** | Оружие со включенным параметром `is_revolver` |
| `anm_reload_empty` | Анимация перезарядки револьвера, когда барабан пуст |
| `anm_reload_1` | Анимация перезарядки револьвера, когда в барабане остался один патрон |
| `anm_reload_2` | Анимация перезарядки револьвера, когда в барабане осталось два патрона |
| `anm_reload_3` | Анимация перезарядки револьвера, когда в барабане осталось три патрона |
| `anm_reload_4` | Анимация перезарядки револьвера, когда в барабане осталось четыре патрона |
| `anm_reload_5` | Анимация перезарядки револьвера, когда в барабане осталось пять патронов |

## Альтернативные анимации стрельбы (с префиксом anm_shoot)

| Параметр | Описание | Эквивалент |
|----------|----------|------------|
| `anm_shoot_aim_scope` | Стрельба с оптическим прицелом | `anm_shots_aim_scope` |
| `anm_shoot_aim` | Стрельба с обычным прицелом | - |
| `anm_shoot_sil` | Стрельба с глушителем | - |
| `anm_shoot_last` | Выстрел последним патроном | - |
| `anm_shoot_last_aim_scope` | Последний выстрел с оптикой | - |
| `anm_shoot_last_aim` | Последний выстрел с обычным прицелом | - |
| `anm_shoot_last_sil` | Последний выстрел с глушителем | - |
| `anm_shoot_aim_scope_w_gl` | Стрельба с оптикой и подствольником | - |
| `anm_shoot_aim_w_gl` | Стрельба с обычным прицелом и подствольником | - |
| `anm_shoot_sil_w_gl` | Стрельба с глушителем и подствольником | - |
| `anm_shoot_last_w_gl` | Последний выстрел с подствольником | - |
| `anm_shoot_last_aim_scope_w_gl` | Последний выстрел с оптикой и подствольником | - |
| `anm_shoot_last_aim_w_gl` | Последний выстрел с обычным прицелом и подствольником | - |
| `anm_shoot_last_sil_w_gl` | Последний выстрел с глушителем и подствольником | - |

## Анимации клика при пустом магазине или клине

| Параметр | Описание |
|----------|----------|
| `anm_fakeshoot` | Пустой выстрел |
| `anm_fakeshoot_w_gl` | Пустой выстрел с неактивным пг |
| `anm_fakeshoot_g` | Пустой выстрел с активным пг |
| `anm_fakeshoot_jammed` | Пустой выстрел при клине |
| `anm_fakeshoot_jammed_w_gl` | Пустой выстрел при клине с неактивным пг |
| `anm_fakeshoot_jammed_g` | Пустой выстрел при клине с активным пг |
| `anm_fakeshoot_aim` | Пустой выстрел в прицеливании |
| `anm_fakeshoot_aim_w_gl` | Пустой выстрел в прицеливании с неактивным пг |
| `anm_fakeshoot_aim_g` | Пустой выстрел в прицеливании с активным пг |
| `anm_fakeshoot_aim_jammed` | Пустой выстрел в прицеливании при клине |
| `anm_fakeshoot_aim_jammed_w_gl` | Пустой выстрел в прицеливании при клине с неактивным пг |
| `anm_fakeshoot_aim_jammed_g` | Пустой выстрел в прицеливании при клине с активным пг |

### Альтернативы для двуствольных ружей

| Параметр | Описание |
|----------|----------|
| `anm_fakeshoot_0` | Пустой выстрел при пустом стволе |
| `anm_fakeshoot_1` | Пустой выстрел при одном патроне в стволе |
| `anm_fakeshoot_2` | Пустой выстрел при полностью заряженном ружье |
| `anm_fakeshoot_jammed_0` | Пустой выстрел при пустом стволе и клине |
| `anm_fakeshoot_jammed_1` | Пустой выстрел при одном патроне в стволе и клине |
| `anm_fakeshoot_jammed_2` | Пустой выстрел при полностью заряженном ружье и клине |
| `anm_fakeshoot_aim_0` | Пустой выстрел при пустом стволе в прицеливании |
| `anm_fakeshoot_aim_1` | Пустой выстрел при одном патроне в стволе в прицеливании |
| `anm_fakeshoot_aim_2` | Пустой выстрел при полностью заряженном ружье в прицеливании |
| `anm_fakeshoot_aim_jammed_0` | Пустой выстрел при пустом стволе и клине в прицеливании |
| `anm_fakeshoot_aim_jammed_1` | Пустой выстрел при одном патроне в стволе и клине в прицеливании |
| `anm_fakeshoot_aim_jammed_2` | Пустой выстрел при полностью заряженном ружье и клине в прицеливании |

## Анимации смены режима огня

### Основные анимации
| Параметр | Описание |
|----------|----------|
| `anm_changefiremode_from_a_to_1` | Переключение: Авто → Одиночный |
| `anm_changefiremode_from_1_to_2` | Переключение: Одиночный → Очередь |
| `anm_changefiremode_from_2_to_a` | Переключение: Очередь → Авто |

### Вариации с пустым магазином
| Параметр | Постфикс |
|----------|----------|
| `anm_changefiremode_from_a_to_1_empty` | `_empty` |
| `anm_changefiremode_from_1_to_2_empty` | `_empty` |
| `anm_changefiremode_from_2_to_a_empty` | `_empty` |

### Вариации при клине
| Параметр | Постфикс |
|----------|----------|
| `anm_changefiremode_from_a_to_1_jammed` | `_jammed` |
| `anm_changefiremode_from_1_to_2_jammed` | `_jammed` |
| `anm_changefiremode_from_2_to_a_jammed` | `_jammed` |

### Вариации с подствольником
| Параметр | Постфикс |
|----------|----------|
| `anm_changefiremode_from_a_to_1_g` | `_g` |
| `anm_changefiremode_from_1_to_2_g` | `_g` |
| `anm_changefiremode_from_2_to_a_g` | `_g` |
| `anm_changefiremode_from_a_to_1_w_gl` | `_w_gl` |
| `anm_changefiremode_from_1_to_2_w_gl` | `_w_gl` |
| `anm_changefiremode_from_2_to_a_w_gl` | `_w_gl` |

**Примечание:** Для гранатомёта также поддерживаются `_empty` и `_jammed` вариации.

## Упрощённые анимации смены режима
| Параметр | Описание |
|----------|----------|
| `anm_changefiremode` | Базовая анимация смены режима |
| `anm_changefiremode_jammed` | Смена режима при клине (опционально) |
| `anm_changefiremode_empty` | Смена режима с пустым магазином (опционально) |

## Анимации управления ЛЦУ и фонарём

### Базовые анимации
| Параметр | Описание |
|----------|----------|
| `anm_laser_on` | Включение лазерного целеуказателя |
| `anm_laser_off` | Выключение ЛЦУ |
| `anm_torch_on` | Включение тактического фонаря |
| `anm_torch_off` | Выключение фонаря |

### Вариации с подствольником
| Параметр | Постфикс |
|----------|----------|
| `anm_laser_on_g` | `_g` |
| `anm_laser_off_g` | `_g` |
| `anm_torch_on_g` | `_g` |
| `anm_torch_off_g` | `_g` |
| `anm_laser_on_w_gl` | `_w_gl` |
| `anm_laser_off_w_gl` | `_w_gl` |
| `anm_torch_on_w_gl` | `_w_gl` |
| `anm_torch_off_w_gl` | `_w_gl` |

**Дополнительно:** Поддерживаются вариации с `_empty` и `_jammed` для всех типов анимаций.

# Анимации движения и спринта

## Анимации ходьбы с прицеливанием

### Обычное движение
| Параметр | Направление |
|----------|-------------|
| `anm_idle_aim_moving_forward` | Вперёд |
| `anm_idle_aim_moving_back` | Назад |
| `anm_idle_aim_moving_left` | Влево |
| `anm_idle_aim_moving_right` | Вправо |

### Медленное движение (с Shift)
| Параметр | Направление |
|----------|-------------|
| `anm_idle_aim_moving_slow_forward` | Вперёд |
| `anm_idle_aim_moving_slow_back` | Назад |
| `anm_idle_aim_moving_slow_left` | Влево |
| `anm_idle_aim_moving_slow_right` | Вправо |

### В сидячем положении
| Параметр | Направление |
|----------|-------------|
| `anm_idle_aim_moving_crouch_forward` | Вперёд |
| `anm_idle_aim_moving_crouch_back` | Назад |
| `anm_idle_aim_moving_crouch_left` | Влево |
| `anm_idle_aim_moving_crouch_right` | Вправо |

### В низком сидячем положении
| Параметр | Направление |
|----------|-------------|
| `anm_idle_aim_moving_crouch_slow_forward` | Вперёд |
| `anm_idle_aim_moving_crouch_slow_back` | Назад |
| `anm_idle_aim_moving_crouch_slow_left` | Влево |
| `anm_idle_aim_moving_crouch_slow_right` | Вправо |

## Анимации с оптическим прицелом
| Параметр | Тип движения |
|----------|--------------|
| `anm_idle_aim_scope_moving` | Обычная ходьба |
| `anm_idle_aim_scope_moving_slow` | Медленная ходьба |
| `anm_idle_aim_scope_moving_crouch` | Ходьба в присядку |
| `anm_idle_aim_scope_moving_crouch_slow` | Ходьба в низкой присядке |

**Дополнительные вариации:**
- Все анимации поддерживают постфиксы `_jammed` (для клина) и `_empty` (для пустого магазина)
- Пример: `anm_idle_aim_moving_forward_jammed`, `anm_idle_aim_scope_moving_crouch_empty`

## Анимации входа/выхода из спринта

### Базовые анимации
| Параметр | Действие |
|----------|----------|
| `anm_idle_sprint_start` | Начало спринта |
| `anm_idle_sprint_end` | Окончание спринта |

### С подствольным гранатомётом
| Параметр | Состояние |
|----------|-----------|
| `anm_idle_sprint_start_g` | С активным подствольником |
| `anm_idle_sprint_end_g` | С активным подствольником |
| `anm_idle_sprint_start_w_gl` | С неактивным подствольником |
| `anm_idle_sprint_end_w_gl` | С неактивным подствольником |

### Для двустволок
| Параметр | Номер ствола |
|----------|--------------|
| `anm_idle_sprint_start_0` | Базовый вариант |
| `anm_idle_sprint_end_0` | Базовый вариант |
| `anm_idle_sprint_start_1` | Один патрон |
| `anm_idle_sprint_end_1` | Один патрон |
| `anm_idle_sprint_start_2` | Два патрона |
| `anm_idle_sprint_end_2` | Два патрона |

**Дополнительные вариации:**
- Поддерживаются постфиксы `_jammed` и `_empty`
- Пример: `anm_idle_sprint_start_jammed`, `anm_idle_sprint_end_g_empty`

## Специальные анимации
| Параметр | Описание |
|----------|----------|
| `anm_idle_empty` | Бездействие с пустым магазином |

# Конфигурация ЛЦУ и тактических фонарей

# Параметры оружия: ЛЦУ, фонари и звуки

## Настройка лазерного целеуказателя (ЛЦУ)

### Основная секция оружия

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `laser_designator_status` | int | `0` | `0` - не поддерживается, `1` - встроенный, `2` - съемный |
| `laser_attach_bone` | string | `wpn_laser` | Название кости для отображения присоединенного ЛЦУ |
| `laserdot_attach_bone` | string | - | Название кости-источника лазерного луча |
| `laser_ray_bones` | string | - | Название кости для отображения луча при включенном ЛЦУ |
| `laserdot_attach_offset` | Fvector3 | `0.0, 0.0, 0.0` | Смещение источника света лазера по XYZ, относительно `laserdot_attach_bone` |
| `laserdot_world_attach_offset` | Fvector3 | `0.0, 0.0, 0.0` | Смещение источника света лазера по XYZ, относительно `laserdot_attach_bone` для мировой модели |
| `laserdot_attach_rot` | Fvector3 | `0.0, 0.0, 1.0` | Наклон источника света ЛЦУ по XYZ |
| `laser_designator_attach_sects` | string | - | Список подсекций аттачей ЛЦУ через запятую, доступных для этого оружия |
| `laser_designator_attach_sect` | string | - | Подсекция аттача ЛЦУ в перманентном статусе для системы аттачей |
| `laser_designator_name` | string | - | Секция аддона ЛЦУ **для перманентных аддонов** без системы аттачей |
| `laser_designator_x` | int | 0 | Смещение иконки аддона ЛЦУ по X. **Для системы без аттачей и перманентных аддонов** |
| `laser_designator_y` | int | 0 | Смещение иконки аддона ЛЦУ по Y. **Для системы без аттачей и перманентных аддонов** |
| `laser_block_flashlight` | bool | false | Лазерный целеуказатель блокирует установку тактических фонарей. **Для системы без аттачей и перманентных аддонов** |

### HUD-секция оружия

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `laser_ray_bones` | string | - | Кость для отображения луча при включенном ЛЦУ |

### Подсекции ЛЦУ

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `laser_designator_name` | string | - | Секция аддона ЛЦУ с его параметрами |
| `laser_designator_x` | int | 0 | Смещение иконки аддона ЛЦУ по X |
| `laser_designator_y` | int | 0 | Смещение иконки аддона ЛЦУ по Y |
| `block_flashlight` | bool | false | Блокирует установку тактических фонарей, если данный аддон установлен |
| **Параметры для системы аттачей** |-----|-----------------------|----------|
| `attach_hud_visual` | string | - | Путь до 3D модели аттача |
| `attach_bone_hud` | string | - | Название кости оружия, к которой будет присоединён аттач |
| `hud_attach_offset` | Fvector3 | `0.0, 0.0, 0.0` | Смещение аттача по XYZ, относительно `attach_bone_hud` для HUD |
| `hud_attach_rotation` | Fvector3 | `0.0, 0.0, 0.0` | Поворот аттача по XYZ для HUD |
| `world_attach_offset` | Fvector3 | `0.0, 0.0, 0.0` | Смещение аттача по XYZ, относительно `attach_bone_hud` для мировой модели |
| `world_attach_rotation` | Fvector3 | `0.0, 0.0, 0.0` | Поворот аттача по XYZ для мировой модели |

### Основная секция аддона ЛЦУ

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `laser_light_section` | string | - | Секция с настройками освещения |

## Примеры настроек

### Оригинальная костевая система

#### Для съёмных аддонов

**Основная секция оружия:**

```ini
[wpn_beretta]
laser_designator_status = 2
laser_attach_bone = wpn_laser
laserdot_attach_bone = wpn_laser
laser_ray_bones = wpn_laser_ray
laserdot_attach_offset = 0.03, -0.05, 0.1
laserdot_world_attach_offset = 0.03, -0.05, 0.1
laser_designator_name = wpn_beretta_laser_sect
```

**HUD-секция оружия:**

```ini
[wpn_beretta_hud]
laser_ray_bones = wpn_laser_ray_hud ;; Если название отличается от мировой модели
```

**Подсекция лазерного целеуказателя:**

```ini
[wpn_beretta_laser_sect]
laser_designator_name = wpn_addon_red_laser ;; Секция самого аддона
laser_designator_x = 0
laser_designator_y = 15
```

#### Для перманентных аддонов

**Основная секция оружия:**

```ini
[wpn_beretta]
laser_designator_status = 1
laser_attach_bone = wpn_laser
laserdot_attach_bone = wpn_laser
laser_ray_bones = wpn_laser_ray
laserdot_attach_offset = 0.03, -0.05, 0.1
laserdot_world_attach_offset = 0.03, -0.05, 0.1
laser_designator_name = wpn_addon_red_laser
laser_designator_x = 0
laser_designator_y = 15
laser_block_flashlight = true
```

**HUD-секция оружия:**

```ini
[wpn_beretta_hud]
laser_ray_bones = wpn_laser_ray_hud ;; Если название отличается от мировой модели
```

### Система аттачей

#### Для съёмных аддонов

**Основная секция оружия:**

*Для одного ЛЦУ*

```ini
[wpn_beretta]
laser_designator_status = 2
laser_designator_attach_sect = beretta_laser_attach
laser_attach_bone = barrel_silencer
laserdot_attach_bone = wpn_laser
laserdot_attach_offset = 0.03, -0.05, 0.1
laserdot_world_attach_offset = 0.03, -0.05, 0.1
```

*Для оружия с несколькими доступными ЛЦУ*

```ini
[wpn_beretta]
laser_designator_status = 2
laser_designator_attach_sects = beretta_laser_ncstar_blue_laser_attach, beretta_pistol_laser_red_attach
laser_attach_bone = barrel_silencer
laserdot_attach_bone = wpn_laser
laserdot_attach_offset = 0.03, -0.05, 0.1
laserdot_world_attach_offset = 0.03, -0.05, 0.1
```

**Подсекция лазерного целеуказателя:**

```ini
[beretta_laser_attach]
laser_designator_name = wpn_addon_red_laser ;; Секция самого аддона
laser_designator_x = 0
laser_designator_y = 15

block_flashlight = true

attach_hud_visual = mfs_team\dynamics\weapons\attaches\pistol_laser_default.ogf 
attach_bone_hud = wpn_body 
hud_attach_offset = -0.005800, 0.036700, 0.186800
hud_attach_rotation = 0.000000, 0.000000, 0.000000
world_attach_offset = -0.000800, -0.038300, 0.106800
world_attach_rotation = 0.000000, 0.000000, 0.000000
```

#### Для перманентных аддонов

**Основная секция оружия:**

```ini
[wpn_beretta]
laser_designator_status = 1
laser_designator_attach_sect = beretta_laser_attach
laser_attach_bone = barrel_silencer
laserdot_attach_bone = wpn_laser
laserdot_attach_offset = 0.03, -0.05, 0.1
laserdot_world_attach_offset = 0.03, -0.05, 0.1
```

**Подсекция лазерного целеуказателя:**

```ini
[beretta_laser_attach]
laser_designator_name = wpn_addon_red_laser ;; Секция самого аддона
laser_designator_x = 0
laser_designator_y = 15

block_flashlight = true

attach_hud_visual = mfs_team\dynamics\weapons\attaches\pistol_laser_default.ogf 
attach_bone_hud = wpn_body 
hud_attach_offset = -0.005800, 0.036700, 0.186800
hud_attach_rotation = 0.000000, 0.000000, 0.000000
world_attach_offset = -0.000800, -0.038300, 0.106800
world_attach_rotation = 0.000000, 0.000000, 0.000000
```

### Апгрейды
Оружие может получать поддержку ЛЦУ через апгрейды в конфигурационных файлах.

## Настройка тактического фонаря

### Основная секция оружия

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `tactical_torch_status` | int | `0` | `0` - не поддерживается, `1` - встроенный, `2` - съемный |
| `torch_attach_bone` | string | `wpn_torch` | Название кости для отображения присоединенного фонаря |
| `torch_light_bone` | string | - | Название кости-источника света фонаря |
| `torch_cone_bones` | string | - | Название кости для отображения конуса света при включенном фонаря |
| `torch_attach_offset` | Fvector3 | `0.0, 0.0, 0.0` | Смещение источника света фонаря по XYZ, относительно `torch_light_bone` |
| `torch_omni_attach_offset` | Fvector3 | `0.0, 0.0, 0.0` | Смещение источника **omnipart** света фонаря по XYZ, относительно `torch_light_bone` |
| `torch_world_attach_offset` | Fvector3 | `0.0, 0.0, 0.0` | Смещение источника света фонаря по XYZ, относительно `torch_light_bone` для мировой модели |
| `torch_omni_world_attach_offset` | Fvector3 | `0.0, 0.0, 0.0` | Смещение источника **omnipart** света фонаря по XYZ, относительно `torch_light_bone` для мировой модели |
| `torch_attach_rot` | Fvector3 | `0.0, 0.0, 1.0` | Наклон источника света фонаря по XYZ |
| `tactical_torch_attach_sects` | string | - | Список подсекций аттачей фонарей через запятую, доступных для этого оружия |
| `tactical_torch_attach_sect` | string | - | Подсекция аттача фонаря в перманентном статусе для системы аттачей |
| `tactical_torch_name` | string | - | Секция аддона фонаря **для перманентных аддонов** без системы аттачей |
| `tactical_torch_x` | int | 0 | Смещение иконки аддона фонаря по X. **Для системы без аттачей и перманентных аддонов** |
| `tactical_torch_y` | int | 0 | Смещение иконки аддона фонаря по Y. **Для системы без аттачей и перманентных аддонов** |
| `flashlight_block_laser` | bool | false | Тактический фонарь блокирует установку лазерных целеуказателей. **Для системы без аттачей и перманентных аддонов** |

### HUD-секция оружия

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `torch_cone_bones` | string | - | Название кости для отображения конуса света при включенном фонаря для HUD. Если худовая кость отличается |

### Подсекции тактических фонарей

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `tactical_torch_name` | string | - | Секция аддона фонаря с его параметрами |
| `tactical_torch_x` | int | 0 | Смещение иконки аддона фонаря по X |
| `tactical_torch_y` | int | 0 | Смещение иконки аддона фонаря по Y |
| `block_laser` | bool | false | Блокирует установку лазерных целеуказателей, если данный аддон установлен |
| **Параметры для системы аттачей** |-----|-----------------------|----------|
| `attach_hud_visual` | string | - | Путь до 3D модели аттача |
| `attach_bone_hud` | string | - | Название кости оружия, к которой будет присоединён аттач |
| `hud_attach_offset` | Fvector3 | `0.0, 0.0, 0.0` | Смещение аттача по XYZ, относительно `attach_bone_hud` для HUD |
| `hud_attach_rotation` | Fvector3 | `0.0, 0.0, 0.0` | Поворот аттача по XYZ для HUD |
| `world_attach_offset` | Fvector3 | `0.0, 0.0, 0.0` | Смещение аттача по XYZ, относительно `attach_bone_hud` для мировой модели |
| `world_attach_rotation` | Fvector3 | `0.0, 0.0, 0.0` | Поворот аттача по XYZ для мировой модели |

### Основная секция аддона фонаря

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `flashlight_section` | string | - | Секция с настройками освещения |

## Примеры настроек

### Оригинальная костевая система

#### Для съёмных аддонов

**Основная секция оружия:**

```ini
[wpn_beretta]
tactical_torch_status = 2
torch_attach_bone = wpn_torch
torch_light_bone = wpn_torch
torch_cone_bones = wpn_torch_cone
torch_attach_offset = 0.03, -0.05, 0.1
torch_omni_attach_offset = 0.03, -0.05, 0.1
torch_world_attach_offset = 0.03, -0.05, 0.1
torch_omni_world_attach_offset = 0.03, -0.05, 0.1
tactical_torch_name = wpn_beretta_torch_sect
```

**HUD-секция оружия:**

```ini
[wpn_beretta_hud]
torch_attach_bone = wpn_torch_cone_hud ;; Если название отличается от мировой модели
```

**Подсекция лазерного целеуказателя:**

```ini
[wpn_beretta_torch_sect]
tactical_torch_name = wpn_addon_flashlight ;; Секция самого аддона
tactical_torch_x = 0
tactical_torch_y = 15
```

#### Для перманентных аддонов

**Основная секция оружия:**

```ini
[wpn_beretta]
tactical_torch_status = 1
torch_attach_bone = wpn_torch
torch_light_bone = wpn_torch
torch_cone_bones = wpn_torch_cone
torch_attach_offset = 0.03, -0.05, 0.1
torch_omni_attach_offset = 0.03, -0.05, 0.1
torch_world_attach_offset = 0.03, -0.05, 0.1
torch_omni_world_attach_offset = 0.03, -0.05, 0.1
tactical_torch_name = wpn_addon_flashlight
tactical_torch_x = 0
tactical_torch_y = 15
flashlight_block_laser = true
```

**HUD-секция оружия:**

```ini
[wpn_beretta_hud]
torch_cone_bones = wpn_torch_cone_hud ;; Если название отличается от мировой модели
```

### Система аттачей

#### Для съёмных аддонов

**Основная секция оружия:**

*Для одного фонаря*

```ini
[wpn_beretta]
tactical_torch_status = 2
tactical_torch_attach_sect = beretta_flashlight_attach
torch_attach_bone = barrel_silencer
torch_attach_offset = 0.03, -0.05, 0.1
torch_omni_attach_offset = 0.03, -0.05, 0.1
torch_world_attach_offset = 0.03, -0.05, 0.1
torch_omni_world_attach_offset = 0.03, -0.05, 0.1
```

*Для оружия с несколькими доступными фоанарями*

```ini
[wpn_beretta]
tactical_torch_status = 2
tactical_torch_attach_sects = beretta_flashlight_surefire_xc1_attach, beretta_flashlight_steiner_las_tac_2_attach, beretta_flashlight_zenit_kleh_2u_attach
torch_attach_bone = barrel_silencer
torch_attach_offset = 0.03, -0.05, 0.1
torch_omni_attach_offset = 0.03, -0.05, 0.1
torch_world_attach_offset = 0.03, -0.05, 0.1
torch_omni_world_attach_offset = 0.03, -0.05, 0.1
```

**Подсекция тактического фонаря:**

```ini
[beretta_flashlight_attach]
tactical_torch_name = wpn_addon_flashlight ;; Секция самого аддона
tactical_torch_x = 0
tactical_torch_y = 15

block_laser = true

attach_hud_visual = mfs_team\dynamics\weapons\attaches\pistol_flashlight_default.ogf 
attach_bone_hud = wpn_body 
hud_attach_offset = -0.005800, 0.036700, 0.186800
hud_attach_rotation = 0.000000, 0.000000, 0.000000
world_attach_offset = -0.000800, -0.038300, 0.106800
world_attach_rotation = 0.000000, 0.000000, 0.000000
```

#### Для перманентных аддонов

**Основная секция оружия:**

```ini
[wpn_beretta]
tactical_torch_status = 1
tactical_torch_attach_sect = beretta_flashlight_attach
torch_attach_bone = barrel_silencer
torch_attach_offset = 0.03, -0.05, 0.1
torch_omni_attach_offset = 0.03, -0.05, 0.1
torch_world_attach_offset = 0.03, -0.05, 0.1
torch_omni_world_attach_offset = 0.03, -0.05, 0.1
```

**Подсекция тактического фонаря:**

```ini
[beretta_flashlight_attach]
tactical_torch_name = wpn_addon_flashlight ;; Секция самого аддона
tactical_torch_x = 0
tactical_torch_y = 15

block_laser = true

attach_hud_visual = mfs_team\dynamics\weapons\attaches\pistol_flashlight_default.ogf 
attach_bone_hud = wpn_body 
hud_attach_offset = -0.005800, 0.036700, 0.186800
hud_attach_rotation = 0.000000, 0.000000, 0.000000
world_attach_offset = -0.000800, -0.038300, 0.106800
world_attach_rotation = 0.000000, 0.000000, 0.000000
```

### Апгрейды
Оружие может получать поддержку фонарей через апгрейды в конфигурационных файлах.

# Настройка скорости звука в оружии

**Пример использования:**

`snd_reload = weapons\toz66\bm16_reload, 1, 0, 1.25`

**Описание параметров:**
- Последнее число (1.25) - коэффициент скорости звука
- 1.0 - нормальная скорость
- >1.0 - ускорение звука (в примере +25%)
- <1.0 - замедление звука

**Особенности:**
- Меняет и скорость, и тональность звука
- Используется для синхронизации с анимациями
- Применяется ко всем звукам оружия

# Поддержка альтернативного прицеливания

**Автор:** @DanceManiac
**Статус:** Активно

**Описание:**
Режим альтернативного прицеливания позволяет переключиться на другое положение во время аима оружия. Например, основным режимом выступает оптика, а альтернативным - мушка.

## Параметры в секции оружия

| Параметр | Тип | Значения | Описание |
|----------|-----|----------|----------|
| `enable_alternative_aim` | bool | true/false | Включение/отключение альтернативного прицеливания глобально (через мушку при установленной оптике). |
| `cur_scope_aim_offsets` | bool | true/false | Включение/отключение оффсетов с прицела. Если не указано, устанавливается значение переменной `enable_alternative_aim` |

## Параметры в HUD-секции оружия

### Положение оружия
| Параметр | Тип | Формат | Описание |
|----------|-----|--------|----------|
| `aim_alt_hud_offset_pos` | Fvector3 | x,y,z | Смещение оружия при альтернативном прицеливании |
| `aim_alt_hud_offset_pos_16x9` | Fvector3 | x,y,z | Смещение для экранов 16:9 |

### Поворот оружия
| Параметр | Тип | Формат | Описание |
|----------|-----|--------|----------|
| `aim_alt_hud_offset_rot` | Fvector3 | x,y,z | Поворот оружия при альтернативном прицеливании |
| `aim_alt_hud_offset_rot_16x9` | Fvector3 | x,y,z | Поворот для экранов 16:9 |

**Примечания:**
1. Позволяет быстро переключаться между двумя режимами прицеливания
2. Параметры с суффиксом `_16x9` имеют приоритет для соответствующих разрешений экрана

## Опционально для конкретных прицелов

**Описание:**
Если альтернативное прицеливание нужно только для оружия с установленным конкретным прицелом, можно использовать настройки внутри промежуточных секций прицелов.
Это также необходимо для ситуаций, когда глобальные значения не подходят для альтернативного режима с конкретным прицелом.

## Дополнительно

При переключении режимов прицеливания, можно добавить статик с сообщением на экране в `ui_custom_msgs.xml`:

```xml
<alt_aim_switched x="16" y="690" width="800" height="30" ttl="3">
	<text font="arial_14" r="240" g="0" b="0" a="255"/>
</alt_aim_switched>
```

**Примечания:**
- Имеются в виду промежуточные прицельные секции в конфигурационных файлах оружия
- Если у оружия изначально прописан глобальный альтернативный аим, он будет перезаписан данными из прикреплённого прицела, а старое значение вернётся после отсоединения прицела.

# Новые параметры секций прицелов

| Параметр | Тип | Описание |
|----------|-----|----------|
| `enable_alternative_aim` | bool | Вкл.\выкл. альтернативное прицеливание для конкретного прицела. Перезаписывает значение из секции оружия. Если параметр включен - переменные, перечисленные ниже обязательны к добавлению. По умолчанию - false |
| `cur_scope_aim_offsets` | bool | Вкл.\выкл. оффсеты с прицела. Если не указано, устанавливается значение переменной `enable_alternative_aim` |
| `aim_hud_offset_pos` | Fvector3 | Положение оружия по XYZ в режиме прицеливания. Если не указан - будет использовать из секции HUD-а оружия |
| `aim_hud_offset_rot` | Fvector3 | Поворот оружия по XYZ в режиме прицеливания. Если не указан - будет использовать из секции HUD-а оружия |
| `aim_alt_hud_offset_pos` | Fvector3 | Положение оружия по XYZ в режиме альтернативного прицеливания |
| `aim_alt_hud_offset_rot` | Fvector3 | Поворот оружия по XYZ в режиме альтернативного прицеливания |
| `cur_scope_hud_fov` | bool | Вкл.\выкл. изменение hud_fov во время аима для данного прицела. По умолчанию - false |
| `aim_hud_fov` | float | hud_fov для стандартного аима |
| `aim_alt_hud_fov` | float | hud_fov для альтернативного аима |
| `alt_aim_zoom_factor | float | Фактор приближения альтернативного аима. Чем меньше, тем больше приближает. По умолчанию берёт значение от iron_sight_zoom_factor. |

# Система блендинг-анимаций

**Автор:** @DanceManiac
**Статус:** Активно

## Описание

Система предоставляет плавные анимированные переходы, аналогично реализованному в Improved Weapon Pack. Эффекты основаны на камерных анимациях и позволяют создать более кинематографичный и реалистичный опыт прицеливания без создания полноценных сложных анимаций.

# Таблица параметров настроек блендинга зума

## Основные параметры

| Параметр | Значение по умолчанию | Тип данных | Описание |
|----------|----------------------|----------|----------|
| **blend_aim_start** | - | string | Анимация входа в прицеливание |
| → скорость | - | float | Скорость воспроизведения анимации входа |
| → интенсивность | - | float | Сила эффекта при входе в прицеливание |
| **blend_aim_end** | - | string | Анимация выхода из прицеливания |
| → скорость | - | float | Скорость воспроизведения анимации выхода |
| → интенсивность | - | float | Сила эффекта при выходе из прицеливания |
| **blend_aim_idle** | - | string | Анимация удержания прицеливания |
| → скорость | - | float | Скорость циклической анимации |
| → интенсивность | - | float | Сила эффекта во время удержания |
| **blend_aim_start_g** | - | string | Анимация входа в прицеливание с активным ПГ |
| → скорость | - | float | Скорость воспроизведения анимации входа |
| → интенсивность | - | float | Сила эффекта при входе в прицеливание |
| **blend_aim_end_g** | - | string | Анимация выхода из прицеливания с активным ПГ |
| → скорость | - | float | Скорость воспроизведения анимации выхода |
| → интенсивность | - | float | Сила эффекта при выходе из прицеливания |
| **blend_aim_idle_g** | - | string | Анимация удержания прицеливания с активным ПГ |
| → скорость | - | float | Скорость циклической анимации |
| → интенсивность | - | float | Сила эффекта во время удержания |
| **blend_fakeshot** | - | string | Анимация попытки выстрела при пустом магазине или клине |
| → скорость | - | float | Скорость воспроизведения анимации входа |
| → интенсивность | - | float | Сила эффекта при входе в прицеливание |

## Активация и настройка

### Конфигурация в секции оружия
В HUD-секции оружия добавить параметры блендинга:

```ini
[wpn_ak74_hud]
...
blend_aim_start = zoom_in, 1.5, 0.8    ; анимация входа в прицеливание
blend_aim_end   = zoom_out, 2.0, 0.6   ; анимация выхода из прицеливания  
blend_aim_idle  = zoom_idle, 0.5, 0.3  ; анимация в режиме удержания прицеливания
blend_aim_start_g = zoom_in_gl, 1.0, 0.8 ; анимация входа в прицеливание с активным ПГ
blend_aim_end_g = zoom_out_gl, 1.5, 0.6 ; анимация выхода из прицеливания с активным ПГ
blend_aim_idle_g = zoom_idle_gl, 0.5, 0.3 ; анимация в режиме удержания прицеливания с активным ПГ
blend_fakeshot  = cam_anm_fakeshoot, 1.0, 1.0  ; анимация попытки выстрела при пустом магазине или клине
```

### Формат параметров
- **blend_aim_start** - эффект входа в прицеливание
- **blend_aim_end** - эффект выхода из прицеливания
- **blend_aim_idle** - эффект удержания прицеливания
- **blend_aim_start_g** - эффект входа в прицеливание с активным ПГ
- **blend_aim_end_g** - эффект выхода из прицеливания с активным ПГ
- **blend_aim_idle_g** - эффект удержания прицеливания с активным ПГ
- **blend_fakeshot** - эффект попытки выстрела при пустом магазине или клине

Каждый параметр содержит:
1. **Название эффекта** - файл анимации из папки `anims\blend\`
2. **Скорость** - скорость воспроизведения эффекта
3. **Интенсивность** - сила воздействия эффекта

## Структура файлов эффектов

### Расположение анимаций
Эффекты должны находиться в директории:
```
gamedata\anims\blend\
```

### Пример файловой структуры
```
gamedata\
    anims\
        blend\
            zoom_in.anm
            zoom_out.anm  
            zoom_idle.anm
            scope_shake.anm
            breath_effect.anm
```

## Параметры эффектов

### Настройки блендинга
- **Скорость (float)** - влияет на плавность перехода
  - 1.0 = стандартная скорость
  - Меньшие значения = медленнее
  - Большие значения = быстрее
- **Интенсивность (float)** - влияет на силу эффекта
  - 0.0 = минимальное воздействие
  - 1.0 = максимальное воздействие

### Примеры настроек
```ini
; Медленный плавный вход
blend_aim_start = zoom_in, 0.8, 0.5

; Быстрый резкий выход  
blend_aim_end = zoom_out, 2.5, 0.9

; Слабая тряска при удержании
blend_aim_idle = scope_shake, 1.0, 0.3

; Медленный плавный вход с пг
blend_aim_start_g = zoom_in_gl, 1.0, 0.8

; Быстрый резкий выход с пг
blend_aim_end_g = zoom_out_gl, 1.5, 0.6

; Слабая тряска при удержании с пг
blend_aim_idle_g = zoom_idle_gl, 0.5, 0.3

; Пустой выстрел
blend_fakeshot  = cam_anm_fakeshoot, 1.0, 1.0
```

## Совместимость
- Оружие без параметров блендинга работает по-старому
- Отсутствующие файлы эффектов игнорируются
- Полная обратная совместимость
- Поддерживается во всех частях игры

# Система оружейных аттачей

**Авторы:** @DanceManiac
**Статус:** Активно

## Общее описание
Система реализована на основе STCoP Engine, но с доработками:
- Аттачи к мировой модели оружия
- Поддержка всех типов аддонов, а также новых аддонов Advanced X-Ray
- Автоматическое отключение костевой системы при использовании аттачей

## Настройка глушителя (пример для АК-74)

### 1. Изменения в секции оружия

Удалить параметры:

```silencer_name```
```silencer_x```
```silencer_y```

Добавить подключение секции:

```ini
silencer_sect = test_silencer_attach
```

### 2. Создание секции аттача

```ini
[test_silencer_attach]
silencer_name = wpn_addon_silencer ; секция аддона
silencer_x = 224 ; X координата иконки
silencer_y = 13 ; Y координата иконки

attach_hud_visual = <3D модель> ; внешний вид аттача
attach_bone_hud = <имя кости оружия> ; кость крепления (по умолчанию wpn_bone)
world_attach_offset = <Fvector3> ; позиция для мировой модели
world_attach_rotation = <Fvector3> ; поворот для мировой модели
hud_attach_offset = <Fvector3> ; позиция для HUD
hud_attach_rotation = <Fvector3> ; поворот для HUD
```

## Настройка прицелов

### 1. Встроенные прицелы

В секции оружия:

```ini
scope_attach_sect = имя_секции
```

Секция аттача:

```ini
[имя_секции]
attach_hud_visual = <3D модель> ; Модель присоединяемого предмета
attach_bone_hud = <имя кости> ; Кость, к которой присоединяется аттач
world_attach_offset = <Fvector3> ; Позиция аттача на мировой модели, относительно `attack_bone_hud`
world_attach_rotation = <Fvector3> ; Поворот аттача на мировой модели
hud_attach_offset = <Fvector3> ; Позиция аттача на HUD модели, относительно `attack_bone_hud`
hud_attach_rotation = <Fvector3> ; Поворот аттача на HUD модели, относительно
```

### 2. Присоединяемые прицелы

В секции оружия:

```ini
scopes_sect = scope_ak74, scope_x2.7_ak74, scope_live_detector_ak74, scope_night_ak74
```

Для каждого прицела создать:

```ini
scope_ak74_attach_sect = имя_секции
scope_x2.7_ak74_attach_sect = имя_секции
; и так для каждого прицела
```

## Для альтернативной системы STCoP

Аналогичные параметры используются для системы прицелов из STCoP

## Настройка лазерных целеуказателей

### 1. Встроенные ЛЦУ

**Основная секция оружия:**

```ini
[wpn_beretta]
laser_designator_status = 1
laser_designator_attach_sect = beretta_laser_attach
laser_attach_bone = barrel_silencer
laserdot_attach_bone = wpn_laser
laserdot_attach_offset = 0.03, -0.05, 0.1
laserdot_world_attach_offset = 0.03, -0.05, 0.1
```

**Секция аттача:**

```ini
[beretta_laser_attach]
laser_designator_name = wpn_addon_red_laser ;; Секция самого аддона
laser_designator_x = 0
laser_designator_y = 15

block_flashlight = true

attach_hud_visual = mfs_team\dynamics\weapons\attaches\pistol_laser_default.ogf 
attach_bone_hud = wpn_body 
hud_attach_offset = -0.005800, 0.036700, 0.186800
hud_attach_rotation = 0.000000, 0.000000, 0.000000
world_attach_offset = -0.000800, -0.038300, 0.106800
world_attach_rotation = 0.000000, 0.000000, 0.000000
```

### 2. Присоединяемые ЛЦУ

**Основная секция оружия:**

*Для одного ЛЦУ*

```ini
[wpn_beretta]
laser_designator_status = 2
laser_designator_attach_sect = beretta_laser_attach
laser_attach_bone = barrel_silencer
laserdot_attach_bone = wpn_laser
laserdot_attach_offset = 0.03, -0.05, 0.1
laserdot_world_attach_offset = 0.03, -0.05, 0.1
```

*Для оружия с несколькими доступными ЛЦУ*

```ini
[wpn_beretta]
laser_designator_status = 2
laser_designator_attach_sects = beretta_laser_ncstar_blue_laser_attach, beretta_pistol_laser_red_attach
laser_attach_bone = barrel_silencer
laserdot_attach_bone = wpn_laser
laserdot_attach_offset = 0.03, -0.05, 0.1
laserdot_world_attach_offset = 0.03, -0.05, 0.1
```

**Для каждого ЛЦУ создать аналогичные секции:**

```ini
[beretta_laser_ncstar_blue_laser_attach]
laser_designator_name = wpn_addon_red_laser ;; Секция самого аддона
laser_designator_x = 0
laser_designator_y = 15

block_flashlight = true

attach_hud_visual = mfs_team\dynamics\weapons\attaches\pistol_laser_default.ogf 
attach_bone_hud = wpn_body 
hud_attach_offset = -0.005800, 0.036700, 0.186800
hud_attach_rotation = 0.000000, 0.000000, 0.000000
world_attach_offset = -0.000800, -0.038300, 0.106800
world_attach_rotation = 0.000000, 0.000000, 0.000000
```

## Настройка тактических фонарей

### 1. Встроенные фонари

**Основная секция оружия:**

```ini
[wpn_beretta]
tactical_torch_status = 1
tactical_torch_attach_sect = beretta_flashlight_attach
torch_attach_bone = barrel_silencer
torch_attach_offset = 0.03, -0.05, 0.1
torch_omni_attach_offset = 0.03, -0.05, 0.1
torch_world_attach_offset = 0.03, -0.05, 0.1
torch_omni_world_attach_offset = 0.03, -0.05, 0.1
```

**Секция аттача:**

```ini
[beretta_flashlight_attach]
tactical_torch_name = wpn_addon_flashlight ;; Секция самого аддона
tactical_torch_x = 0
tactical_torch_y = 15

block_laser = true

attach_hud_visual = mfs_team\dynamics\weapons\attaches\pistol_flashlight_default.ogf 
attach_bone_hud = wpn_body 
hud_attach_offset = -0.005800, 0.036700, 0.186800
hud_attach_rotation = 0.000000, 0.000000, 0.000000
world_attach_offset = -0.000800, -0.038300, 0.106800
world_attach_rotation = 0.000000, 0.000000, 0.000000
```

### 2. Присоединяемые фонари

**Основная секция оружия:**

*Для одного фонаря*

```ini
[wpn_beretta]
tactical_torch_status = 2
tactical_torch_attach_sect = beretta_flashlight_attach
torch_attach_bone = barrel_silencer
torch_attach_offset = 0.03, -0.05, 0.1
torch_omni_attach_offset = 0.03, -0.05, 0.1
torch_world_attach_offset = 0.03, -0.05, 0.1
torch_omni_world_attach_offset = 0.03, -0.05, 0.1
```

*Для оружия с несколькими доступными фонарями*

```ini
[wpn_beretta]
tactical_torch_status = 2
tactical_torch_attach_sects = beretta_flashlight_surefire_xc1_attach, beretta_flashlight_steiner_las_tac_2_attach, beretta_flashlight_zenit_kleh_2u_attach
torch_attach_bone = barrel_silencer
torch_attach_offset = 0.03, -0.05, 0.1
torch_omni_attach_offset = 0.03, -0.05, 0.1
torch_world_attach_offset = 0.03, -0.05, 0.1
torch_omni_world_attach_offset = 0.03, -0.05, 0.1
```

**Для каждого фонаря создать аналогичные секции:**

```ini
[beretta_flashlight_surefire_xc1_attach]
tactical_torch_name = wpn_addon_flashlight ;; Секция самого аддона
tactical_torch_x = 0
tactical_torch_y = 15

block_laser = true

attach_hud_visual = mfs_team\dynamics\weapons\attaches\pistol_flashlight_default.ogf 
attach_bone_hud = wpn_body 
hud_attach_offset = -0.005800, 0.036700, 0.186800
hud_attach_rotation = 0.000000, 0.000000, 0.000000
world_attach_offset = -0.000800, -0.038300, 0.106800
world_attach_rotation = 0.000000, 0.000000, 0.000000
```

# Специализированные секции прицелов

## Описание
Внутренние секции с настройками прицела конкретно для этого оружия.

## Нововведения

- Добавлена опциональная система чтения aim/gl_offset из текущего прицела оружия как в Gunslinger. Если прицел стоит на пушке - параметры будут читаться из него.
Таким образом, для каждого прицела можно настроить своё положение оружия в зуме.
- Теперь каждый прицел может иметь свой hud_fov для стандартного аима и альтернативного, который работает только во время зума.
При выходе из зума, возвращается тот hud_fov, который прописан в консоли (или секции оружия). При переключении режима прицела, hud_fov также меняется на альтернативный и обратно.

**Пример секции для оригинальной системы:**

```ini
scopes_sect = scope_ak74

[scope_ak74]
scope_name = wpn_addon_scope
scope_x = 47
scope_y = 0
```

**Пример секции для прицелов на системе аттачей:**

```ini
scope_attach_sect = toz34_hunter_scope_attach

[toz34_hunter_scope_attach]
attach_hud_visual = mfs_team\weapons\attaches\toz34_scope_attach2
attach_bone_hud = wpn_body
world_attach_offset = -0.030700, 0.049900, -0.037800
world_attach_rotation = 0.000000, 0.000000, 87.589996
hud_attach_offset = -0.030700, 0.049900, -0.037800
hud_attach_rotation = 0.000000, 0.000000, 87.589996
```

---

# Система оружейных анимаций действий

**Авторы:** @OGSR
**Статус:** Активно

## Общее описание

Данная система добавляет поддержку визуальных анимаций на HUD-модели оружия и метательных предметов для таких действий, как включение/выключение налобного фонаря и приборов ночного видения, протирания маски. Анимации проигрываются непосредственно на оружии, которое держит персонаж, что значительно повышает уровень погружения.
Система почти полностью портирована из OGSR Engine, но с внесенными особенностями и доработками. Для её работы необходимо настроить соответствующие звуки и имена анимаций в конфигурационных файлах.

---

## Настройка звуков

Звуки настраиваются в **секции самого оружия и метательных предметов** (например, `[wpn_abakan]` или `[wpn_grenade_f1]).

| Параметр | Тип | Описание |
|----------|-----|----------|
| `snd_headlamp_on`  | `string` | Путь до звукового файла, который проигрывается при **включении** налобного фонаря. |
| `snd_headlamp_off` | `string` | Путь до звукового файла, который проигрывается при **выключении** налобного фонаря. |
| `snd_nv_on`        | `string` | Путь до звукового файла, который проигрывается при **включении** ПНВ. |
| `snd_nv_off`       | `string` | Путь до звукового файла, который проигрывается при **выключении** ПНВ. |
| `snd_clean_mask`       | `string` | Путь до звукового файла, который проигрывается при протирании маски. |

**Пример использования в `*.ltx` файле:**

```ini
[wpn_abakan]
snd_headlamp_on = devices\torch_on
snd_headlamp_off = devices\torch_off
snd_nv_on = devices\nv_on
snd_nv_off = devices\nv_off
snd_clean_mask = devices\clean_mask
```

---

## Настройка анимаций

Анимации настраиваются в **HUD-секции оружия и метательных предметов** (например, `[wpn_abakan_hud]` или `[wpn_grenade_f1]`). Система использует сложную схему имен для поддержки различных состояний оружия.

### Структура имен анимаций

Система ищет анимацию по шаблону, который собирается из префикса и суффиксов, отражающих состояние оружия.

**Базовые префиксы:**
- `anm_headlamp_on` - анимация **включения** фонаря.
- `anm_headlamp_off` - анимация **выключения** фонаря.
- `anm_nv_on` - анимация **включения** ПНВ.
- `anm_nv_off` - анимация **выключения** ПНВ.
- `anm_clean_mask` - анимация протирания маски.

**Суффиксы (добавляются к префиксу):**
- `_w_gl`    - анимация проигрывается, если **установлен подствольный гранатомет**.
- `_g`       - анимация проигрывается, если оружие находится **в режиме подствольного гранатомета**.
- `_jammed`  - анимация проигрывается, если оружие **заклинило**.
- `_empty`   - анимация проигрывается, если оружие **разряжено**.

Суффиксы могут комбинироваться (например, `_jammed_w_gl`).

**Алгоритм выбора анимации:**

Система проверяет наличие анимации по самому сложному совпадению и по мере его отсутствия упрощает запрос.
Если ни одна анимация не найдена, будет использована альтернативная старая схема отдельной анимации левой руки. Но только в том случае, если этот функционал включен в `mfs_actions_animations.ltx`.

*Для включения фонаря на разряженном оружие с подствольником:*
1.  `anm_headlamp_on_empty_w_gl` (пустое + с подствольником)
2.  `anm_headlamp_on_empty`      (пустое)
3.  `anm_headlamp_on_w_gl`       (с подствольником)
4.  `anm_headlamp_on`            (базовая)

### Таблица всех вариантов анимаций

| Параметр | Описание |
|----------|----------|
| **Анимации налобных фонарей** |----------|
| `anm_headlamp_on` | Анимация включения налобного фонаря |
| `anm_headlamp_on_w_gl` | Анимация включения налобного фонаря с неактивным пг |
| `anm_headlamp_on_g` | Анимация включения налобного фонаря с активным пг |
| `anm_headlamp_on_jammed` | Анимация включения налобного фонаря во время клина |
| `anm_headlamp_on_jammed_w_gl` | Анимация включения налобного фонаря во время клина с неактивным пг |
| `anm_headlamp_on_jammed_g` | Анимация включения налобного фонаря во время клина с активным пг |
| `anm_headlamp_on_empty` | Анимация включения налобного фонаря при пустом магазине |
| `anm_headlamp_on_empty_w_gl` | Анимация включения налобного фонаря при пустом магазине с неактивным пг |
| `anm_headlamp_on_empty_g` | Анимация включения налобного фонаря при пустом магазине с активным пг |
| `anm_headlamp_off` | Анимация выключения налобного фонаря |
| `anm_headlamp_off_w_gl` | Анимация выключения налобного фонаря с неактивным пг |
| `anm_headlamp_off_g` | Анимация выключения налобного фонаря с активным пг |
| `anm_headlamp_off_jammed` | Анимация выключения налобного фонаря во время клина |
| `anm_headlamp_off_jammed_w_gl` | Анимация выключения налобного фонаря во время клина с неактивным пг |
| `anm_headlamp_off_jammed_g` | Анимация выключения налобного фонаря во время клина с активным пг |
| `anm_headlamp_off_empty` | Анимация выключения налобного фонаря при пустом магазине |
| `anm_headlamp_off_empty_w_gl` | Анимация выключения налобного фонаря при пустом магазине с неактивным пг |
| `anm_headlamp_off_empty_g` | Анимация выключения налобного фонаря при пустом магазине с активным пг |
| **Анимации ПНВ** |----------|
| `anm_nv_on` | Анимация включения ПНВ |
| `anm_nv_on_w_gl` | Анимация включения ПНВ с неактивным пг |
| `anm_nv_on_g` | Анимация включения ПНВ с активным пг |
| `anm_nv_on_jammed` | Анимация включения ПНВ во время клина |
| `anm_nv_on_jammed_w_gl` | Анимация включения ПНВ во время клина с неактивным пг |
| `anm_nv_on_jammed_g` | Анимация включения ПНВ во время клина с активным пг |
| `anm_nv_on_empty` | Анимация включения ПНВ при пустом магазине |
| `anm_nv_on_empty_w_gl` | Анимация включения ПНВ при пустом магазине с неактивным пг |
| `anm_nv_on_empty_g` | Анимация включения ПНВ при пустом магазине с активным пг |
| `anm_nv_off` | Анимация выключения ПНВ |
| `anm_nv_off_w_gl` | Анимация выключения ПНВ с неактивным пг |
| `anm_nv_off_g` | Анимация выключения ПНВ с активным пг |
| `anm_nv_off_jammed` | Анимация выключения ПНВ во время клина |
| `anm_nv_off_jammed_w_gl` | Анимация выключения ПНВ во время клина с неактивным пг |
| `anm_nv_off_jammed_g` | Анимация выключения ПНВ во время клина с активным пг |
| `anm_nv_off_empty` | Анимация выключения ПНВ при пустом магазине |
| `anm_nv_off_empty_w_gl` | Анимация выключения ПНВ при пустом магазине с неактивным пг |
| `anm_nv_off_empty_g` | Анимация выключения ПНВ при пустом магазине с активным пг |
| **Анимации протирания маски** |----------|
| `anm_clean_mask` | Анимация протирания маски |
| `anm_clean_mask_w_gl` | Анимация протирания маски с неактивным пг |
| `anm_clean_mask_g` | Анимация протирания маски с активным пг |
| `anm_clean_mask_jammed` | Анимация протирания маски во время клина |
| `anm_clean_mask_jammed_w_gl` | Анимация протирания маски во время клина с неактивным пг |
| `anm_clean_mask_jammed_g` | Анимация протирания маски во время клина с активным пг |
| `anm_clean_mask_empty` | Анимация протирания маски при пустом магазине |
| `anm_clean_mask_empty_w_gl` | Анимация протирания маски при пустом магазине с неактивным пг |
| `anm_clean_mask_empty_g` | Анимация протирания маски при пустом магазине с активным пг |

### Специфика для двустволок (CWeaponBM16)

Для оружия, принадлежащего классу `CWeaponBM16` (двуствольные ружья), система автоматически ищет анимации с дополнительными числовыми суффиксами `_0`, `_1` и `_2`.

Эти суффиксы соответствуют количеству патронов в оружии:

- `_0` - обествольное ружье пусто.
- `_1` - в стволе остался один патрон.
- `_2` - оба ствола заряжены.

### Таблица всех вариантов анимаций для двустволок

| Параметр | Описание |
|----------|----------|
| **Анимации налобных фонарей** |----------|
| `anm_headlamp_on_2` | Анимация включения налобного фонаря с полным боекомплектом |
| `anm_headlamp_on_1` | Анимация включения налобного фонаря с одним патроном |
| `anm_headlamp_on_0` | Анимация включения налобного фонаря с пустым боекомплектом |
| `anm_headlamp_on_jammed_2` | Анимация включения налобного фонаря во время клина с полным боекомплектом |
| `anm_headlamp_on_jammed_1` | Анимация включения налобного фонаря во время клина с одним патроном |
| `anm_headlamp_on_jammed_0` | Анимация включения налобного фонаря во время клина с пустым боекомплектом |
| `anm_headlamp_off_2` | Анимация выключения налобного фонаря с полным боекомплектом |
| `anm_headlamp_off_1` | Анимация выключения налобного фонаря с одним патроном |
| `anm_headlamp_off_0` | Анимация выключения налобного фонаря с пустым боекомплектом |
| `anm_headlamp_off_jammed_2` | Анимация выключения налобного фонаря во время клина с полным боекомплектом |
| `anm_headlamp_off_jammed_1` | Анимация выключения налобного фонаря во время клина с одним патроном |
| `anm_headlamp_off_jammed_0` | Анимация выключения налобного фонаря во время клина с пустым боекомплектом |
| **Анимации ПНВ** |----------|
| `anm_nv_on_2` | Анимация включения ПНВ с полным боекомплектом |
| `anm_nv_on_1` | Анимация включения ПНВ с одним патроном |
| `anm_nv_on_0` | Анимация включения ПНВ с пустым боекомплектом |
| `anm_nv_on_jammed_2` | Анимация включения ПНВ во время клина с полным боекомплектом |
| `anm_nv_on_jammed_1` | Анимация включения ПНВ во время клина с одним патроном |
| `anm_nv_on_jammed_0` | Анимация включения ПНВ во время клина с пустым боекомплектом |
| `anm_nv_off_2` | Анимация выключения ПНВ с полным боекомплектом |
| `anm_nv_off_1` | Анимация выключения ПНВ с одним патроном |
| `anm_nv_off_0` | Анимация выключения ПНВ с пустым боекомплектом |
| `anm_nv_off_jammed_2` | Анимация выключения ПНВ во время клина с полным боекомплектом |
| `anm_nv_off_jammed_1` | Анимация выключения ПНВ во время клина с одним патроном |
| `anm_nv_off_jammed_0` | Анимация выключения ПНВ во время клина с пустым боекомплектом |
| **Анимации протирания маски** |----------|
| `anm_clean_mask_2` | Анимация протирания маски с полным боекомплектом |
| `anm_clean_mask_1` | Анимация протирания маски с одним патроном |
| `anm_clean_mask_0` | Анимация протирания маски с пустым боекомплектом |
| `anm_clean_mask_jammed_2` | Анимация протирания маски во время клина с полным боекомплектом |
| `anm_clean_mask_jammed_1` | Анимация протирания маски во время клина с одним патроном |
| `anm_clean_mask_jammed_0` | Анимация протирания маски во время клина с пустым боекомплектом |

**Примечания:**
- Все перечисленные действия поддерживают систему Time Lock и Motion Marks.

---

# Изменение положения предохранителя оружия без использования анимаций

**Автор:** @DanceManiac
**Статус:** Экспериментальная функция

---

## Общее описание
Данная система позволяет реализовать визуальное изменение положения предохранителя на оружии при смене режима стрельбы, **не требуя создания отдельных анимаций** для каждого изменения. Вместо этого используется программный поворот заданной кости модели по заданным параметрам.
Система активируется только во время проигрывания анимации смены режима стрельбы, что обеспечивает синхронизацию с действиями персонажа.

---

## Необходимые условия

Для работы системы необходимо выполнить **два обязательных условия**:

1.  **Наличие кости предохранителя:** В модели оружия должна существовать кость, которая будет анимироваться.
2.  **Помеченная анимация:** В анимации смены режима стрельбы (для рук) должна быть добавлена специальная метка.

### Требования к анимации

В анимацию смены режима стрельбы (файл `.anm`) необходимо добавить **моушн-маркер** (motion mark) с точным названием:

`"rotate_safety"`

**Назначение маркера:**
Система отслеживает появление этой метки во время проигрывания анимации. Как только метка обнаруживается, запускается процедура поворота кости предохранителя. Это гарантирует, что поворот произойдет в нужный момент анимации (например, когда рука персонажа касается предохранителя).

---

## Настройка параметров оружия

Все параметры настраиваются в **секции самого оружия** (например, `[wpn_ak74]`).

| Параметр | Тип | Описание | Пример значения |
|----------|-----|----------|-----------------|
| `safety_bone` | `string` | Наименование кости в модели оружия, которая является предохранителем и будет поворачиваться. | `wpn_switch` |
| `safety_rot_axis` | `Fvector3` | Ось, **вокруг** которой происходит вращение. Значения (1,0,0) задают вращение вокруг оси X. | `0, 0, 1` |
| `safety_rot_speed` | `float` | Скорость поворота кости в градусах в секунду. Определяет, как быстро предохранитель перещелкнется. | `720.0` |
| `safety_rot_step_mode_0` | `float` | Угол поворота (в градусах) для **режима 0** (обычно **автоматический**). | `45.0` |
| `safety_rot_step_mode_1` | `float` | Угол поворота (в градусах) для **режима 1** (обычно **одиночный**). | `0.0` |
| `safety_rot_step_mode_2` | `float` | Угол поворота (в градусах) для **режима 2** (например, очередь отсечкой по 2 патрона). | `22.5` |
| `safety_rot_step_mode_3` | `float` | Угол поворота (в градусах) для **режима 3** (например, очередь отсечкой по 3 патрона). | `67.5` |

**Пример конфигурации в `*.ltx` файле:**

```ini
[wpn_ak74u]
safety_bone = wpn_safety_lever ; Кость предохранителя
safety_rot_axis = 1, 0, 0      ; Вращение вокруг оси X
safety_rot_speed = 1080.0      ; Очень быстрый поворот (3 полных оборота в секунду)
safety_rot_step_mode_0 = 90.0  ; В автоматическом режиме повернут на 90°
safety_rot_step_mode_1 = 0.0   ; В одиночном режиме находится в исходном положении
; Режимы 2 и 3 не используются, поэтому их можно не указывать.
```

---

## Настройка анимаций

Как упоминалось выше, ключевой элемент настройки — это добавление моушн-маркера `"rotate_safety"` в анимацию смены режима стрельбы. Это делается в редакторе анимаций (например, в Actor Editor или OMF Editor).

1.  Откройте анимацию переключения режима огня (например, `anm_changefiremode`).
2.  В момент времени, когда должен начаться поворот предохранителя (например, кадр, в котором палец касается рычажка), добавьте метку с именем `rotate_safety`.
3.  Сохраните анимацию.

---

## Рекомендации и примечания

1.  **Тестирование:** Фича помечена как **экспериментальная**. Требуется тщательное тестирование на различных моделях оружия и в разных игровых ситуациях для выявления возможных багов (например, конфликтов с другими анимациями, некорректного расчета углов).
2.  **Именование костей:** Убедитесь, что имя кости, указанное в `safety_bone`, **точно совпадает** с именем кости в модели оружия (`.ogf` файл).
3.  **Ось вращения:** Параметр `safety_rot_axis` задает **ось вращения** в локальном пространстве кости.
4.  **Скорость поворота:** Высокие значения `safety_rot_speed` (500-1000) создадут эффект мгновенного, резкого щелчка. Низкие значения (90-180) создадут более плавный, медленный поворот. Скорость подбирается индивидуально под тактильность оружия.
5.  **Совместимость с анимациями:** Система работает **параллельно** с анимациями. Если для оружия есть полноценная анимация предохранителя, даннай функционал будет излишним. Данная система является упрощенной альтернативой для случаев, когда такой анимации нет.
6.  **Несколько режимов:** Если оружие поддерживает только одиночный и автоматический режим, достаточно задать только `safety_rot_step_mode_0` и `safety_rot_step_mode_1`. Параметры для режимов 2 и 3 можно не указывать, если они не используются.

## Совместимость
- Полная обратная совместимость

---

# Система опционального перегрева оружия

**Авторы:** @I-AmDead, @DanceManiac

## Описание

Система реалистичного перегрева оружия добавляет механизм теплового состояния оружия при непрерывной стрельбе. При достижении критической температуры оружие начинает визуально накаляться, появляются частицы дыма, а также возникают различные негативные эффекты, влияющие на геймплей.

## Активация и базовые параметры

Для включения системы перегрева необходимо добавить в секцию оружия следующие параметры:

```ini
[wpn_ak74] ; Пример секции оружия
overheating_shot_inc = 0.15        ; Нагрев за выстрел
overheating_shot_dec = 0.05        ; Скорость остывания
```

## Динамическая смена партиклов
- **Вспышка выстрела**: При перегреве свыше 75% партикл вспышки заменяется на альтернативный
- **Дульный дым**: После каждого выстрела при перегреве свыше 10% появляется дым

## Настройка позиционирования
- Точное позиционирование партиклов дыма через указание кости и смещения
- Индивидуальная настройка для каждого типа оружия

## Полный список параметров

### Параметры в секции оружия

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `overheating_particles` | `string` | - | Основные частицы дыма при перегреве |
| `overheating_flame_particles` | `string` | Как у обычной вспышки | Частицы вспышки при перегреве >75% |
| `overheating_after_shoot_particles` | `string` | Как `overheating_particles` | Частицы дыма после выстрела при перегреве >10% |
| `overheating_shot_inc` | `float` | 0.0 | Нагрев за выстрел |
| `overheating_shot_dec` | `float` | Значение `overheating_shot_inc` | Скорость остывания |
| `overheating_rpm_factor` | `float` | 0.0 | Влияние на скорострельность (RPM) |
| `overheating_misfire_factor` | `float` | 0.0 | Увеличение шанса осечки |
| `overheating_condition_factor` | `float` | 0.0 | Дополнительный износ за выстрел |

### Параметры в HUD-секции оружия

| Параметр | Тип | Описание |
|----------|-----|----------|
| `overheating_smoke_bone` | `string` | Кость для привязки партикла дыма |
| `overheating_smoke_point` | `Fvector3` | Позиция партикла относительно кости |

## Визуальные эффекты

### Настройка партиклов

```ini
[wpn_ak74]
; Основные партиклы дыма
overheating_particles = weapons\ak74\overheat_smoke

; Альтернативная вспышка при сильном перегреве
overheating_flame_particles = weapons\ak74\overheat_flame

; Дым после выстрела
overheating_after_shoot_particles = weapons\ak74\after_shoot_smoke
```

### Позиционирование партиклов

```ini
; В HUD-секции оружия
overheating_smoke_bone = wpn_silencer    ; Кость для привязки
overheating_smoke_point = 0.12, 0.05, 0.03  ; Смещение относительно кости
```

### Шейдерное свечение

Для визуального отображения раскаленных частей необходимо:

1. **Установить специальный шейдер** для материала модели:
```ini
shader = models\advanced_emissive_overheating
```

**Примечание:** Не устанавливайте шейдер на всю модель. Нагревающиеся части надо отделить от основного меша.

2. **Создать текстуру-маску** свечения по инструкции из документации по [Advanced Emissive](./AdvancedEmissive):
- Формат: `<диффузная_текстура>_lightmap`
- Каналы RGB: цвет свечения
- Канал Alpha: интенсивность свечения

## Примеры конфигурации

### Пулемет с полными эффектами

```ini
[wpn_pkm]
; Параметры перегрева
overheating_shot_inc = 0.22
overheating_shot_dec = 0.018
overheating_rpm_factor = 0.4
overheating_misfire_factor = 0.2
overheating_condition_factor = 0.0008

; Партиклы
overheating_particles = weapons\pkm\heavy_smoke
overheating_flame_particles = weapons\pkm\overheat_muzzle
overheating_after_shoot_particles = weapons\pkm\afterfire_smoke
```

```ini
; HUD-секция
[hud_pkm]
overheating_smoke_bone = wpn_body
overheating_smoke_point = 0.15, 0.08, 0.05
```

### Автомат с базовыми эффектами

```ini
[wpn_ak74]
overheating_shot_inc = 0.12
overheating_shot_dec = 0.035
overheating_particles = weapons\ak74\overheat_smoke
; Остальные параметры по умолчанию
```

## Принцип работы

### Тепловой цикл
1. **Нагрев**: Каждый выстрел увеличивает температуру на `overheating_shot_inc`
2. **Остывание**: Постоянное уменьшение температуры на `overheating_shot_dec` в секунду
3. **Критические точки**:
   - 10%: Появляется дым после выстрела
   - 50%: Визуальные эффекты накаливания
   - 75%: Замена партикла вспышки, максимальные gameplay-эффекты

### Gameplay эффекты
- **Скорострельность**: Уменьшается пропорционально температуре
- **Осечки**: Шанс увеличивается с ростом температуры
- **Износ**: Дополнительный износ при каждом выстреле

## Совместимость и особенности

- **Универсальное остывание**: Оружие остывает в любом состоянии
- **Гибкая настройка**: Индивидуальные параметры для каждого типа оружия
- **Обратная совместимость**: Старые конфиги продолжают работать

## Рекомендации по настройке

1. **Пулеметы**: Высокий нагрев, медленное остывание, сильные эффекты
2. **Автоматы**: Средние значения, сбалансированные эффекты
3. **Пистолеты-пулеметы**: Быстрый нагрев, быстрое остывание
4. **Снайперские винтовки**: Минимальное влияние на геймплей

Система предоставляет комплексный инструмент для создания реалистичного теплового поведения оружия, значительно усиливающего иммерсивность игрового процесса.

---

# Система опционального взрыва оружия в руках

**Авторы:** @mmccxvii, @cari0us
**Статус:** Активно

## Общее описание
Реалистичная система механического отказа оружия, основанная на наброске от **@mmccxvii** (изначально разработанном для Legend Returns). Система добавляет вероятность катастрофического отказа оружия при стрельбе в сильно изношенном состоянии, что приводит к взрыву в руках актора.

## Условия срабатывания

Для активации взрыва должны совпасть три условия:
1. Состояние оружия ниже **20%** прочности
2. Произошло заклинивание оружия при стрельбе
3. Сработала вероятность взрыва (по умолчанию 50%)

## Последствия взрыва

При срабатывании системы:
- Актор получает оглушение
- Оружие выпадает из рук
- Возможно полное уничтожение оружия (опционально)
- Воспроизводится звук взрыва
- Применяется визуальный эффект на камеру

## Конфигурация параметров

### Параметры в секции оружия

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `enable_weapon_explosion` | `bool` | `false` | Включение/выключение системы взрыва |
| `enable_weapon_destroying` | `bool` | `false` | Уничтожение оружия после взрыва |
| `weapon_explode_chance` | `float` | `0.5` | Вероятность взрыва (0.0-1.0) |
| `snd_explosion` | `string` | `weapons\f1_explode` | Звук взрыва |
| `ppe_explosion` | `string` | `snd_shock.ppe` | Эффект камеры (постобработка) |

### Пример конфигурации

```ini
[wpn_toz34]
; Активация системы взрыва
enable_weapon_explosion = true
enable_weapon_destroying = true
weapon_explode_chance = 0.6  ; 60% шанс взрыва

; Кастомные звук и эффекты
snd_explosion = weapons\toz34\weapon_explosion
ppe_explosion = weapons\wpn_explosion_shock.ppe
```

## Механика работы

### Процесс взрыва
1. **Проверка состояния**: Оружие имеет прочность <20%
2. **Клин оружия**: Происходит заклинивание при стрельбе
3. **Проверка вероятности**: Случайная проверка по `weapon_explode_chance`
4. **Срабатывание взрыва**: При успехе запускается последовательность взрыва

## Рекомендации по использованию

### Для реалистичности
```ini
; Для двуствольных ружей
[wpn_toz34]
enable_weapon_explosion = true
enable_weapon_destroying = true
weapon_explode_chance = 0.7  ; Высокий риск
snd_explosion = weapons\wpn_toz34\explosion
```

### Для специфического оружия
```ini
; Самодельное оружие высокого риска
[wpn_samopal]
enable_weapon_explosion = true
enable_weapon_destroying = true
weapon_explode_chance = 0.8
snd_explosion = weapons\wpn_samopal\explosion
```

## Особенности реализации

- **Интеграция с системой клина**: Работает совместно с существующей системой заклинивания оружия
- **Балансируемость**: Каждый параметр настраивается индивидуально
- **Обратная совместимость**: Полная обратная совместимость

## Предупреждения и ограничения

1. **Не использовать на квестовом оружии** с `enable_weapon_destroying = true`
2. **Тестировать вероятность** для избежания частых взрывов
3. **Балансировать с другими системами** износа оружия
4. **Учитывать игровой опыт** - слишком частые взрывы могут расстраивать игроков

Система добавляет новый уровень реализма и риска при использовании изношенного оружия, заставляя игроков следить за состоянием своего арсенала и своевременно проводить ремонт.

---

# Визуальное отображение пуль в магазине оружия

## Описание
Реализована система визуального отображения количества патронов в магазине непосредственно на модели оружия. Пули динамически скрываются и появляются на костях оружия в соответствии с текущим количеством боеприпасов в магазине, обеспечивая визуальную обратную связь игроку.

## Конфигурация оружия

### Кости пуль

В секции оружия необходимо прописать параметр:
```ltx
bullet_bones = bullet9, bullet8, bullet7, bullet6, bullet5, bullet4, bullet3, bullet2, bullet1
```

**Важно:** Кости должны быть перечислены в порядке от нижней (первой скрывающейся) к верхней (последней скрывающейся) пули в магазине.

### Кости пружины

Система поддерживает визуализацию пружины магазина:
- Кости должны называться по шаблону: `prujina1`, `prujina2`, `prujina3` и т.д.
- При скрытии кости пули `bullet1` - отображается кость пружины `prujina1`
- Логика работы обратная пулям: пружины показываются по мере расходования патронов

## Анимационная составляющая

### Моушн-маркер

Для корректной работы системы необходимо добавить специальную моушн-марку на анимации перезарядки:
- Марка: `pistol_reload`
- Размещается на анимациях замены магазина (рук)
- Обеспечивает синхронизацию визуального отображения пуль при смене магазина

## Принцип работы
1. Система отслеживает текущее количество патронов в магазине
2. В соответствии с этим значением скрываются/отображаются соответствующие кости пуль
3. При перезарядке происходит сброс и пересчёт состояния костей в соответствии с новым магазином

## Требования к модели
- Наличие костей пуль с именами по шаблону `bullet1`, `bullet2` и т.д.
- Опционально: кости пружины с именами `prujina1`, `prujina2` и т.д.
- Правильный порядок костей в иерархии модели

---

# См. также
- [HUD-предметы](./HudItem)
- [Маркеры анимаций](./MotionMarks)
- [Лазерные целеуказатели](./LaserDesignators)
- [Тактические фонари](./TacticalFlashlights)

---

[◄ На главную](./Home)