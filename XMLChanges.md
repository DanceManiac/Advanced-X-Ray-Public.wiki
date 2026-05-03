# Изменения в XML документах

## Поддержка альтернативного варианта показателей защиты и состояния организма героя

В альтернативном режиме отображается:
- Иконка
- Цифровое значение
- Название показателя

Пример XML-кода для альтернативных показателей:
```xml
<caption x="0" y="0" width="15" height="20" stretch="1">
  <texture>текстура иконки</texture>
  <text color="ui_3" font="letterica16" vert_align="c" x="18" y="0"/>
</caption>
<value x="117" y="0" width="30" height="20" magnitude="<int>">
  <text font="letterica16" vert_align="c"/>
</value>
```

## Поддержка рандомных визуалов НПС

> **Авторы:** DanceManiac, joye-ramone
> **Статус:** Активно

Система рандомизации визуалов НПС поддерживает два режима работы, определяемых символом в конце названия модели.

### Режим 1: Числовая рандомизация (унаследованный)
Если имя модели в профиле НПС заканчивается на `_`, к названию подставляется случайное число в автоматически вычисляемом диапазоне.

**Пример:**

```xml
<visual>actors\stalker_bandit\stalker_bandit_</visual>
```

### Режим 2: Расширенная рандомизация по маске
Если модель заканчивается на звёздочку (`*`), рандомизатор выбирает из всех моделей, имеющих одинаковое начало названия.

Пример:

```xml
<visual>actors\stalker_neutral\stalker_neutral_1*</visual>
```
В выборе модели будут участвовать:
stalker_neutral_1_1, stalker_neutral_1_2, stalker_neutral_1_mask, stalker_neutral_1_face3 и т.д.

### Особенности
- Рандомизатор интегрирован с локальной файловой системой, что позволяет читать модели из аддонов
- Добавлено логирование на отладочной конфигурации для диагностики работы системы
- Обратная совместимость полностью сохранена для старого режима

## Рандомизация иконок для рандомных визуалов НПС

При использовании рандомизации моделей НПС название иконки генерируется автоматически на основе названия модели:

**Пример:**
Если НПС получил модель `stalker_novice_2`, то его иконка будет:
`ui_npc_stalker_novice_2`

**Правила работы системы:**

- Для каждой рандомной модели создается соответствующая иконка
- Если рандомизация моделей не используется - берется иконка из профиля
- Принудительное отключение рандомизации иконок (если нужно использовать конкретную иконку):
```xml
<icon force_disabled_random="1">ui_inGame2_Hero</icon>
```

Атрибут `force_disabled_random="1"` отключает генерацию иконки и использует указанную в теге.

## Фикс строк и столбцов для пояса артефактов

- Исправлена работа параметров `cols` и `rows` в `dragdrop_belt`
- Добавлены новые параметры:
  - `dy` - расстояние между ячейками по оси Y
    - Также добавлен для хайлайтов в ЗП
  - `dx` (в ЧН) - расстояние между ячейками по оси X

## Окно загрузки

Полностью перенесено в файлы:
- `ui_mm_loading_screen.xml`
- `ui_mm_loading_screen_16.xml`

Теперь окно загрузки можно редактировать непосредственно в XML-файлах без изменений в движке игры.

## Настройка цвета иконок с динамическим изменением

Добавлена возможность управления цветом иконок с динамической подстройкой в зависимости от значений.

### Основные параметры:
- `use_color = "0-1"` - включает/отключает цветовую подкраску иконки
- `clr_invert = "0-1"` - включает инверсию цветов
- `clr_dynamic = "0-1"` - активирует динамическое изменение цвета

### Пример реализации:
```xml
<health_state x="139" y="7" width="171" height="16">
  <hint_text delay="800">st_ui_health_sensor</hint_text>
  <state_caption x="0" y="1" width="14" height="18" stretch="1">
    <text x="38" y="0" vert_align="c" font="letterica16" color="ui_6">st_ui_health_sensor</text>
    <texture>ui_mfs_withdrawal_restore_speed</texture>
    
    <state_value x="17" y="1" width="32" height="18" magnitude="100">
      <text font="letterica16" color="ui_6" vert_align="c"/>
    </state_value>
  </state_caption>
</health_state>
```

## Цветовые параметры индикаторов

### Цвет минимального значения
Используется для худших показателей (например, минимальный уровень еды):
```xml
<negative_color r="int" g="int" b="int"/>
```

### Цвет нейтрального значения
Применяется когда:
- Параметры равны
- Нет данных для сравнения
- При `clr_dynamic="0"` становится постоянным цветом иконки

```xml
<neutral_color r="int" g="int" b="int"/>
```

### Цвет максимального значения
Для лучших показателей (например, максимальный уровень еды):

```xml
<positive_color r="int" g="int" b="int"/>
```

**Примечание:**
- Если цветовые параметры не указаны, значения берутся из `mfs_adv_xr_params.ltx`

