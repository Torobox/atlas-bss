# Atlas BSS — Theme Switcher

Модифицированная версия скрипта Atlas (Bee Swarm Simulator) с системой смены тем и встроенным редактором цветов.

## Компактный запуск

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Torobox/atlas-bss/main/atlas.lua"))()
```

Тот же код лежит в [`loader.lua`](loader.lua).

## Встроенные темы

Переключение в интерфейсе: **Config → Settings → Theme**.

| Тема | Описание |
| --- | --- |
| `Dark` | стандартная тёмная (по умолчанию) |
| `Light` | светлая |
| `Midnight` | глубокий сине-чёрный |
| `Ocean` | морская |
| `Amethyst` | фиолетовая |
| `Emerald` | зелёная |
| `Crimson` | красная |
| `Sand` | тёплая светлая |

Выбранная тема сохраняется в конфиге (`misc.theme`) и применяется при следующем запуске / загрузке конфига.

## Редактор своей темы

**Config → Theme Editor** — можно менять любые цвета интерфейса прямо в игре:

- **Color Role** — что меняем: фон, панели, кнопки, контролы, слайдеры, акцент, попапы, текст, приглушённый/яркий текст, разделители, оверлей, текст на акценте.
- **Red / Green / Blue** — ползунки 0–255, цвет применяется сразу (живой предпросмотр).
- **Hex (#RRGGBB)** — ввод цвета вручную, поддерживается и короткая форма `#RGB`.
- **New Custom Theme** — создать свою копию текущей темы (например `My Theme`).
- **Delete Custom Theme** — удалить текущую свою тему и вернуться на `Dark`.

Если начать менять цвет, стоя на встроенной теме, она автоматически создаст копию `My Theme` и переключится на неё. Свои темы хранятся в `atlas/themes.json`, попадают в выпадающий список **Theme** и сохраняются между запусками.

## API

```lua
_G.atlasSetTheme("Light") -- переключить и сохранить тему
_G.atlasSetTheme("Ocean")
_G.atlasSetTheme("My Theme")
```

- `_G.atlasSetTheme(name)` — применяет тему ко всему интерфейсу (включая шаблоны и лениво создаваемые окна) и сохраняет её в текущий конфиг.
- `_G.atlasThemes` — таблица тем: `Color3` по ролям `bg`, `panel`, `btn`, `ctrl`, `fill`, `accent`, `modal`, `text`, `muted`, `dim`, `divider`, `veil`, `onAccent`.

### Своя тема кодом

```lua
local t = {}
for k, v in pairs(_G.atlasThemes.Dark) do
	t[k] = v
end

t.name = "Custom"
t.accent = Color3.fromRGB(255, 120, 0)

_G.atlasThemes.Custom = t
_G.atlasSetTheme("Custom")
```

## Файлы

- `atlas.lua` — основной скрипт.
- `loader.lua` — компактный загрузчик.
