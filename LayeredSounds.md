# Система многослойных звуков

> **Авторы:** [Anomaly (xray-monolith)](https://bitbucket.org/anomalymod/xray-monolith/src/master/)
> **Дополнительные улучшения:** DanceManiac
> **Статус:** Активно

## Описание
Вместо прямого указания пути к звуку можно использовать секции со слоями.

### Расширенный функционал в Advanced X-Ray

- Добавлена поддержка звуков на дистанции. Они начинают работать, если источник звука находится достаточно далеко от игрока.
- Реализованы специализированные рандомные слои. Они могут работать независимо от основных слоёв, либо в связке с ними.
Такие слои запускаются не все одновременно, а только один из них, случайный.
Также, добавлены отдельные рандомные слои для отдалённых звуков.

## Пример конфигурации

```ini
[grenade_f1] ; конфиг гранаты Ф1
snd_explode = grenade_f1_snd_explode ; указание на секцию слоёв

[grenade_f1_snd_explode] ; секция слоёв
; Основные звуки взрыва
snd_1_layer = weapons\explo\frage_grenade_explotion\frage_grenade_01
snd_1_layer1 = weapons\explo\frage_grenade_explotion\frage_grenade_02
snd_1_layer2 = weapons\explo\frage_grenade_explotion\frage_grenade_03

; Вариации звуков земли
snd_2_layer = weapons\explo\dirt1
snd_2_layer1 = weapons\explo\dirt2
snd_2_layer2 = weapons\explo\dirt3

; Дальние звуки
snd_3_layer = weapons\explo\frage_grenade_explotion\frage_grenade_dist_01
snd_3_layer1 = weapons\explo\frage_grenade_explotion\frage_grenade_dist_02
snd_3_layer2 = weapons\explo\frage_grenade_explotion\frage_grenade_dist_03

; Бас-компонент
snd_4_layer = weapons\explo\expfarbass

; Случаные звуки
snd_1_layer_rnd = weapons\explo\frage_grenade_explotion\frage_grenade_04
snd_1_layer_rnd = weapons\explo\frage_grenade_explotion\frage_grenade_05
snd_1_layer_rnd = weapons\explo\frage_grenade_explotion\frage_grenade_06
snd_1_layer_rnd = weapons\explo\frage_grenade_explotion\frage_grenade_07

; Случаные дальние звуки
snd_1_layer_dist_rnd = weapons\explo\frage_grenade_explotion\frage_grenade_dist_04
snd_1_layer_dist_rnd = weapons\explo\frage_grenade_explotion\frage_grenade_dist_05
snd_1_layer_dist_rnd = weapons\explo\frage_grenade_explotion\frage_grenade_dist_06
snd_1_layer_dist_rnd = weapons\explo\frage_grenade_explotion\frage_grenade_dist_07
```

## Особенности реализации

- Каждый слой (1_layer, 2_layer и т.д.) представляет отдельный звук
- Внутри каждого слоя можно указывать несколько вариантов (layer, layer1, layer2...)
- Поддержка системы рандомизации и звуков на дальних дистанциях
- Все активные слои микшируются вместе при воспроизведении

---

[◄ На главную](./Home)