## Система прогресс-баров в инвентаре

### Шкала прогресса для порций пищи
- Отображает количество порций у предметов еды
- Не отображается, если стартовое количество порций = 1
- Отключение: удалить блок `portions_progess_bar` из:
  - `actor_menu_item.xml`
  - `actor_menu_item_16.xml`

### ЗП: Шкала уровня заряда (приборы/артефакты)
- Отображает текущий уровень заряда
- Отключение: удалить блок `charge_level_progess_bar` из:
  - `actor_menu_item.xml`
  - `actor_menu_item_16.xml`
  
## Расширение возможностей прогресс-баров

### Активация
Новые режимы отображения прогресс-баров доступны через параметр `mode` в XML-конфигурации элементов интерфейса.

### Режимы отображения

#### Стандартные режимы
- **horiz** - горизонтальное заполнение слева направо
- **vert** - вертикальное заполнение снизу вверх

#### Новые режимы
- **from_center** - горизонтальное заполнение от центра к краям
- **vert_from_center** - вертикальное заполнение от центра к краям

### Конфигурация

#### Пример использования в XML
```xml
<progess_bar ... mode="from_center">
    ...
</progress_bar>

<progess_bar_alt ... mode="vert_from_center">
    ...
</progress_bar>
```

### Визуальное представление

#### Режим from_center
- Заполнение начинается от центра прогресс-бара
- Одновременное движение к левому и правому краям
- Идеально для отображения симметричных показателей

#### Режим vert_from_center
- Заполнение начинается от центра прогресс-бара
- Одновременное движение к верхнему и нижнему краям
- Подходит для вертикальных индикаторов

### ЧН: Виртуальные клетки и пбары из ЗП
**Управление прогресс-барами:**
- Полное отключение: удалить атрибут `condition_progress_bar`
- Частичное отключение:
  - `condition_progess_bar` - индикатор состояния оружия
  - `portions_progess_bar` - индикатор порций еды

**Настройка виртуальных клеток:**
Добавить в слоты атрибуты:

```xml
virtual_cells="1" 
vc_vert_align="c" 
vc_horiz_align="c"
```

**Параметры выравнивания:**

- Вертикальное (`vc_vert_align`):

`"b"` - по нижнему краю
`"t"` - по верхнему краю
`"c"` - по центру

- Горизонтальное (`vc_horiz_align`):

`"l"` - по левому краю
`"c"` - по центру
`"r"` - по правому краю

## Кастомизация HUD-информации

### Настройка цветов (maingame.xml)
```xml
<hud_info_color>
    <enemy r="255" g="0" b="0" a="128"/>      <!-- Красный для врагов -->
    <neutral r="255" g="255" b="128" a="128"/> <!-- Желтый для нейтралов -->
    <friend r="0" g="255" b="0" a="128"/>      <!-- Зеленый для друзей -->
</hud_info_color>
```

### Позиционирование элементов
```xml
<hud_info>
    <position x="0" y="0"/> <!-- Базовые координаты -->
    <item_name x="0" y1="0.44" y2="0.48" y3="0.55"/> <!-- Вертикальные позиции для разных состояний -->
	<font font="graffiti19"/> <!-- Шрифт текста -->
</hud_info>
```

**Примечание:**

- Параметр `a` (alpha) контролирует прозрачность (128 = 50%)

## Добавление подсказок в главное меню

### Настройка в файлах:
- `ui_mm_opt.xml`
- `ui_mm_opt_16.xml`

### Реализация:
Для добавления подсказки к элементам меню используйте атрибут `hint` с указанием строкового идентификатора из string table.

**Пример реализации:**
```xml
<cap_detail_collision x="77" y="0" width="119" height="21" hint="ui_mm_detail_collision_hint">
    <text font="letterica16" color="ui_6">ui_mm_detail_collision</text>
</cap_detail_collision>
```

### Особенности работы:

- Атрибут `hint` активирует систему подсказок
- Значение должно соответствовать существующему дескриптору в string table
- Подсказка будет отображаться при наведении на элемент интерфейса

**Примечание:**
- Система поддерживает локализацию - текст подсказки берется из соответствующих языковых файлов.

## Поддержка spawn_loadout из Call of Chernobyl

Реализация системы случайного спавна оружия для NPC:

### Формат конфигурации:
```ini
[spawn_loadout]
wpn_ak74u = 1
wpn_ak74 = 1
wpn_spas12 = 1

[spawn_loadout2]
wpn_pb = 1, silencer
wpn_pm = 1
wpn_fort = 1
wpn_sig220 = 1

[spawn]
```

**Особенности системы:**

- Поддерживает несколько наборов экипировки (`spawn_loadout`, `spawn_loadout2` и т.д.)
- Позволяет указывать аддоны для оружия (через запятую)
- Количество задаётся цифровым значением
- Совместимо с основной секцией `[spawn]`

**Примечание:**

