# Иконки редактора Nova Engine

Это обычные PNG с прозрачным фоном. Нарисуйте свою картинку и сохраните поверх старой с тем же именем.
Новые — 128x128, остальные 64x64; можно любой размер, лучше квадратный (64 или 128).

После замены: меню **Tools → «Перечитать иконки»** (в английском интерфейсе Reload icons) (или перезапуск редактора).

- `classes/` - значки объектов в Explorer, меню вставки, вкладках и Properties. Имя файла = имя класса:
  `Part.png`, `Model.png`, `Script.png`, `LocalScript.png`, `Workspace.png` и так далее.
- `toolbar/` - кнопки верхней панели: `new`, `open`, `save`, `save_as`, `select`, `move`, `rotate`, `scale`,
  `part`, `mesh`, `model`, `terrain`, `light`, `ui`, `play`, `pause`, `stop`, `settings`, `build`, `snap`, `preview`, `show_ui`, `show_shaders`.
  Файл с окончанием `_active` показывается, когда кнопка включена. Если его нет, берётся обычный.
- `ui/` - мелкие значки панелей: `logo`, `search`, `close`, `add`, `copy`, `info`, `warn`, `error`, `sun`; редактор интерфейса:
  `eye`, `eye_off`, `lock`, `unlock`, `align_*`, `spread_h`, `spread_v`, `forward`, `backward`, `group`, `fill`, `layers`, `templates`.

Если какой-то картинки нет, редактор покажет простой встроенный рисунок или одну подпись.
Цвет картинки не меняется; неактивные кнопки и объекты рисуются полупрозрачными.
