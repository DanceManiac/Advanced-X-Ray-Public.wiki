# Конфигурация анимаций действий (configs/mfs_team/mfs_actions_animations.ltx)

## Секция `[actions_animations]`

| Параметр | Тип | Значение по умолчанию | Описание |
|----------|-----|-----------------------|----------|
| `switch_torch_section` | string | (отключено) | Анимация переключения фонарика |
| `switch_nightvision_section` | string | (отключено) | Анимация переключения ПНВ |
| `take_item_section` | string | (отключено) | Анимация подбора предметов |
| `quick_kick_section` | string | (отключено) | Анимация быстрого удара ножом |
| `clean_mask_section` | string | `anim_mask_clean` | Анимация протирания маски |
| `enable_backpack_animations` | bool | `false` | Анимация взаимодействия с рюкзаком |

### Доступные анимации:

Для включения остальных анимаций необходимо раскомментировать (убрать `;` перед строками):

```ini
;switch_torch_section = hud_switch_torch
;switch_nightvision_section = hud_switch_nvg
;take_item_section = hud_take_item
;quick_kick_section = anim_quick_kick
```

---

[◄ Назад](./Configuration)