- При спавне NPC система случайно выбирает оружие из указанных вариантов
- Можно создавать любое количество loadout-секций
- Поддерживает все стандартные параметры оружия

## Вызов скриптовых функций через инфопорции

### Реализация:

Для выполнения скриптовых функций при активации инфопорции используйте тег `<action>` внутри секции инфопорции.

**Пример:**
```xml
<info_portion id="zat_b14_recon_place">
    <action>mfs_functions.put_the_actor_to_sleep</action>
</info_portion>
```

**Особенности:**
- Функция вызывается при получении игроком данной инфопорции
- Поддерживает любые зарегистрированные скриптовые функции
- Может содержать несколько действий (по одному тегу <action> на строку)

**Примечание:**
- Убедитесь, что вызываемая функция существует и корректно зарегистрирована в скриптовой системе.

## Параметр отзеркаливания текстур для статиков

> **Автор:** Hrusteckiy
> **Статус:** Активно

### Описание

Восстановлена поддержка параметра `mirror` для статических объектов, позволяющая управлять отражением текстур пользовательского интерфейса. Параметр применяется непосредственно в XML-конфигурации нодов статиков.

### Синтаксис и использование

#### Базовая структура
```xml
<static name="static_name" mirror="b">
    ...
</static>
```

### Варианты значений параметра mirror

| Значение | Описание | Эффект |
|----------|----------|---------|
| **b** (both) | Отзеркаливание по обеим осям | Текстура отражается по вертикали и горизонтали |
| **v** (vertical) | Отзеркаливание по вертикали | Текстура переворачивается сверху вниз |
| **h** (horizontal) | Отзеркаливание по горизонтали | Текстура переворачивается слева направо |

### Примеры использования

#### Полное отзеркаливание
```xml
<static name="static_name" mirror="b">
    ...
</static>
```

#### Вертикальное отзеркаливание
```xml
<static name="static_name" mirror="v">
    ...
</static>
```

#### Горизонтальное отзеркаливание
```xml
<static name="static_name" mirror="h">
    ...
</static>
```

### Совместимость

- Полная обратная совместимость с существующим функционалом
- Поддерживается во всех режимах движка (ТЧ, ЧН, ЗП)

# Система динамических иконок HUD

> **Автор:** cari0us
> **Статус:** Поддерживается в режимах Зов Припяти и Чистое Небо

## Активация и настройка

### Основная нода панели
Добавить в `maingame.xml` или `maingame_16.xml` внутри тега `<hud_states>`:

```xml
<indicator_line x="50" y="650" width="900" height="90" 
                vertical="0" 
                clr_only_one="0" 
                clr_fixed="255" 
                dir_left="0" 
                dir_bottom="0" 
                pos_shift_add="5" 
                max_icons="10">
</indicator_line>
```

### Параметры indicator_line

| Параметр | Значение по умолчанию | Тип данных | Описание |
|----------|----------------------|----------|----------|
| **x, y** | 0, 0 | float | Координаты панели |
| **width, height** | float | любые числа | Размеры области отрисовки |
| **vertical** | 0 | int | Вертикальный режим (1 - включено) |
| **clr_only_one** | 0 | int | Отключение градиента цветов |
| **clr_fixed** | 255 | int | Интенсивность критического цвета |
| **dir_left** | 0 | int | Направление справа налево |
| **dir_bottom** | 0 | int | Направление сверху вниз |
| **pos_shift_add** | 0 | int | Смещение между иконками |
| **max_icons** | 50 | int | Максимальное количество иконок |

## Добавление иконок статусов

### Формат иконок
Для каждого статуса добавить отдельную ноду:

```xml
<indicator_bleeding width="28" height="35" stretch="1">
    <texture>ui_inGame2_icon_bleeding</texture>
</indicator_bleeding>

<indicator_radiation width="28" height="35" stretch="1">
    <texture>ui_inGame2_icon_radiation</texture>
</indicator_radiation>

<indicator_hunger width="28" height="35" stretch="1">
    <texture>ui_inGame2_icon_hunger</texture>
</indicator_hunger>

<indicator_weapon width="28" height="35" stretch="1">
    <texture>ui_inGame2_icon_weapon</texture>
</indicator_weapon>

<indicator_psy width="28" height="35" stretch="1">
    <texture>ui_inGame2_icon_psy</texture>
</indicator_psy>
```

### Индикатор переполнения
Добавить для отображения при превышении лимита:

```xml
<indicator_block_icon width="28" height="35" stretch="1">
    <texture>ui_inGame2_blocked_indic_panel</texture>
</indicator_block_icon>
```

## Режимы отображения

### Горизонтальный режим (по умолчанию)
```xml
<indicator_line x="50" y="650" width="900" height="90" vertical="0">
```

### Вертикальный режим
```xml
<indicator_line x="50" y="650" width="90" height="400" vertical="1">
```

### Направление отрисовки
```xml
<!-- Справа налево -->
<indicator_line dir_left="1">

<!-- Сверху вниз -->  
<indicator_line dir_bottom="1">
```

