# Atlas BSS — Theme Switcher

Модифицированная версия скрипта Atlas (Bee Swarm Simulator) с системой смены тем оформления.

## Компактный запуск

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Torobox/atlas-bss/main/atlas.lua"))()
```

Тот же код лежит в [`loader.lua`](loader.lua).

## Темы

Переключение в интерфейсе: **Config → Settings → Theme**.

Доступные темы:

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

## API

```lua
_G.atlasSetTheme("Light") -- переключить и сохранить тему
_G.atlasSetTheme("Ocean")
_G.atlasSetTheme("Dark")
```

- `_G.atlasSetTheme(name)` — применяет тему ко всему интерфейсу (включая шаблоны и лениво создаваемые окна) и сохраняет её в текущий конфиг.
- `_G.atlasThemes` — таблица тем: `Color3` по ролям `bg`, `panel`, `btn`, `ctrl`, `fill`, `accent`, `modal`, `text`, `muted`, `dim`, `divider`, `veil`, `onAccent`.

### Своя тема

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
