# Enhanced Shaders and Color Grading

> **Автор:** KennShade
> **Интеграция и улучшения:** yohjimane, DanceManiac
> **Статус:** Активно

## Описание
**Enhanced Shaders and Color Grading** — это комплексный графический мод для S.T.A.L.K.E.R. Anomaly, интегрированный в Advanced X-Ray. Аддон перерабатывает систему освещения и постобработки движка X-Ray, добавляя современные техники рендеринга и расширенные возможности настройки визуала.

---

## Ключевые особенности

### Графические улучшения:
- **Gamma correct lighting**: Физически корректное освещение для более естественного вида.
- **PBR style specular effects**: Специлярные эффекты в стиле PBR (Physically Based Rendering).
- **Translucency effects**: Эффекты просвечивания для травы и деревьев.
- **Mipfog**: Туман с мипмаппингом, вдохновленный Uncharted 4.
- **ACES based color grading**: Цветокоррекция на основе промышленного стандарта ACES.
- **Improved bloom blending**: Улучшенное смешение bloom-эффектов.
- **Reoriented normal mapping**: Улучшенный блендинг нормалей.

---

## Совместимость:
- **Рендер**: Только **DirectX 11 (R4)**.

---

## Кастомизация

### Настройка PBR (pbr_settings.h):
```cpp
#define USE_BURLEY_DIFFUSE        ; Диффузная модель Disney Burley (вкл. по умолчанию)
#define USE_GGX_SPECULAR          ; GGX specular (выкл. по умолчанию)
#define ALBEDO_BOOST 0.50         ; Усиление яркости диффузной текстуры
#define ALBEDO_AMOUNT 1.00        ; Яркость диффузной текстуры
#define ROUGHNESS_LOW 0.5         ; Минимальное значение шероховатости
#define ROUGHNESS_HIGH 1.0        ; Максимальное значение шероховатости
#define SPECULAR_BASE 0.04        ; Базовое значение specular
```

---

## Ссылки

- [Enhanced Shaders and Color Grading на ModDB](https://www.moddb.com/mods/stalker-anomaly/addons/enhanced-shaders-and-color-grading-for-151)

## См. также
- [Консольные команды](./ConsoleCommands)
- [Screen Space Shaders](./ScreenSpaceShaders)

---

[◄ Назад](./Rendering)