## Цветовые режимы

### Градиентный режим (по умолчанию)
```xml
<indicator_line clr_only_one="0">
```

### Монохромный режим
```xml
<indicator_line clr_only_one="1" clr_fixed="200">
```

## Примеры конфигураций

### Стандартная вертикальная панель
```xml
<indicator_line x="1800" y="300" width="60" height="400" 
                vertical="1" 
                max_icons="5" 
                pos_shift_add="5">
```

### Горизонтальная панель
```xml
<indicator_line x="100" y="600" width="800" height="80" 
                max_icons="8" 
                pos_shift_add="10">
```

### Панель с монохромными иконками
```xml
<indicator_line x="100" y="600" width="800" height="80"
                clr_only_one="1"
                clr_fixed="220"
                max_icons="6">
```

## Поддерживаемые индикаторы

### Базовые
- **indicator_starvation** - Голод
- **indicator_helmet_broken** - Состояние шлема
- **indicator_outfit_broken** - Состояние брони
- **indicator_weapon_broken** - Состояние активного оружия
- **indicator_overweight** - Перегруз
- **indicator_radiation** - Облучение
- **indicator_bleeding** - Кровотечение

### Новые
- **indicator_heating** - Индикатор тепла
- **indicator_frostbite** - Обморожение
- **indicator_psy_health** - Состояние пси-здоровья
- **indicator_filter** - Состояние фильтра противогаза
- **indicator_narcotism** - Наркозависимость
- **indicator_alcoholism** - Алкоголизм
- **indicator_sleepeness** - Сонливость
- **indicator_intoxication** - Интоксикация
- **indicator_thirst** - Жажда
- **indicator_torch_battery** - Состояние батареи

## Особенности реализации

### Автоматическое позиционирование
- Иконки автоматически располагаются друг за другом
- Не требуется указание координат для отдельных иконок
- Динамическое обновление при изменении количества статусов

### Отказоустойчивость
- Отсутствующие иконки игнорируются
- Система продолжает работу при частичной конфигурации

## Рекомендации по использованию

### Размеры иконок
- Соответствие стилю остального HUD
- Единый размер для всех иконок

### Количество иконок
- Оптимально: 6-8 одновременно отображаемых иконок
- Максимум: 10-12 для удобства восприятия
- Использование индикатора переполнения при большом количестве статусов

### Цветовая схема
- Использование градиента для визуальной оценки серьезности статуса
- Монохромный режим для минималистичного интерфейса
- Согласованность с общей цветовой схемой игры

# Параметры загрузочного экрана

> **Авторы:** Xottab_DUTY, carious
> **Статус:** Активно

## Описание
Настройки загрузочного экрана экспортированы из движка в XML и теперь могут быть легко скорректированы при желании разработчика.

## Конфигурация

### Файл конфигурации
`ui_mm_loading_screen.xml` - основной файл настройки загрузочного экрана
`ui_mm_loading_screen_16.xml` - настройки для разрешения `16:9`

### Основные элементы интерфейса

```xml
<!-- Фоновое изображение -->
	<background width="1024" height="768">
	    <auto_static x="102" y="0" width="819" height="768" stretch="1">
	      <texture>ui_mm_loading_screen</texture>
	    </auto_static>
	    <auto_static x="0" y="0" width="104" height="768" stretch="1">
		    <texture>ui_mm_loading_left_widepanel</texture>
	    </auto_static>
	    <auto_static x="920" y="0" width="104" height="768" stretch="1">
		    <texture>ui_mm_loading_right_widepanel</texture>
	    </auto_static>
    </background>

<!-- Логотип загрузки -->
    <loading_logo x="104" y="173" width="816" height="512" stretch="1">
    </loading_logo>

<!-- Прогресс-бар -->
    <loading_progress x="310" y="599" width="405" height="4" horz="1" min="0" max="100" pos="0" inertion="5.0">
        <progress>
            <texture>ui_mm_loading_progress_bar</texture>
        </progress>
        <min_color r="30" g="88" b="126"/>
		<middle_color r="60" g="118" b="156"/>
		<max_color r="90" g="148" b="186"/>
    </loading_progress>

<!-- Фон прогресс-бара -->
    <loading_progress_background x="310" y="599" width="405" height="4">
        <texture width="405" height="4" color="black" a="255">ui_mm_loading_progress_bar</texture>
    </loading_progress_background>

<!-- Форма прогресс-бара -->
	<loading_progress_shape x="100" y="700" width="600" height="20">
		<texture>ui\loading\progress_shape</texture>
	</loading_progress_shape>

<!-- Процент загрузки -->
    <loading_progress_percent x="310" y="574" width="405" height="20" stretch="1">
        <text align="c" r="170" g="170" b="170" a="0" font="letterica18"/>
    </loading_progress_percent>

<!-- Текущая стадия -->
    <loading_stage x="310" y="530" width="405" height="20" stretch="1">
        <text align="c" r="170" g="170" b="170" font="letterica18"/>
    </loading_stage>

<!-- Заголовок подсказки -->
    <loading_header x="310" y="622" width="405" height="20" stretch="1">
        <text align="c" r="103" g="103" b="103" font="letterica18"/>
    </loading_header>

<!-- Номер подсказки -->
    <loading_tip_number x="310" y="658" width="405" height="20" stretch="1">
        <text align="c" r="103" g="103" b="103" font="letterica18"/>
    </loading_tip_number>

<!-- Текст подсказки -->
    <loading_tip x="273" y="676" width="480" height="80" complex_mode="1" stretch="1">
        <text alignment="c" align="c" r="103" g="103" b="103" font="letterica18"/>
    </loading_tip>
```

