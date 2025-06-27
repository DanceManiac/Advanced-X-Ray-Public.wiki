# Конфигурация предзагрузки текстур (configs\mfs_team\mfs_prefetch.ltx)

## Секция `[prefetch_ui_textures]`

### Формат записи:
```ini
<texture_name_from_xml>, <shader_name>
```

### Описание:
- texture_name_from_xml - имя текстуры, указанное в XML-файлах интерфейса
- shader_name - используемый шейдер для этой текстуры

### Пример:

```ini
ui_icon_equipment, ui\ui_icon
ui_hud_artefacts, ui\ui_hud
ui_main_menu_background, ui\ui_back
```

### Примечание:
- Посмотреть текстуры для добавления можно введя команду `ui_textures_for_prefetching`

---

[◄ Назад](./Configuration)