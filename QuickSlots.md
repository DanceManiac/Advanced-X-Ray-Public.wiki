# Система слотов быстрого применения

> **Автор:** GSC Game World
> **Автор улучшений:** cari0us
> **Статус:** Доступно в режимах Зов Припяти и Чистое Небо

## Активация и настройка

### Настройка интерфейса в XML
Добавить в файлы интерфейса (`actor_menu.xml` и\или `actor_menu_16.xml`):

```xml
<!-- Основные элементы быстрых слотов -->
<quick_slot_highlight x="387" y="398" width="52" height="59" dx="64" stretch="1">
	<texture>ui_inGame2_quick_item_highlighter</texture>
</quick_slot_highlight>

<!-- Текстовые метки слотов -->
<quick_slot1_text x="386" y="446" width="14" height="13">
	<text align="c" font="letterica16">quick_use_str_1</text>
</quick_slot1_text>

<quick_slot2_text x="451" y="446" width="14" height="13">
	<text align="c" font="letterica16">quick_use_str_2</text>
</quick_slot2_text>

<quick_slot3_text x="516" y="446" width="14" height="13">
	<text align="c" font="letterica16">quick_use_str_3</text>
</quick_slot3_text>

<quick_slot4_text x="580" y="446" width="14" height="13">
	<text align="c" font="letterica16">quick_use_str_4</text>
</quick_slot4_text>

<!-- Drag-drop список быстрых слотов -->
<dragdrop_quick_slots x="398" y="407" width="227" height="41" cell_width="33" cell_height="41" a="0" rows_num="1" cols_num="4" cell_sp_x="32" cell_sp_y="0" custom_placement="1"/>
```

## Управление и использование

### Горячие клавиши
- **kQUICK_USE_1** - быстрый слот 1 (обычно F1)
- **kQUICK_USE_2** - быстрый слот 2 (обычно F2)  
- **kQUICK_USE_3** - быстрый слот 3 (обычно F3)
- **kQUICK_USE_4** - быстрый слот 4 (обычно F4)

### Особенности работы
- Работает в любом состоянии игрока
- Автоматическая проверка размера иконки предметов
- Защита от вылетов при некорректных предметах
- Поддержка анимаций использования

## Консольные команды

### Назначение предметов слотам
```
slot_0 <имя_секции>  ; назначить предмет в слот 1
slot_1 <имя_секции>  ; назначить предмет в слот 2  
slot_2 <имя_секции>  ; назначить предмет в слот 3
slot_3 <имя_секции>  ; назначить предмет в слот 4
```

### Примеры использования
```
slot_0 bandage      ; назначить бинт на слот 1
slot_1 medkit       ; назначить аптечку на слот 2
slot_2 vodka        ; назначить водку на слот 3
slot_3 bread        ; назначить хлеб на слот 4
```

## Совместимость
- Адаптировано для Чистого Неба
- Полная обратная совместимость

## Визуальные элементы

### Подсветка слотов
```cpp
m_QuickSlotsHighlight[0]  ; подсветка слота 1
m_QuickSlotsHighlight[1]  ; подсветка слота 2
m_QuickSlotsHighlight[2]  ; подсветка слота 3  
m_QuickSlotsHighlight[3]  ; подсветка слота 4
```

### Текстовые метки
```cpp
m_QuickSlot1  ; текст слота 1
m_QuickSlot2  ; текст слота 2
m_QuickSlot3  ; текст слота 3
m_QuickSlot4  ; текст слота 4
```

# Поддержка вертикального режима быстрых слотов

> **Автор:** cari0us
> **Статус:** Доступно в режимах Зов Припяти и Чистое Небо

## Активация и настройка

### Конфигурация в XML
Для включения вертикального режима необходимо добавить параметр `horizontal = false` в статик `dragdrop_quick_slots`:

```xml
<dragdrop_quick_slots 
    x="400" 
    y="600" 
    width="50" 
    height="200" 
    cell_width="50" 
    cell_height="50" 
    cells_x="1" 
    cells_y="4"
    horizontal = "false">
    
    <cell_texture>ui_slot_cell</cell_texture>
    <item_texture>ui_slot_item</item_texture>
</dragdrop_quick_slots>
```

### Настройка смещения подсветки
Для вертикального расположения можно настроить смещение `dy`:

```xml
<quick_slot_highlight 
    x="0" 
    y="0" 
    width="50" 
    height="50"
    dx="0"
    dy="24">
    
    <texture>ui_inGame2_quick_slot</texture>
</quick_slot_highlight>
```

## Параметры конфигурации

### Основные параметры
- **horizontal** - режим ориентации (true - горизонтальный, false - вертикальный)
- **dx** - горизонтальное смещение подсветки (по умолчанию 24.0)
- **dy** - вертикальное смещение подсветки (по умолчанию 0.0)

### Размеры и позиционирование
- **width/height** - размеры контейнера слотов
- **cell_width/cell_height** - размеры ячеек
- **cells_x/cells_y** - количество ячеек по осям
- **x/y** - позиция на экране

## Примеры конфигураций

### Вертикальные слоты справа
```xml
<dragdrop_quick_slots 
    x="1200" 
    y="300" 
    width="50" 
    height="200" 
    cell_width="50" 
    cell_height="50" 
    cells_x="1" 
    cells_y="4"
    horizontal = "false">
</dragdrop_quick_slots>

<quick_slot_highlight 
    x="1200" 
    y="300" 
    width="50" 
    height="50"
    dx="0"
    dy="50">
    
    <texture>ui_vertical_slot_highlight</texture>
</quick_slot_highlight>
```

### Вертикальные слоты слева
```xml
<dragdrop_quick_slots 
    x="50" 
    y="300" 
    width="50" 
    height="200" 
    cell_width="50" 
    cell_height="50" 
    cells_x="1" 
    cells_y="4"
    horizontal = "false">
</dragdrop_quick_slots>

<quick_slot_highlight 
    x="50" 
    y="300" 
    width="50" 
    height="50"
    dx="0"
    dy="50">
    
    <texture>ui_vertical_slot_highlight</texture>
</quick_slot_highlight>
```

## Особенности реализации

### Переработанный UIDragDropReferenceList
- Поддержка обеих ориентаций (горизонтальная и вертикальная)
- Сохранение обратной совместимости

## Совместимость

### Обратная совместимость
- Старые конфиги продолжают работать без изменений
- По умолчанию используется горизонтальный режим
- Полная обратная совместимость

---

[◄ На главную](./Home)