## Параметры системы

### Консольные команды
- `rs_loadingstages` - Отображение стадии загрузки и процента прогресса

# Опциональный статик сообщения о переключении аима

**Описание:**
При переключении режимов прицеливания, можно добавить статик с сообщением на экране в `ui_custom_msgs.xml`.
Если статик статик отсутствует, сообщение выводиться не будет.

```xml
<alt_aim_switched x="16" y="690" width="800" height="30" ttl="3">
	<text font="arial_14" r="240" g="0" b="0" a="255"/>
</alt_aim_switched>
```

# Опциональная движковая панель компаса

> **Авторы:** DanceManiac
> **Статус:** Активно

## Описание
Горизонтальный компас, работающий на уровне движка, выступающий в качестве альтернативы миникарте. Поддерживает отображение различных типов точек интереса (NPC, квесты, тайники и др.), показывает направления на объекты с цветовой и текстурной дифференциацией, а также отображает расстояние и название ближайшей важной точки.
Класс основан на наработках Lua-аналога от joye-ramone.

## Включение и отключение

Управление отображением миникарты и компаса осуществляется в конфигурационном файле `mfs_adv_xr_params.ltx` (или аналогичном файле пользовательских настроек).

```ini
[ui_settings]
enable_mini_map = true      ; Включение миникарты (по умолчанию true)
enable_compass_panel = false ; Включение горизонтального компаса (по умолчанию false)
```

> **Рекомендация:** При включённом компасе миникарту рекомендуется отключить.

## Конфигурация интерфейса

Визуальное оформление компаса задаётся в файле `ui_axr_compass.xml`, расположенном в `configs/ui`.

### Корневой элемент: `<compass_panel>`

| Атрибут | Тип | По умолчанию | Описание |
|---------|-----|--------------|----------|
| `enabled` | `int` (0/1) | 1 | Глобальное включение компаса (при 0 компас не инициализируется) |

### Секция `<compass_panel:background>`

Фон панели компаса. Инициализируется как статический элемент.

### Секция `<compass_panel:points_frame>`

Рамка-контейнер для отображения всех точек и направлений. Определяет область отсечения.

| Атрибут | Тип | По умолчанию | Описание |
|---------|-----|--------------|----------|
| `points_width` | `float` | 12.0 | Ширина текстур точек (пиксели) |
| `points_height` | `float` | 12.0 | Высота текстур точек (пиксели) |
| `full_visibility_dist` | `float` | 25.0 | Дистанция полной видимости точки |
| `max_visible_dist` | `float` | 50.0 | Дистанция начала появления точки |
| `best_point_angle` | `float` | 25.0 | Угол от центра камеры (градусы), при котором точка считается выбранной для отображения информации |

### Секция `<compass_panel:compass>`

Отображает собственно компас.

### Секция `<compass_panel:danger_panel>` (опционально)

Панель опасностей. В разработке.

### Секция `<compass_panel:point_dist>` (опционально)

Статический текст для отображения расстояния до лучшей точки. Текст центрируется автоматически.

### Секция `<compass_panel:point_name>` (опционально)

Статический текст для отображения названия лучшей точки. Текст центрируется автоматически.

### Секция `<compass_panel:directions>` (опционально)

Настройка отображения сторон света.

| Атрибут | Тип | По умолчанию | Описание |
|---------|-----|--------------|----------|
| `offset_y` | `float` | 25.0 | Вертикальное смещение для всех направлений |
| `fade_near` | `float` | 0.15 | Граница затухания текста у краёв панели (в долях ширины) |

**Дочерние элементы:** `north`, `northeast`, `east`, `southeast`, `south`, `southwest`, `west`, `northwest`

| Атрибут | Тип | По умолчанию | Описание |
|---------|-----|--------------|----------|
| `enabled` | `int` (0/1) | 1 | Отображение направления |
| `str_id` | `string` | `ui_st_compass_n`, `ui_st_compass_ne` и т.д. | Ключ локализации |
| `angle` | `float` | 0, 45, 90... | Угол направления в градусах |
| `offset_y` | `float` | — | Индивидуальное вертикальное смещение |
| `color` | `Fvector` | 225, 255, 255 | Цвет текста (R,G,B) |
| `font` | `string` | `letterica16` | Шрифт текста |

