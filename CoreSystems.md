# Базовые системы Advanced X-Ray

## Поддержка игровых частей

**Авторы:** @BearIvan, @Xottab_DUTY, @Hrusteckiy, @DanceManiac, @xrSimpodin, @SkyLoaderr
**Статус:** Активно  

### Описание

Advanced X-Ray поддерживает три основные игровые части серии S.T.A.L.K.E.R. через систему режимов работы. Каждый режим активирует соответствующие игровые механики, контент и особенности оригинальных игр.

### Конфигурация режимов

#### Режим "Зов Припяти" (по умолчанию)
```ini
engine_mode = cop
```

- **Статус:** Стабильная версия
- **Требования:** Ресурсы (gamedata) от Зова Припяти версии 1.6.02
- **Особенности:** Полная поддержка всего функционала Advanced X-Ray

#### Режим "Чистое Небо"
```ini
engine_mode = cs
```

- **Статус:** Стабильная версия
- **Требования:** Ресурсы (gamedata) от Чистого Неба версии 1.5.10
- **Особенности:** Поддержка большинства функций Advanced X-Ray, адаптированных под механики Чистого Неба

#### Режим "Тень Чернобыля"
```ini
engine_mode = soc
```

- **Статус:** Открытое бета-тестирование
- **Требования:** Ресурсы (gamedata) от Тени Чернобыля версии 1.0006
- **Особенности:** Поддержка большинства функций Advanced X-Ray, адаптированных под механики Тени Чернобыля

### Особенности реализации

#### Совместимость функционала
- Все режимы поддерживают основные графические улучшения Advanced X-Ray
- Некоторые специфические функции могут быть недоступны в отдельных режимах

