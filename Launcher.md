# M.F.S. Team Launcher - Настройка

## Основная информация
Для работы с лаунчером создайте файл `launcher.ini` в той же папке, где находится исполняемый файл лаунчера.

## Параметры конфигурации

### Ссылки
| Параметр | Значение | Описание |
|----------|----------|----------|
| `vk_link` | URL | Ссылка при нажатии на иконку VK |
| `discord_link` | URL | Ссылка при нажатии на иконку Discord |
| `appro_link` | URL | Ссылка при нажатии на иконку AP-PRO |
| `boosty_link` | URL | Ссылка при нажатии на иконку Boosty |

### Настройки лаунчера
| Параметр | Допустимые значения | Описание |
|----------|---------------------|----------|
| `quick_start` | `true`/`false` | Прямой запуск игры без отображения окна лаунчера |
| `language` | `Russian`/`English` | Выбор языка интерфейса |
| `disable_check_version` | `true`/`false` | Отключение проверки версии движка |
| `custom_user_key` | string | Пользовательские ключи запуска |

## Пример конфигурации
```ini
quick_start = true
language = Russian
disable_check_version = false
custom_user_key = -nointro -lua_dbg -xclsx

vk_link = https://vk.com/your_page
discord_link = https://discord.gg/your_invite
```

---

[◄ На главную](./Home)