> **Полный пример конфигурации:** `configs\ui\ui_axr_compass.xml`

## Настройка точек (меток) на карте

Для отображения точки в компасе необходимо явно разрешить это в конфигурации соответствующего спота. Настройки хранятся в файлах `ui_maps_spots_xxx.xml`.

### Атрибут `compass_avail`

Добавляется в ноду описания спота:

```xml
<enemy_location hint="enemy" no_offline="1" compass_avail="1">
    <!-- ... -->
</enemy_location>
```

| Атрибут | Тип | По умолчанию | Описание |
|---------|-----|--------------|----------|
| `compass_avail` | `int` (0/1) | 0 | Разрешает отображение точки на панели компаса |

### Настройка внешнего вида точки

Внешний вид точки для компаса настраивается в секции `mini_map`. Если параметры для компаса не указаны, используются параметры миникарты (`spot`). Можно задать отдельные настройки:

```xml
<enemy_location hint="enemy" no_offline="1" compass_avail="1">
    <mini_map spot="enemy_mini_spot" compass_spot="enemy_compass_spot"/>
</enemy_location>

<enemy_compass_spot width="4" height="4" stretch="1" alignment="c">
    <texture r="255" g="200" b="0">mfs_enemy_npc_dot</texture>
</enemy_compass_spot>
```

## Принцип работы

После настройки и включения компаса в `mfs_adv_xr_params.ltx` стандартная миникарта заменяется на горизонтальный компас, который отображает направления и ключевые точки в соответствии с заданными параметрами.

---

# Класс мульти-элементов

> **Авторы:** DanceManiac
> **Статус:** Активно

## Описание
Улучшенный аналог статиков с поддержкой опциональных шкал прогресса, шейпов, вывода значения и стрелок. Позволяет создавать сложные интерфейсные элементы в одном xml-узле.

## Базовая структура

```xml
<my_multi_element x="16" y="660" width="24" height="41" stretch="1">
    <!-- Содержимое -->
</my_multi_element>
```

## Дочерние элементы

### Текстура (основной статик)

```xml
<texture>ui_inGame2_multi_element</texture>
```

Если указан только этот элемент, поведение аналогично обычному статику.

### Вывод значения (`<value>`)

| Атрибут | Тип | Описание |
|---------|-----|----------|
| `x` | `int` | Координата X |
| `y` | `int` | Координата Y |
| `width` | `int` | Ширина |
| `height` | `int` | Высота |
| `magnitude` | `float` | Множитель значения (значение / magnitude = отображаемое число) |
| `unit_str` | `string` | Ключ локализации единицы измерения |

**Дочерний элемент `<text>`:**

| Атрибут | Описание |
|---------|----------|
| `font` | Шрифт (например, `letterica16`) |
| `color` | Цвет (например, `ui_6`) |
| `vert_align` | Вертикальное выравнивание (`c` — центр) |

**Пример:**
```xml
<value x="0" y="40" width="32" height="18" magnitude="100" unit_str="sec">
    <text font="letterica16" color="ui_6" vert_align="c"/>
</value>
```

### Прогресс-бар (`<progress_bar>`)

| Атрибут | Тип | Описание |
|---------|-----|----------|
| `x` | `int` | Координата X |
| `y` | `int` | Координата Y |
| `width` | `int` | Ширина |
| `height` | `int` | Высота |
| `horz` | `int` (0/1) | Ориентация: 1 — горизонтальный, 0 — вертикальный |
| `min` | `float` | Минимальное значение |
| `max` | `float` | Максимальное значение |
| `pos` | `float` | Начальная позиция |

**Дочерний элемент `<progress>`:**

| Атрибут | Описание |
|---------|----------|
| `stretch` | Растягивать ли текстуру |

**Дочерний элемент `<texture>` внутри `<progress>`:**

| Атрибут | Описание |
|---------|----------|
| `r, g, b` | Цвет текстуры |

**Пример:**
```xml
<progress_bar x="0" y="-20" width="133" height="15" horz="1" min="0" max="1" pos="0">
    <progress stretch="1">
        <texture r="142" g="149" b="149">ui_inGame2_inventory_progress_bar</texture>
    </progress>
</progress_bar>
```

### Прогресс-шейп (`<progress_shape>`)

Круговая шкала прогресса (например, радиальная).

| Атрибут | Тип | Описание |
|---------|-----|----------|
| `x` | `int` | Координата X |
| `y` | `int` | Координата Y |
| `width` | `int` | Ширина |
| `height` | `int` | Высота |
| `sector_count` | `int` | Количество секторов (сегментов) |
| `clockwise` | `int` (0/1) | Направление: 1 — по часовой стрелке |
| `blend` | `int` (0/1) | Смешивание секторов |
| `begin_angle` | `float` | Начальный угол (в оборотах, где 1 = 360°) |
| `end_angle` | `float` | Конечный угол |