#### Режим "Тень Чернобыля"
- Находится в активной разработке
- Не рекомендуется для создания модификаций
- Для модификации Тени Чернобыля рекомендуется использовать [OGSR Engine](https://github.com/OGSR/OGSR-Engine)

### Настройка и конфигурация

#### Базовая конфигурация
1. Откройте файл `mfs_adv_xr_params.ltx`
2. Установите параметр `engine_mode` в нужное значение
3. Убедитесь в наличии соответствующих игровых ресурсов
4. Запустите игру

### Рекомендации

#### Для разработчиков модификаций
- Разрабатывайте модификации с учетом целевого режима движка
- Тестируйте функциональность во всех поддерживаемых режимах
- Указывайте совместимость с конкретными режимами в описании модификации

#### Для игроков
- Используйте режим, соответствующий имеющимся игровым ресурсам
- При возникновении проблем проверьте корректность указания режима
- Для режима "Тень Чернобыля" ожидайте возможные нестабильности и ограничения

## Поддержка текстур BC7

### Описание

Движок обеспечивает нативную поддержку сжатия текстур с использованием формата **BC7** (Block Compression 7), определенного в стандарте Microsoft DirectX. Этот формат предназначен для сжатия высококачественных текстур с RGB и RGBA-каналами и обеспечивает наилучшее качество изображения среди алгоритмов сжатия с потерями для современных GPU.

## Рекомендации по применению

| Тип текстуры | Рекомендуемый формат | Примечание |
|----------|-----|----------------------|----------|
| **Цветные текстуры (Albedo/Diffuse)** | `BC7` | Основной выбор для высококачественного рендеринга. |
| **Нормали (Normal Maps)** | `BC7` | Лучшее качество, чем BC5, но может быть избыточно. |
| **HDR-текстуры / Lightmaps** | `DXT5` | **Не используйте BC7.** |
| **Одноцветные маски (R/G/B)** | `DXT1` | Для монохромных и двухканальных масок BC7 неэффективен. |
| **Текстуры UI** | `DXT5` | **Не используйте BC7.** |

## Поддержка RenderDoc

### Описание

Интеграция с **RenderDoc** предоставляет расширенные возможности отладки графического конвейера. Модуль автоматически загружается при наличии renderdoc.dll и предоставляет детальный контроль над захватом кадров.

### Инициализация

RenderDoc автоматически инициализируется при старте приложения если обнаружена renderdoc.dll. 

```cpp
// Автозагрузка библиотеки
static HMODULE hModule = GetModuleHandle("renderdoc.dll");
if (!hModule)
    hModule = LoadLibrary("renderdoc.dll");
```

### Конфигурация

#### Пути сохранения
Захваченные кадры сохраняются в папку:
```
$app_data_root$/renderdoc_captures/
```

#### Настройки захвата
```cpp
// Отключение обработки сбоев
g_renderdoc_api->UnloadCrashHandler();

// Установка горячих клавиш
RENDERDOC_InputButton CaptureButton[] = { eRENDERDOC_Key_Home };
g_renderdoc_api->SetCaptureKeys(CaptureButton, std::size(CaptureButton));

// Расширенные настройки
g_renderdoc_api->SetCaptureOptionU32(eRENDERDOC_Option_AllowVSync, 0);
g_renderdoc_api->SetCaptureOptionU32(eRENDERDOC_Option_DebugOutputMute, 0);
g_renderdoc_api->SetCaptureOptionU32(eRENDERDOC_Option_RefAllResources, 1);
g_renderdoc_api->SetCaptureOptionU32(eRENDERDOC_Option_CaptureCallstacks, 1);
g_renderdoc_api->SetCaptureOptionU32(eRENDERDOC_Option_VerifyBufferAccess, 1);
g_renderdoc_api->SetCaptureOptionU32(eRENDERDOC_Option_APIValidation, 1);
g_renderdoc_api->SetCaptureOptionU32(eRENDERDOC_Option_CaptureAllCmdLists, 1);
```

### Компиляция шейдеров

При использовании ключа `-shadersdbg` включается отладочная компиляция шейдеров:

```cpp
DWORD Flags = D3DCOMPILE_PACK_MATRIX_ROW_MAJOR | D3DCOMPILE_OPTIMIZATION_LEVEL3;
if (strstr(Core.Params, "-shadersdbg")) {
    Flags |= D3DCOMPILE_DEBUG;
    Flags |= D3DCOMPILE_SKIP_OPTIMIZATION;
}
```

### Использование

#### Захват кадров
- Нажмите **Home** для захвата текущего кадра
- Кадры автоматически сохраняются в указанную папку
- Для анализа откройте .rdc файл в RenderDoc

#### Отладочные возможности
- Полный доступ к буферам и текстурам
- Трассировка вызовов и стеки вызовов
- Валидация API вызовов
- Отладка всех командных списков

### Особенности реализации

- Автоматическое определение наличия RenderDoc
- Безопасная инициализация через RENDERDOC_GetAPI
- Гибкая настройка параметров захвата
- Интеграция с системой компиляции шейдеров

# Внутринние изменения кода

## Новые аргументы CParticlesPlayer::StartParticles
| Аргумент | Тип | Описание | Значение по умолчанию |
|----------|-----|----------|-----------------------|
| **auto_stop** | `bool` | Автоматическая остановка частиц | false |
| **hud_mode** | `bool` | Установка HUD-режима | false |
| **ignore_playing** | `bool` | Игнорирование уже играющих партиклов | false |

## Функция нормализации значений remapval

### Описание
Переводит отрезок из одной размерности в другую. Таким образом, значение от -30 до +30 можно перевести в размерность от нуля до единицы. Мне это понадобилось для индикатора температуры, когда при -30° будет синий цвет, а при +30° будет оттенок красного.

### Использование

```c++
float heating = pActor->GetHeatingStatus();
float cur_temperature = g_pGamePersistent->Environment().CurrentEnv->m_fAirTemperature;

if (GameConstants::GetActorFrostbite())
{
	float diff = cur_temperature + heating;
	string256 temper = "";

	Fcolor curr;
	Fcolor neg;
	Fcolor neut;
	Fcolor pos;
	u32 clr_blue = color_rgba(0, 0, 255, 255);
	u32 clr_neut = color_rgba(255, 255, 255, 255);
	u32 clr_red = color_rgba(255, 0, 0, 255);
	float zero_to_one = remapval(diff, -30.f, 40.f, 0.f, 1.f);
	curr.lerp(neg.set(clr_blue), neut.set(clr_neut), pos.set(clr_red), zero_to_one);
	if (diff < 0)
		xr_sprintf(temper, "%.1f %s", diff, *CStringTable().translate("st_degree"));
	else
		xr_sprintf(temper, "+%.1f %s", diff, *CStringTable().translate("st_degree"));
	m_ind_temperature->TextItemControl()->SetTextColor(curr.get());
	m_ind_temperature->TextItemControl()->SetText(temper);
}```

Цвета и границы указаны для примера, но стоит обратить внимание на то, как происходит перевод отрезка в требуемую размерность:
`float zero_to_one = remapval(diff, -30.f, 30.f, 0.f, 1.f);`

---

[◄ На главную](./Home)