**Пример:**
```xml
<progress_shape x="-30" y="-20" width="96" height="96" sector_count="36" clockwise="1" blend="0" begin_angle="0.75" end_angle="-0.75">
    <texture>ui_hud2_rad01_progress</texture>
</progress_shape>
```

### Стрелка (`<arrow>`)

Аналог стрелочных индикаторов из Чистого Неба (радиусные приборы).

| Атрибут | Тип | Описание |
|---------|-----|----------|
| `x` | `int` | Координата X |
| `y` | `int` | Координата Y |
| `width` | `int` | Ширина |
| `height` | `int` | Высота |
| `heading` | `int` (0/1) | 1 — направление указывает значение, 0 — противоположное |
| `clockwise` | `int` (0/1) | Направление вращения |
| `begin_angle` | `float` | Начальный угол |
| `end_angle` | `float` | Конечный угол |
| `ang_velocity` | `float` | Угловая скорость (чувствительность) |

**Пример:**
```xml
<arrow x="8" y="-50" width="9" height="97" heading="1" clockwise="1" begin_angle="0.75" end_angle="-0.75" ang_velocity="0.75">
    <texture a="255">ui_hud2_rad01_arrow</texture>
</arrow>
```

### Тень стрелки (`<arrow_shadow>`)

Используется совместно со стрелкой для создания эффекта тени. Атрибуты аналогичны `<arrow>`.

**Пример:**
```xml
<arrow_shadow x="8" y="-50" width="9" height="97" heading="1" clockwise="1" begin_angle="0.75" end_angle="-0.8" ang_velocity="0.75">
    <texture a="250">ui_hud2_rad01_arrow_shadow</texture>
</arrow_shadow>
```

## Полный пример

```xml
<my_multi_element x="16" y="660" width="24" height="41" stretch="1">
    <texture>ui_inGame2_multi_element</texture>
    
    <value x="0" y="40" width="32" height="18" magnitude="100" unit_str="sec">
        <text font="letterica16" color="ui_6" vert_align="c"/>
    </value>
    
    <progress_bar x="0" y="-20" width="133" height="15" horz="1" min="0" max="1" pos="0">
        <progress stretch="1">
            <texture r="142" g="149" b="149">ui_inGame2_inventory_progress_bar</texture>
        </progress>
    </progress_bar>
    
    <progress_shape x="-30" y="-20" width="96" height="96" sector_count="36" clockwise="1" blend="0" begin_angle="0.75" end_angle="-0.75">
        <texture>ui_hud2_rad01_progress</texture>
    </progress_shape>
    
    <arrow x="8" y="-50" width="9" height="97" heading="1" clockwise="1" begin_angle="0.75" end_angle="-0.75" ang_velocity="0.75">
        <texture a="255">ui_hud2_rad01_arrow</texture>
    </arrow>
    
    <arrow_shadow x="8" y="-50" width="9" height="97" heading="1" clockwise="1" begin_angle="0.75" end_angle="-0.8" ang_velocity="0.75">
        <texture a="250">ui_hud2_rad01_arrow_shadow</texture>
    </arrow_shadow>
</my_multi_element>

---

# Индикаторы бустов на мульти-элементах

> **Авторы:** DanceManiac
> **Статус:** Активно

## Описание

Индикаторы бустов (пища, медикаменты) переработаны с использованием класса мульти-элементов. Теперь они поддерживают вывод времени действия в различных форматах: текстовое значение, прогресс-бар, круговой прогресс-шейп или стрелочный индикатор.

## Базовая структура

```xml
<indicator_booster_health x="16" y="660" width="24" height="41" stretch="1">
    <!-- Содержимое -->
</indicator_booster_health>
```

Аналогичные индикаторы:

- `indicator_booster_health` — индикатор эффектов здоровья
- `indicator_booster_psy` — индикатор психостимуляторов
- Другие бустеры по аналогии

## Дочерние элементы

### Текстура (основной статик)

```xml
<texture>ui_inGame2_multi_element</texture>
```

### Вывод значения (`<value>`)

Отображает оставшееся время действия буста.

| Атрибут | Тип | Описание |
|---------|-----|----------|
| `x` | `int` | Координата X |
| `y` | `int` | Координата Y |
| `width` | `int` | Ширина |
| `height` | `int` | Высота |
| `magnitude` | `float` | Множитель значения (значение / magnitude = отображаемое число) |
| `unit_str` | `string` | Ключ локализации единицы измерения (например, `sec`) |

**Дочерний элемент `<text>`:**

| Атрибут | Описание |
|---------|----------|
| `font` | Шрифт (например, `letterica16`) |
| `color` | Цвет (например, `ui_6`) |
| `vert_align` | Вертикальное выравнивание (`c` — центр) |

**Пример:**
```xml
<value x="0" y="40" width="32" height="18" magnitude="100" unit_str="sec">
    <text font="letterica16" color="ui_6" vert_align="c"/>
</value>
```

### Прогресс-бар (`<progress_bar>`)

Линейная шкала оставшегося времени.

| Атрибут | Тип | Описание |
|---------|-----|----------|
| `x` | `int` | Координата X |
| `y` | `int` | Координата Y |
| `width` | `int` | Ширина |
| `height` | `int` | Высота |
| `horz` | `int` (0/1) | Ориентация: 1 — горизонтальный, 0 — вертикальный |
| `min` | `float` | Минимальное значение |
| `max` | `float` | Максимальное значение |
| `pos` | `float` | Начальная позиция |

**Пример:**
```xml
<progress_bar x="0" y="-20" width="133" height="15" horz="1" min="0" max="1" pos="0">
    <progress stretch="1">
        <texture r="142" g="149" b="149">ui_inGame2_inventory_progress_bar</texture>
    </progress>
</progress_bar>
```

### Прогресс-шейп (`<progress_shape>`)

Круговая шкала оставшегося времени.

| Атрибут | Тип | Описание |
|---------|-----|----------|
| `x` | `int` | Координата X |
| `y` | `int` | Координата Y |
| `width` | `int` | Ширина |
| `height` | `int` | Высота |
| `sector_count` | `int` | Количество секторов |
| `clockwise` | `int` (0/1) | Направление: 1 — по часовой стрелке |
| `blend` | `int` (0/1) | Смешивание секторов |
| `begin_angle` | `float` | Начальный угол (в оборотах) |
| `end_angle` | `float` | Конечный угол |

**Пример:**
```xml
<progress_shape x="-30" y="-20" width="96" height="96" sector_count="36" clockwise="1" blend="0" begin_angle="0.75" end_angle="-0.75">
    <texture>ui_hud2_rad01_progress</texture>
</progress_shape>
```

### Стрелка (`<arrow>`)

Стрелочный индикатор (доступен для ЗП и ЧН).

| Атрибут | Тип | Описание |
|---------|-----|----------|
| `x` | `int` | Координата X |
| `y` | `int` | Координата Y |
| `width` | `int` | Ширина |
| `height` | `int` | Высота |
| `heading` | `int` (0/1) | Направление стрелки |
| `clockwise` | `int` (0/1) | Направление вращения |
| `begin_angle` | `float` | Начальный угол |
| `end_angle` | `float` | Конечный угол |
| `ang_velocity` | `float` | Угловая скорость |

**Пример:**
```xml
<arrow x="8" y="-50" width="9" height="97" heading="1" clockwise="1" begin_angle="0.75" end_angle="-0.75" ang_velocity="0.75">
    <texture a="255">ui_hud2_rad01_arrow</texture>
</arrow>
```

### Тень стрелки (`<arrow_shadow>`)

Тень для стрелочного индикатора (доступна для ЗП и ЧН). Атрибуты аналогичны `<arrow>`.

**Пример:**
```xml
<arrow_shadow x="8" y="-50" width="9" height="97" heading="1" clockwise="1" begin_angle="0.75" end_angle="-0.8" ang_velocity="0.75">
    <texture a="250">ui_hud2_rad01_arrow_shadow</texture>
</arrow_shadow>
```

## Полный пример

```xml
<indicator_booster_health x="16" y="660" width="24" height="41" stretch="1">
    <texture>ui_inGame2_multi_element</texture>
    
    <value x="0" y="40" width="32" height="18" magnitude="100" unit_str="sec">
        <text font="letterica16" color="ui_6" vert_align="c"/>
    </value>
    
    <progress_bar x="0" y="-20" width="133" height="15" horz="1" min="0" max="1" pos="0">
        <progress stretch="1">
            <texture r="142" g="149" b="149">ui_inGame2_inventory_progress_bar</texture>
        </progress>
    </progress_bar>
    
    <progress_shape x="-30" y="-20" width="96" height="96" sector_count="36" clockwise="1" blend="0" begin_angle="0.75" end_angle="-0.75">
        <texture>ui_hud2_rad01_progress</texture>
    </progress_shape>
    
    <arrow x="8" y="-50" width="9" height="97" heading="1" clockwise="1" begin_angle="0.75" end_angle="-0.75" ang_velocity="0.75">
        <texture a="255">ui_hud2_rad01_arrow</texture>
    </arrow>
    
    <arrow_shadow x="8" y="-50" width="9" height="97" heading="1" clockwise="1" begin_angle="0.75" end_angle="-0.8" ang_velocity="0.75">
        <texture a="250">ui_hud2_rad01_arrow_shadow</texture>
    </arrow_shadow>
</indicator_booster_health>
```

## Примечание

Стрелочные индикаторы (`arrow` и `arrow_shadow`) доступны только в версиях для Зова Припяти и Чистого Неба. В Тень Чернобыля используется только прогресс-бар и текстовое значение.

---

[◄ На главную](./Home)