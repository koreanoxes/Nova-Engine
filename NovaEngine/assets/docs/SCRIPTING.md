# Скрипты и сервисы Nova Engine

Язык скриптов — Luau, устройство объектов — как в Roblox Studio.

## Сервисы

| Сервис | Назначение | Видит клиент |
|---|---|---|
| Workspace | игровой мир: только эти объекты рисуются и участвуют в физике | да |
| Players | игроки; `Player1` появляется при запуске, остальные — в Team Test | да |
| ReplicatedStorage | ассеты вне мира, общие для сервера и клиента | да |
| ServerScriptService | серверные скрипты | **нет** (пустой) |
| ServerStorage | серверное хранилище | **нет** (пустой) |
| LocalScriptService | клиентские скрипты | да |
| LocalStorage | клиентское хранилище | да |
| GuiService | шаблоны интерфейса: `ScreenGui` копируются игроку в `PlayerGui` | да |
| StarterPack | предметы (`Tool`), которые игрок получает при появлении | да |
| SoundService | звуки, слышные везде одинаково (музыка) | да |
| EventService | RemoteEvent, RemoteFunction, BindableEvent, BindableFunction | да |
| StarterPlayer | настройки персонажа и камеры; скрипты отсюда копируются игроку в `PlayerScripts` | да |
| LightningService | свет, небо, цветокоррекция | да |
| TweenService | плавное изменение свойств; движения лежат внутри, можно раскладывать по папкам | да |
| DataStoreService | сохранения, которые остаются после выхода из игры (в Explorer не показан) | только из Script |
| PathfindingService | поиск дороги в обход стен (в Explorer не показан) | да |

`game:GetService("Lighting")` возвращает LightningService, `game:GetService("StarterGui")` — GuiService.

## Где запускаются скрипты

| Класс | Где запускается |
|---|---|
| Script | внутри Workspace и ServerScriptService (и в `Tool`, лежащем в Backpack), на сервере |
| LocalScript | внутри LocalScriptService, игрока (`PlayerScripts`, `PlayerGui`, `Backpack`) и его персонажа, на клиенте |
| ModuleScript | не запускается сам; `require(путь)` выполняет его на стороне вызвавшего |

Скрипты в StarterPlayer, GuiService и StarterPack — шаблоны: они работают только в копиях у игрока.

### PlayerScripts

Всё, что лежит в `StarterPlayer` (кроме моделей, например `StarterCharacter`), при входе игрока копируется в
`Player.PlayerScripts`. Это место для управления, камеры и анимаций. Папки и `ModuleScript` копируются тоже:
`require(script.Parent.Config)` находит соседа в копии. Копии есть только у самого игрока, сервер их не видит.

Скрипт запускается один раз и живёт до выхода игрока, а персонаж может смениться, поэтому берут его так:

```lua
local player = game:GetService("Players").LocalPlayer

local function setup(character)
    local humanoid = character:WaitForChild("Humanoid")
    -- всё, что касается этого персонажа
end

player.CharacterAdded:Connect(setup)
if player.Character then setup(player.Character) end
```

## Клиент и сервер

Во время игры существуют две копии мира. Изменения сервера повторяются у клиента, изменения клиента сервер не видит.
Игрок видит клиентскую копию. В редакторе копию можно переключить: «Клиент / Сервер» над деревом или меню «Вид».
Дерево, Properties и вид сцены показывают выбранную сторону.
У сервера и клиента разные `_G`, `shared` и кэш `require`. После «Стоп» сцена возвращается в исходное состояние.

### Несколько игроков

В Team Test к игре подключаются другие люди (см. `GUIDE.md`). Скрипты для этого пишутся так же, как в Roblox:

```lua
-- Script в ServerScriptService
local Players = game:GetService("Players")
local remote = game.EventService.Hello              -- RemoteEvent

Players.PlayerAdded:Connect(function(player)
    print(player.Name, player.UserId)
    remote:FireClient(player, "Привет, " .. player.Name)  -- только ему
    remote:FireAllClients(player.Name .. " в игре")       -- всем
end)
remote.OnServerEvent:Connect(function(player, ...) end)  -- player - кто отправил
```

- `game.Players:GetPlayers()` возвращает всех, `game.Players.LocalPlayer` в `LocalScript` — игрока за этим компьютером.
- `UserId`: у хозяина 1, у окон на том же компьютере 2, 3, 4, у друзей — число, постоянное для их имени.
- Объекты, которые создал `LocalScript`, существуют только у него. На сервер вместо них приходит `nil`.
- `PlayerGui` каждого игрока видят только он сам и сервер. `ServerStorage` и `ServerScriptService` гостям не пересылаются.
- Игроки появляются на разных `SpawnLocation` по очереди, а если она одна — рядом друг с другом.
- Своего персонажа двигает компьютер игрока. Сервер может его переставить (`CFrame`, `PivotTo`), толкнуть
  (`AssemblyLinearVelocity`), посадить, ранить; команда дойдёт с задержкой сети.
- `GetPropertyChangedSignal` у клиента срабатывает на изменения сервера, кроме положения деталей.
- Проверяйте на сервере всё, что прислал клиент: его скрипт может прислать что угодно.

## Работа в редакторе

- Создать: меню «Создать», кнопка «+» в строке дерева или правая кнопка мыши. Открывается список с поиском
  (Search object); Enter вставляет первое найденное.
- Открыть скрипт: двойной клик. Переименовать: F2.
- «Проверить синтаксис» находит ошибки без запуска. Ctrl+S сохраняет проект.
- Окно Properties (на английском, имена свойств как в скриптах): щёлкните по значению и введите новое
  (применяется по Enter, Tab или щелчку вне поля), сверху поиск по названию свойства.
- `print` и `warn` пишут в Console с пометкой `(server)` или `(client)`.
- Во время игры текст скриптов доступен только для чтения.

## Правки во время игры

Пока игра запущена, свойства деталей, `Value` объектов-значений, атрибуты, интерфейс и остальные объекты
можно менять в Properties, двигать гизмо, переименовывать, переносить, добавлять и удалять в дереве.
Вверху Properties выберите, от чьего имени менять: **«Меняю как: Клиент / Сервер»**. Тот же выбор переключает,
какую копию мира вы смотрите.

- **Сервер:** изменение повторяется у клиента, как если бы его сделал Script.
- **Клиент:** изменение видно только клиенту, как от LocalScript. Свой персонаж — исключение: клиент им
  управляет, поэтому его положение передаётся серверу.
- Если у объекта на двух сторонах разные значения, Properties перечисляет различия. Там же есть пометка,
  когда объект существует только на сервере или только у клиента.
- Скрипты получают такие правки как обычные: приходят `Changed`, `AttributeChanged`, `ChildAdded`.

После «Стоп» все правки пропадают вместе с остальными изменениями игры. Отмены (Ctrl+Z) во время игры нет;
группировка, разгруппировка, сварка и импорт ассетов тоже отключены.

## API

**Дерево:** `Name`, `ClassName`, `Parent`, `GetChildren`, `GetDescendants`, `FindFirstChild`, `FindFirstDescendant`,
`FindFirstChildOfClass`, `FindFirstChildWhichIsA`, `FindFirstAncestor`, `FindFirstAncestorOfClass`,
`FindFirstAncestorWhichIsA`, `WaitForChild`, `IsA`, `IsDescendantOf`, `IsAncestorOf`, `GetFullName`, `Destroy`,
`ClearAllChildren`, `Clone`, `Instance.new`, а также доступ к детям по имени (`workspace.Car.Body`).

**Part / Mesh:** `Position`, `Orientation`, `CFrame`, `Size`, `Color`, `Anchored`, `Mass`, `Friction`, `Elasticity`,
`Locked`, `MouseLocked` (не выбрать мышью в редакторе), `Shape`, `Material`, `CastShadow`, `CollisionFidelity`, `Transparency` (0..1), `CanCollide`, `AssemblyLinearVelocity`, `AssemblyAngularVelocity`, `ApplyImpulse`, `GetPivot`, `PivotTo`, `Touched`.
Присвоение `CFrame` двигает всю сварную сборку, `Position` и `Orientation` — только эту деталь.

**Другие объекты:** Model (`PrimaryPart`, `WorldPivot`, `MoveTo`, `PivotTo`), WeldConstraint (`Part0`, `Part1`,
`Enabled`), скрипты (`Enabled`, `Disabled`), SurfaceAppearance (`Color`, `Roughness`, `Metalness`, `NormalStrength`, карты,
`UVOffset` и `UVScale` — `Vector2`).

**LightningService:** `Ambient`, `Brightness`, `SunDirection`, `SkyColor`, `ExposureCompensation`, `Contrast`,
`Saturation`, `TintColor`, `SunColor`, `HorizonColor`, `FogDensity`, `GlobalShadows`, `ShadowSoftness`,
`AmbientOcclusion`, `Clouds`, `ClockTime`.

**События дерева:** `ChildAdded`, `ChildRemoved`, `DescendantAdded`, `DescendantRemoving`, `Destroying`.
Подключение: `:Connect`, `:Once`, `:Wait`, у соединения `:Disconnect`.

**Изменения свойств:** `Changed(имяСвойства)` и `GetPropertyChangedSignal("Имя")` есть у любого объекта. Они
срабатывают, когда свойство меняет **скрипт** или `TweenService` и новое значение отличается от прежнего.
Движение от физики и анимаций событий не вызывает. У объектов-значений `Changed` передаёт само значение.

```lua
part:GetPropertyChangedSignal("Transparency"):Connect(function()
    print("теперь", part.Transparency)
end)
```

**Атрибуты** есть у любого объекта: `SetAttribute(имя, значение)`, `GetAttribute(имя)`, `GetAttributes()`,
`GetAttributeChangedSignal(имя)`, событие `AttributeChanged(имя)`. Подробности — в разделе «Атрибуты».

**Прочее:** `task.wait/spawn/defer/delay/cancel`, `wait`, `spawn`, `delay`, `require`, `typeof`, `Vector3`, `Color3`,
`CFrame`, `Enum.PartType`, `RunService:IsServer/IsClient/IsStudio/Heartbeat`, `Players.LocalPlayer`, `Players.PlayerAdded`.

**Сборка:** `game.Version` — версия вида `"1.0.0"`, `game.BuildChannel` — `"Development"`, `"Alpha"`, `"Beta"` или
`"Release"`. `RunService:IsStudio()` — `true` при запуске в редакторе, `false` в собранной игре.

Скрипт, который выполняется дольше 5 секунд без `task.wait`, прерывается.

## Персонаж

Встроенного персонажа в движке нет. Персонажа вы делаете сами:

- **Автоматически.** Положите в `StarterPlayer` модель с именем `StarterCharacter` и включите там
  `CharacterAutoLoads`. В ней нужна деталь `HumanoidRootPart` (или задан `PrimaryPart`), остальные детали
  приварены к ней, всё с физикой и без `Anchored`; для ходьбы по WASD добавьте `Humanoid`. При появлении
  игрока модель копируется в Workspace под его именем. `LoadCharacter()` копирует её заново.
- **Скриптом.** Назначьте `Player.Character` сами (см. «Свой игрок» ниже).

Он появляется на первом `SpawnLocation` (меню «Создать»), а без него — на верхней поверхности в центре мира.

Управление: WASD или стрелки (относительно камеры), пробел — прыжок, правая кнопка мыши — вращать камеру,
колесо — приблизить или отдалить; в самом близком положении вид от первого лица. На ступени до 0.35
персонаж поднимается сам. Упавший ниже Y = -100 появляется заново.

| Объект | Свойства, методы, события |
|---|---|
| Humanoid | `WalkSpeed` (6), `JumpPower` (5), `JumpSpeed` (1: во сколько раз быстрее прыжок и падение при той же высоте, 0.2–5), `AutoRotate`, `Jump`, `MoveDirection` и `RootPart` (только чтение), `Move(направление, относительноКамеры)`, `MoveTo(точка)`, `MoveToFinished(дошёл)` |
| Player | `Character`, `StarterCharacter`, `CharacterAdded(персонаж)`, `LoadCharacter()` (только сервер) |
| Players | `CharacterAutoLoads`, `GetPlayerFromCharacter(модель)` |
| StarterPlayer | `CharacterWalkSpeed`, `CharacterJumpPower`, `CharacterJumpSpeed`, `CameraMinZoomDistance` (0.5), `CameraMaxZoomDistance` (40), `CharacterAutoLoads`, `CharacterControls`, `CameraControls` |

Единицы — примерно метры, поэтому скорости меньше, чем в Roblox (6 и 5 вместо 16 и 50).
`MoveTo` сдаётся через 8 секунд: `MoveToFinished` приходит с `false`.

### Встроенное управление и камера: выключить или переписать

Как только у игрока появился `Player.Character`, движок сам даёт ему ходьбу и прыжок (если в модели есть `Humanoid`
и `HumanoidRootPart`) и ставит за ним камеру. Это включено двумя галочками в `StarterPlayer`:

| Свойство | Что даёт |
|---|---|
| `CharacterControls` | WASD, стрелки, пробел, геймпад: ходьба, прыжок, руль машины |
| `CameraControls` | камера за персонажем: правая кнопка вращает, колесо приближает |

**Выключить.** Снимите галочку. Во время игры то же делает скрипт, например в заставке или меню:

```lua
local StarterPlayer = game:GetService("StarterPlayer")
StarterPlayer.CharacterControls = false      -- из LocalScript: только у этого игрока
task.wait(3)
StarterPlayer.CharacterControls = true
```

**Прочитать и поменять.** В свойствах `StarterPlayer` нажмите **Edit as a script: ControlScript** (или `CameraScript`).
В `LocalScriptService` появится обычный `LocalScript`, который делает то же, что и встроенное, а галочка снимется сама.
Клавиши, скорость поворота и высота камеры записаны в начале скрипта. Чтобы вернуть встроенное, удалите скрипт
и поставьте галочку обратно. Если работают оба сразу, в свойствах появится предупреждение.

Без `CameraControls` камеру не двигает никто, кроме ваших скриптов, даже если персонажа нет.
`part.LocalTransparencyModifier` (от 0 до 1, только из `LocalScript`) прячет деталь лишь у этого игрока: так `CameraScript`
убирает своё тело в виде от первого лица.

### Кем игрок возродится: Player.StarterCharacter

У каждого игрока есть свойство-ссылка `StarterCharacter`: модель, копией которой он появляется после смерти, при
падении за край мира и по `LoadCharacter()`. Задаёт его серверный `Script` (или вы в Properties игрока во время игры).

| `Player.StarterCharacter` | `StarterCharacter` в `StarterPlayer` | Кто появится после смерти |
|---|---|---|
| задана | есть или нет | модель игрока |
| пусто | есть, `CharacterAutoLoads` включён | общая модель из `StarterPlayer` |
| пусто | нет | никто |

```lua
local Players = game:GetService("Players")
local characters = game:GetService("ReplicatedStorage"):WaitForChild("Characters")

Players.PlayerAdded:Connect(function(player)
    player.StarterCharacter = characters.Cat
    player:LoadCharacter()                      -- первое появление; дальше после смерти само
end)
```

Модель хранится в объекте `ObjectValue`? Тогда `player.StarterCharacter = value.Value`. Время до появления — `RespawnTime`.
В модели нужен `HumanoidRootPart` (или `PrimaryPart`). Игрок появляется на `SpawnLocation`, а `WalkSpeed` и `JumpPower`
берутся из `Humanoid` самой модели, а не из `StarterPlayer`.

### Здоровье, смерть и возрождение

| | |
|---|---|
| `Humanoid.Health`, `MaxHealth` | здоровье и его предел (100) |
| `Humanoid.HealthRegen` | сколько процентов `MaxHealth` восстанавливается за секунду (1) |
| `Humanoid:TakeDamage(число)` | отнять здоровье |
| `Humanoid.HealthChanged(здоровье)`, `Humanoid.Died` | события |
| `Players.RespawnTime` (есть и в `StarterPlayer`) | через сколько секунд после смерти персонаж появится снова |

Своей полоски здоровья движок не рисует: готовая есть в редакторе интерфейса → **Готовое**.
Здоровье меняйте в `Script` (на сервере). Шип, который ранит (`Script` внутри детали):

```lua
script.Parent.Touched:Connect(function(other)
    local humanoid = other.Parent:FindFirstChildOfClass("Humanoid")
    if humanoid then humanoid:TakeDamage(25) end
end)
```

NPC — это любая модель с деталью `HumanoidRootPart` и объектом `Humanoid`; остальные детали приварите
к `HumanoidRootPart` через WeldConstraint и не закрепляйте (`Anchored = false`).

Касание стены (Script внутри детали), которое ускоряет игрока:

```lua
local Players = game:GetService("Players")

script.Parent.Touched:Connect(function(other)
    local model = other.Parent
    if Players:GetPlayerFromCharacter(model) then
        model.Humanoid.WalkSpeed = 12
    end
end)
```

### Движущиеся платформы и лифты

Персонаж едет вместе с тем, на чём стоит: вверх, вниз, вбок и по кругу. Ничего настраивать не нужно — подойдёт
закреплённая деталь, которую двигает `TweenService`, скрипт или анимация, и незакреплённая с объектами движения.
Прыгать на едущей платформе можно как на земле: пока она под персонажем, он и в воздухе движется вместе с ней,
даже если его скоростью управляет `BodyVelocity`. Перепрыгнув за край, персонаж сохраняет инерцию платформы
(кроме осей, которыми управляет объект движения).

* **Вверх:** прыжок самую малость выше обычного.
* **Вниз:** персонаж просто стоит на платформе; прыгать можно как на земле.

Скорость лифта не подбрасывает прыгающего персонажа и не вжимает его в пол.

Если платформу телепортировали далеко (больше 3 стадов за кадр), персонаж остаётся на месте.

Плавное движение выглядит лучше всего, когда положение меняется каждый кадр (`TweenService` или
`RunService.Heartbeat`), а не рывками через `wait(0.1)`.

### Что делает персонаж: GetState и StateChanged

`Humanoid:GetState()` и событие `Humanoid.StateChanged(было, стало)` дают `Enum.HumanoidStateType`:
`Running` (на опоре, в том числе стоя), `Jumping` (летит вверх), `Freefall` (падает),
`Landed` (только что приземлился). Так включают анимацию падения:

```lua
local humanoid = character:WaitForChild("Humanoid")
local fall = humanoid.Animator:LoadAnimation(humanoid.Animator:WaitForChild("Fall"))   -- своя анимация "Fall"

humanoid.StateChanged:Connect(function(old, new)
    if new == Enum.HumanoidStateType.Freefall then
        fall:Play()
    elseif new == Enum.HumanoidStateType.Landed then
        fall:Stop()
    end
end)
```

## Объекты-значения

`IntValue`, `NumberValue`, `BoolValue`, `StringValue`, `ObjectValue` — свойство `Value` и событие `Changed(новое)`.
`Changed` приходит только когда значение действительно изменилось. `IntValue` округляет дробные числа.
`ObjectValue` хранит ссылку на объект (или `nil`); если объект удалён, значение очищается.
Все они подходят под `IsA("ValueBase")`.

```lua
local coins = Instance.new("IntValue")
coins.Name = "Coins"
coins.Parent = game:GetService("ReplicatedStorage")
coins.Changed:Connect(function(value) print("монет:", value) end)
coins.Value += 10
```

## Атрибуты

Свои значения прямо на объекте, без отдельных объектов-значений. Типы: `bool`, число, строка, `Vector3`,
`Color3`, `UDim2` и ссылка на объект (`ObjectValue`; в Roblox такого типа нет). Имя — буквы, цифры и `_`, до 100 символов, не начинается с `RBX`.
`SetAttribute(имя, nil)` удаляет атрибут. Атрибуты сохраняются в проекте и повторяются с сервера у клиента.

В редакторе они в разделе «Attributes» окна Properties, кнопка «+ Add attribute». Объект для атрибута типа
`ObjectValue` выбирается кнопкой и щелчком по нему в Explorer или в сцене, либо перетаскиванием из Explorer.

```lua
player:SetAttribute("Character", model)
local model = player:GetAttribute("Character")   -- nil, если объекта нет
```

Ссылка ведёт себя как `ObjectValue.Value`: сохраняется в проекте, у копии вместе с целью указывает на копию цели.

```lua
local part = script.Parent
part:SetAttribute("Health", 100)
part:GetAttributeChangedSignal("Health"):Connect(function()
    print("здоровье:", part:GetAttribute("Health"))
end)
```

## Камера: workspace.CurrentCamera

Объект `Camera` всегда есть в Workspace: его нельзя создать, удалить, переименовать или переместить.
Свойства: `CFrame`, `Position`, `Orientation`, `FieldOfView` (по умолчанию 70), `CameraType`
(`Enum.CameraType.Custom` или `Scriptable`). Камера у клиента своя: управлять тем, что видит игрок,
нужно из LocalScript, изменения сервера на неё не влияют.

```lua
local camera = workspace.CurrentCamera
camera.CameraType = Enum.CameraType.Scriptable
camera.CFrame = CFrame.new(0, 10, 20) * CFrame.Angles(math.rad(-25), 0, 0)
```

## Клавиатура и мышь: UserInputService

Работает только на клиенте (LocalScript). Серверу о нажатии сообщают через RemoteEvent.

| Что | Описание |
|---|---|
| `InputBegan(input, gameProcessed)` | нажата клавиша или кнопка мыши |
| `InputEnded(input, gameProcessed)` | отпущена |
| `InputChanged(input, gameProcessed)` | движение мыши или колесо |
| `IsKeyDown(Enum.KeyCode.W)` | удерживается ли клавиша |
| `IsMouseButtonPressed(Enum.UserInputType.MouseButton1)` | удерживается ли кнопка мыши |
| `GetMouseLocation()` | курсор: `Vector3(x, y, 0)` в координатах интерфейса игры (как `Position` у Frame) |
| `GetMouseDelta()` | движение мыши за кадр; нужно, когда курсор захвачен |
| `MouseBehavior` | `Enum.MouseBehavior.Default`, `LockCenter` (курсор спрятан в центре) или `LockCurrentPosition` |
| `MouseIconEnabled` | виден ли курсор |

Поля `input`:

- `KeyCode`: `Enum.KeyCode.W`, `One`, `Space`, `LeftShift`, `F`...; для мыши `Unknown`.
  Имена как в Roblox, плюс `World0`..`World95`.
- `UserInputType` (или короче `InputType`): `Keyboard`, `MouseButton1` (левая), `MouseButton2` (правая),
  `MouseButton3`, `MouseMovement`, `MouseWheel`.
- `UserInputState`: `Begin`, `Change`, `End`.
- `Position`: курсор (`X`, `Y`); у колеса `Position.Z` равно 1 (от себя) или -1.
- `Delta`: смещение мыши.

`Enum.InputType` — то же самое, что `Enum.UserInputType`. В Roblox есть только длинные имена
(`Enum.UserInputType`, `input.UserInputType`): для переноса скриптов пишите их.

Значения для касаний и датчиков (`Touch`, `Gyro`, `Cancel`...) в Enum есть, чтобы скрипты не падали, но событий
от них движок не присылает. Геймпад работает, см. ниже.

`gameProcessed` равно `true`, если ввод забрал интерфейс (в редакторе: панель или поле ввода).
Клавиши называются по их месту на клавиатуре, поэтому русская раскладка не мешает.
Пока есть персонаж, WASD, стрелки и пробел двигают его (выключается в `StarterPlayer.CharacterControls`); без персонажа WASD (и Q/E с правой кнопкой мыши)
занимает свободная камера. В плеере Esc закрывает игру. Скрипт эти клавиши получает в любом случае.

LocalScript в LocalScriptService:

```lua
local input = game:GetService("UserInputService")

input.InputBegan:Connect(function(key, gameProcessed)
    if gameProcessed then return end
    if key.KeyCode == Enum.KeyCode.F then
        game:GetService("Lighting").SkyColor = Color3.new(0.9, 0.5, 0.2)
    end
end)
```

### Геймпад

Работает первый подключённый геймпад (Xbox и другие, которые знает GLFW). Без всяких скриптов:

| Кнопка | Действие |
|---|---|
| левый стик | ходьба; отклонён наполовину — шаг вдвое медленнее. В машине — газ и руль |
| правый стик | камера; нажать на него — ближе или дальше |
| `A` | прыжок, встать с сиденья |
| `L1` / `R1` | предыдущий / следующий предмет |
| `R2` | действие предмета (`Activated`); в машине — газ, `L2` — назад |

События приходят в те же `InputBegan`, `InputChanged`, `InputEnded` с `UserInputType = Gamepad1`. `KeyCode`: `ButtonA`,
`ButtonB`, `ButtonX`, `ButtonY`, `ButtonL1`..`ButtonL3`, `ButtonR1`..`ButtonR3`, `ButtonStart`, `ButtonSelect`,
`DPadUp`..`DPadRight`, `Thumbstick1` (левый стик), `Thumbstick2` (правый). У стиков положение в `Position.X` и
`Position.Y` (от -1 до 1, вверх — плюс), у курков нажатие в `Position.Z` (от 0 до 1).

| Что | Описание |
|---|---|
| `GamepadEnabled` | подключён ли геймпад |
| `GetConnectedGamepads()` | список: `{}` или `{Enum.UserInputType.Gamepad1}` |
| `IsGamepadButtonDown(Enum.UserInputType.Gamepad1, Enum.KeyCode.ButtonX)` | нажата ли кнопка |
| `GetGamepadState(Enum.UserInputType.Gamepad1)` | всё сразу: список с `KeyCode`, `Position`, `UserInputState` |
| `GamepadConnected`, `GamepadDisconnected` | подключили, отключили |

Вибрации и выбора кнопок интерфейса с геймпада нет.

## Мышь в мире: Mouse

```lua
local player = game.Players.LocalPlayer
local mouse = player:GetMouse()

mouse.Button1Down:Connect(function()
    if mouse.Target then                         -- деталь под курсором или nil (небо)
        print(mouse.Target.Name, mouse.Hit.Position)
    end
end)
```

| Что | Описание |
|---|---|
| `Hit` | `CFrame` точки, куда указывает курсор; смотрит по лучу. В небе — точка в 1000 единиц |
| `Target`, `TargetSurface` | деталь под курсором и её грань (`Enum.NormalId`) |
| `TargetFilter` | объект, который луч не замечает (со всем содержимым); свой персонаж не мешает и так |
| `UnitRay`, `Origin` | луч из камеры через курсор |
| `X`, `Y`, `ViewSizeX`, `ViewSizeY` | место курсора и размер экрана в координатах интерфейса |
| `Button1Down`, `Button1Up`, `Button2Down`, `Button2Up`, `Move`, `WheelForward`, `WheelBackward` | события |

Мышь есть только на клиенте. Сервер должен проверять то, что клиент ему прислал.

У камеры есть перевод между экраном и миром: `ViewportSize`, `ViewportPointToRay(x, y)`,
`WorldToViewportPoint(точка)` — возвращает `Vector3(x, y, расстояние)` и видна ли точка. `ScreenPointToRay` и
`WorldToScreenPoint` делают то же самое.

### Захват курсора и вид от первого лица

`StarterPlayer.CameraMode` или `player.CameraMode = Enum.CameraMode.LockFirstPerson` включает вид от первого лица
вместе с захватом курсора. Для своей камеры — только захват:

```lua
local UIS = game:GetService("UserInputService")
UIS.MouseBehavior = Enum.MouseBehavior.LockCenter
game:GetService("RunService").Heartbeat:Connect(function()
    local move = UIS:GetMouseDelta()             -- поворачивайте камеру на move.X, move.Y
end)
```

Курсор освобождается, пока видна кнопка интерфейса со свойством `Modal` или набирается текст в `TextBox`.
Пока курсор захвачен, `Mouse.Hit` указывает в центр экрана — туда и целится игрок.

## Сохранения: DataStoreService

Прогресс остаётся после выхода из игры. Работает только в серверных скриптах.

```lua
local coins = game:GetService("DataStoreService"):GetDataStore("Coins")

game.Players.PlayerAdded:Connect(function(player)
    player:SetAttribute("Coins", coins:GetAsync(player.Name) or 0)
end)

game.Players.PlayerRemoving:Connect(function(player)
    coins:SetAsync(player.Name, player:GetAttribute("Coins"))
end)
```

| Метод | Что делает |
|---|---|
| `GetAsync(key)` | прочитать, `nil` — ещё не сохраняли |
| `SetAsync(key, value)` | записать |
| `UpdateAsync(key, function(old) return new end)` | изменить то, что лежит; вернуть `nil` — оставить как было |
| `IncrementAsync(key, delta)` | прибавить к целому числу (без `delta` — единицу), вернёт новое |
| `RemoveAsync(key)` | удалить, вернёт то, что лежало |

Хранятся числа, строки, `true` / `false` и таблицы из них. Объекты и `Vector3` не сохраняются: запишите координаты
числами. При выходе из игры срабатывает `PlayerRemoving`, а потом функции `game:BindToClose(function() ... end)`; на
них даётся до 30 секунд игрового времени.

Где лежит: у собранной игры — `%LOCALAPPDATA%\<название игры>\Saves\datastores.json`, при проверке в редакторе —
`Saves` рядом с проектом. Это разные сохранения, и в сборку игры ваши не попадают. Рядом лежит прежняя копия `.bak`: если
файл испортится, возьмётся она. Файл обычный, и игрок может его изменить.

## Обход стен: PathfindingService

```lua
local path = game:GetService("PathfindingService"):CreatePath({AgentCanJump = true})
local humanoid = workspace.Npc.Humanoid

path:ComputeAsync(workspace.Npc.HumanoidRootPart.Position, workspace.Goal.Position)
if path.Status == Enum.PathStatus.Success then
    for _, point in path:GetWaypoints() do
        if point.Action == Enum.PathWaypointAction.Jump then humanoid.Jump = true end
        humanoid:MoveTo(point.Position)
        humanoid.MoveToFinished:Wait()
    end
end
```

`CreatePath` принимает таблицу, всё в ней необязательно:

| Поле | Описание |
|---|---|
| `AgentRadius`, `AgentHeight` | размеры того, кто идёт: в узкий проход широкий не пойдёт |
| `AgentCanJump` | можно ли прыгать на ящики и через ямы |
| `WaypointSpacing` | расстояние между точками; `math.huge` — только повороты |
| `Costs` | цена материалов: `{Grass = 5, Sand = math.huge}` — траву обходить, если недалеко, по песку не ходить |

`ComputeAsync` ждёт ответа, игра при этом не замирает. Нет дороги — `Status` равен `NoPath`, точек нет. Событие
`path.Blocked(index)` приходит, когда готовую дорогу перегородили: пора искать заново. Путь ищется по деталям с
`CanCollide`; закрытая дверь — стена, другие персонажи — нет.

## Примеры

Script внутри детали — покрасить её, когда что-то коснётся:

```lua
local part = script.Parent
part.Touched:Connect(function(other)
    part.Color = Color3.new(1, 0, 0)
    print("касание:", other.Name)
end)
```

Ивент клиент → сервер. В EventService создайте RemoteEvent с именем `Paint`.

LocalScript в LocalScriptService:

```lua
local paint = game:GetService("EventService"):WaitForChild("Paint")
task.wait(1)
paint:FireServer(Color3.new(0, 1, 0))
```

Script в ServerScriptService:

```lua
local paint = game:GetService("EventService").Paint
paint.OnServerEvent:Connect(function(player, color)
    for _, object in workspace:GetDescendants() do
        if object:IsA("BasePart") then
            object.Color = color
        end
    end
end)
```

ModuleScript `Config` в ReplicatedStorage:

```lua
local Config = {}
Config.Speed = 16
return Config
```

```lua
local Config = require(game:GetService("ReplicatedStorage").Config)
print(Config.Speed)
```

## Объекты движения

Кладутся внутрь детали (меню «Создать», кнопка «+» в обозревателе или `Instance.new`) и действуют на неё
вместе со всем, что с ней сварено. Работают только во время игры; у детали должна быть физика и не должно
быть `Anchored`.

| Объект | Что делает | Свойства |
|---|---|---|
| `BodyVelocity` | держит заданную скорость | `Velocity`, `MaxForce` |
| `BodyPosition` | тянет в точку, как пружина | `Position`, `MaxForce`, `P`, `D` |
| `BodyGyro` | поворачивает и держит поворот | `CFrame`, `MaxTorque`, `P`, `D` |
| `BodyAngularVelocity` | крутит | `AngularVelocity` (радианы в секунду), `MaxTorque` |
| `BodyForce` | толкает постоянной силой | `Force` |

У объектов `Body...` `MaxForce` и `MaxTorque` задаются по мировым осям: 0 по оси значит «эту ось не трогать». Например,
`MaxForce = Vector3.new(4000, 0, 4000)` двигает по земле и не мешает падать и прыгать.
Невесомость - это `BodyForce` с силой `9.81 * масса всей сборки` вверх.

Внутри персонажа с `Humanoid` объект забирает у Humanoid свою ось: `BodyVelocity` с силой по Y
даёт полёт, `BodyGyro` и `BodyAngularVelocity` поворачивают его только вокруг вертикали.

## Bone

`Bone` — кость скелета `Mesh` (создаётся при импорте FBX со скелетом или вручную). Свойства те же, что у
`Attachment`: `Position`, `Orientation`, `CFrame` относительно родителя (меша или другой кости) и
`WorldPosition`, `WorldOrientation`, `WorldCFrame` в мире. Вершины следуют за костями автоматически; кости
двигаются анимацией (дорожка с именем кости) или скриптом:

```lua
local bone = mesh:FindFirstChild("Spine", true)
bone.Orientation = Vector3.new(0, 0, 30)   -- меш согнётся в этом месте
```

## Attachment и объекты движения с ним

`Attachment` — точка с поворотом на детали. Свойства `Position`, `Orientation`, `CFrame` заданы относительно
детали, `WorldPosition`, `WorldOrientation`, `WorldCFrame` — в мире. У выбранного Attachment в окне сцены
видны его оси.

`Attachment` внутри `Bone` задан относительно кости и едет за ней в анимации: `WorldPosition`, `WorldOrientation` и
`WorldCFrame` учитывают позу и на сервере, и в LocalScript. Предмет в руке или клешне:

```lua
local point = workspace.Crab.Body:FindFirstChild("ClawRight", true)
item.Anchored = true
game:GetService("RunService").Heartbeat:Connect(function()
    item.CFrame = point.WorldCFrame
end)
```

`AlignPosition` и другие объекты движения тоже учитывают позу. Соединения из раздела Joints (петли, верёвки, пружины)
считают кость стоящей в обычном положении. `WorldCFrame` самой `Bone` — тоже обычное положение, без анимации.

Объекты движения нового вида действуют на деталь, на которой лежит `Attachment0`, и работают, только пока
они в Workspace. Их вставляют из категории «Крепления и силы»; `Attachment0` и `Attachment1` назначаются в
Properties или щелчком по Attachment (или по детали, у которой он есть) в дереве.

| Объект | Что делает | Свойства |
|---|---|---|
| `LinearVelocity` | держит скорость | `VectorVelocity`, `MaxForce`, `RelativeTo` |
| `AngularVelocity` | крутит | `AngularVelocity` (радианы в секунду), `MaxTorque`, `RelativeTo` |
| `VectorForce` | постоянная сила | `Force`, `RelativeTo` (по умолчанию `Attachment0`), `ApplyAtCenterOfMass` |
| `AlignPosition` | подтягивает точку к цели | `Attachment1` или `Position`, `Mode`, `MaxForce`, `Responsiveness` |
| `AlignOrientation` | поворачивает к цели | `Attachment1` или `CFrame`, `Mode`, `MaxTorque`, `Responsiveness` |

У всех есть `Attachment0` и `Enabled`. `MaxForce` и `MaxTorque` здесь — одно число (по умолчанию 10000),
`Responsiveness` по умолчанию 10. `Mode`: `TwoAttachment` (по умолчанию, цель — `Attachment1`) или
`OneAttachment` (цель — `Position` или `CFrame`). `RelativeTo`: `Enum.ActuatorRelativeTo.World` или
`Attachment0`.

```lua
local part = script.Parent
local attachment = Instance.new("Attachment")
attachment.Parent = part

local align = Instance.new("AlignPosition")
align.Mode = Enum.PositionAlignmentMode.OneAttachment
align.Attachment0 = attachment
align.Position = Vector3.new(0, 6, 0)   -- деталь зависнет здесь
align.Parent = part
```

## Соединения: петли, верёвки, пружины

`HingeConstraint`, `PrismaticConstraint`, `BallSocketConstraint`, `RopeConstraint`, `RodConstraint`, `SpringConstraint`.
У всех есть `Attachment0`, `Attachment1` и `Enabled`. Что они делают — в [GUIDE.md](GUIDE.md).

Дверь, которая открывается по щелчку (`Script` внутри детали `Door`, в ней же `ClickDetector`):

```lua
local door = script.Parent
local hinge = workspace.Frame.HingeConstraint
hinge.ActuatorType = Enum.ActuatorType.Servo
hinge.AngularSpeed = 3                 -- радианы в секунду
hinge.ServoMaxTorque = 100000
hinge.TargetAngle = 0

door.ClickDetector.MouseClick:Connect(function()
    hinge.TargetAngle = if hinge.TargetAngle == 0 then 90 else 0
end)
```

Верёвка из скрипта:

```lua
local function point(part, position)
    local a = Instance.new("Attachment")
    a.Position = position
    a.Parent = part
    return a
end

local rope = Instance.new("RopeConstraint")
rope.Attachment0 = point(workspace.Hook, Vector3.new(0, -0.5, 0))
rope.Attachment1 = point(workspace.Box, Vector3.new(0, 0.5, 0))
rope.Length = 6
rope.Parent = workspace.Hook
```

Только для чтения: `CurrentAngle` (петля), `CurrentPosition` (ползун), `CurrentDistance` (верёвка, стержень),
`CurrentLength` (пружина). Скорость мотора: `AngularVelocity` у петли, `Velocity` у ползуна; цель серво —
`TargetAngle` и `TargetPosition`.

## Лучи, следы и картинки: Beam, Trail, Decal

```lua
local beam = Instance.new("Beam")          -- лазер между двумя Attachment
beam.Attachment0, beam.Attachment1 = a0, a1
beam.Color, beam.ColorEnd = Color3.new(1, 0, 0), Color3.new(1, 0, 0)
beam.Width0, beam.Width1 = 0.2, 0.2
beam.LightEmission = 1
beam.Parent = workspace

sword.Trail.Enabled = true                 -- след только во время удара
task.wait(0.4)
sword.Trail.Enabled = false
```

Отличие от Roblox: вместо последовательностей цвета и прозрачности — два значения, начало и конец (`Color` и
`ColorEnd`, `Transparency` и `TransparencyEnd`). У `Decal` свойства `Texture`, `Face`, `Color3`, `Transparency`.

## Сиденья и машины: Seat и VehicleSeat

`Seat` — деталь, на которую садятся. Персонаж садится сам, когда касается свободного сиденья, и встаёт прыжком. После
этого две секунды касание его не сажает. Сидящий едет вместе с сиденьем, ни с чем не сталкивается и ничего не весит.

| Что | Описание |
|---|---|
| `Occupant` | `Humanoid`, который сидит, или `nil` |
| `Disabled` | никто не может сесть |
| `Sit(humanoid)` | посадить: из Script любого, из LocalScript — своего |
| `Humanoid.Sit`, `Humanoid.SeatPart` | сидит ли и на чём; `Sit = false` или `Jump = true` — встать |
| `Humanoid.Seated(active, seat)` | сел или встал. Состояние — `Enum.HumanoidStateType.Seated` |

`VehicleSeat` — ещё и руль. `W A S D`, стрелки и геймпад водителя становятся `Throttle` и `Steer` (-1, 0, 1) и
`ThrottleFloat`, `SteerFloat` (любые от -1 до 1). Когда за рулём не игрок, их можно задавать скриптом.

С `AutoDrive` (включено) сиденье само крутит `HingeConstraint` в своей `Model`:

- `Motor` с осью вбок — колесо: крутится до скорости `MaxSpeed` (единиц в секунду) с силой `Torque`;
- `Servo` с вертикальной осью, на котором держится колесо, — поворот на `SteerAngle` градусов;
- нет таких `Servo` — машина поворачивает разной скоростью колёс слева и справа, `TurnSpeed` радиан в секунду.

Двери и прочие петли не трогаются. Перёд машины — перёд сиденья (сторона `Front`). Скорость и угол этих петель
сиденье меняет каждый кадр; чтобы управлять ими самому, выключите `AutoDrive` и читайте `ThrottleFloat`:

```lua
local seat = workspace.Boat.VehicleSeat
seat.AutoDrive = false
seat:GetPropertyChangedSignal("ThrottleFloat"):Connect(function()
    workspace.Boat.Engine.LinearVelocity.VectorVelocity = seat.CFrame.LookVector * seat.ThrottleFloat * 20
end)
seat:GetPropertyChangedSignal("Occupant"):Connect(function()
    print(seat.Occupant and "поехали" or "вышел")
end)
```

## Предметы (Tool)

`Tool` в `StarterPack` копируется в `Player.Backpack` при каждом появлении персонажа (без персонажа предметы
не выдаются: включите `CharacterAutoLoads` или назначьте персонажа через `LoadCharacter()`). Внизу экрана появляется
панель предметов: клавиши 1–9 или щелчок берут предмет в руку и убирают обратно. Из скрипта:
`tool.Parent = character`, `Humanoid:EquipTool(tool)`, `Humanoid:UnequipTools()`.

Новый Tool создаётся пустым. Добавьте в него деталь с именем `Handle`: за неё предмет держат правой рукой
(деталью `Right Arm`; без неё предмет висит сбоку от `HumanoidRootPart`). Остальные
детали разместите рядом и приварите (или оставьте без сварки — они приварятся к `Handle` сами). В руке все
детали предмета перестают быть закреплёнными.

| Что | Описание |
|---|---|
| `GripPos`, `GripOrientation`, `Grip` | как предмет лежит в руке |
| `ArmRotation` | поворот `Right Arm`, пока предмет в руке, в градусах: `Vector3.new(90, 0, 0)` — рука вперёд |
| `RequiresHandle` | по умолчанию `true`: предмет держится за `Handle` |
| `Enabled` | `false` — щелчок не вызывает `Activated` |
| `ToolTip` | подсказка (пока нигде не показывается) |
| `Equipped`, `Unequipped` | взяли в руку, убрали |
| `Activated`, `Deactivated` | нажали и отпустили левую кнопку мыши |
| `Activate()`, `Deactivate()` | то же из скрипта |

События приходят и серверу, и клиенту; `Equipped` без объекта `Mouse`. Предмет, лежащий в мире, подбирается
касанием `Handle`. `Handle.Touched` у предмета в руке считается по рамке вдоль мировых осей, то есть чуть
шире самой детали.

Script внутри Tool:

```lua
local tool = script.Parent
tool.Activated:Connect(function()
    print(tool.Parent.Name, "взмахнул", tool.Name)
end)
tool.Handle.Touched:Connect(function(other)
    local humanoid = other.Parent:FindFirstChildOfClass("Humanoid")
    if humanoid and other.Parent ~= tool.Parent then
        humanoid.Jump = true
    end
end)
```

## Raycast

```lua
local params = RaycastParams.new()
params.FilterDescendantsInstances = {character}      -- что пропустить
params.FilterType = Enum.RaycastFilterType.Exclude   -- или Include: искать только в списке

local hit = workspace:Raycast(origin, direction, params)   -- длина direction = дальность
if hit then print(hit.Instance.Name, hit.Position, hit.Normal, hit.Distance) end
```

Луч видит только детали с физикой. Проходимые (`CanCollide = false`) он тоже видит.

## Свой игрок

`Player.Character` можно назначить из серверного `Script`: персонажем станет любая Model, Humanoid не нужен.
Тем, что внутри этой модели, управляет клиент: из `LocalScript` на него действуют объекты движения,
`AssemblyLinearVelocity`, `ApplyImpulse`, `CFrame` и `PivotTo`. Чужие детали клиент двигать не может.

**1. Модель.** В `ReplicatedStorage` создайте Model с именем `MyPlayer`:

- деталь `HumanoidRootPart`, размер `1, 1.6, 1`, физика включена, `Anchored` выключен, трение (Friction) 0;
- остальные части (голова и т.п.), приваренные к ней через `WeldConstraint`, тоже с физикой и без `Anchored`;
- `PrimaryPart` модели = `HumanoidRootPart`.

**2. Автоматический персонаж должен быть выключен:** `StarterPlayer` → `CharacterAutoLoads` = false (так в новом проекте).

**3. `Script` в `ServerScriptService`** - выдаёт игроку модель:

```lua
local Players = game:GetService("Players")
local template = game:GetService("ReplicatedStorage"):WaitForChild("MyPlayer")

Players.PlayerAdded:Connect(function(player)
    local character = template:Clone()
    character.Name = player.Name
    character:PivotTo(CFrame.new(0, 2, 0))     -- где появиться
    character.Parent = workspace
    player.Character = character
end)
```

**4. `LocalScript` в `LocalScriptService`** - управление:

```lua
local player = game:GetService("Players").LocalPlayer
local input = game:GetService("UserInputService")
local runService = game:GetService("RunService")
local camera = workspace.CurrentCamera

local SPEED, JUMP = 8, 7

local character = player.Character or player.CharacterAdded:Wait()
local root = character:WaitForChild("HumanoidRootPart")

local walk = Instance.new("BodyVelocity")
walk.MaxForce = Vector3.new(4000, 0, 4000)   -- по вертикали не держит: работает гравитация
walk.Parent = root

local gyro = Instance.new("BodyGyro")        -- не даёт упасть и поворачивает по ходу
gyro.MaxTorque = Vector3.new(4000, 4000, 4000)
gyro.Parent = root

local params = RaycastParams.new()
params.FilterDescendantsInstances = {character}

local function axis(positive, negative)
    return (input:IsKeyDown(positive) and 1 or 0) - (input:IsKeyDown(negative) and 1 or 0)
end

runService.Heartbeat:Connect(function()
    local look = camera.CFrame.LookVector
    local forward = Vector3.new(look.X, 0, look.Z).Unit
    local right = Vector3.new(-forward.Z, 0, forward.X)
    local move = forward * axis(Enum.KeyCode.W, Enum.KeyCode.S) + right * axis(Enum.KeyCode.D, Enum.KeyCode.A)
    if move.Magnitude > 0 then
        move = move.Unit
        gyro.CFrame = CFrame.lookAt(Vector3.zero, move)
    end
    walk.Velocity = move * SPEED
end)

input.InputBegan:Connect(function(key, processed)
    if processed or key.KeyCode ~= Enum.KeyCode.Space then return end
    -- прыгать только с опоры: короткий луч вниз (если ноги ниже HumanoidRootPart, сделайте луч длиннее)
    local ground = workspace:Raycast(root.Position, Vector3.new(0, -(root.Size.Y / 2 + 0.15), 0), params)
    if ground then
        local v = root.AssemblyLinearVelocity
        root.AssemblyLinearVelocity = Vector3.new(v.X, JUMP, v.Z)
    end
end)
```

**Камера.** Пока `CameraType = Custom`, камера сама следит за `HumanoidRootPart` (или `PrimaryPart`):
ПКМ вращает, колесо приближает. Своя камера - так:

```lua
camera.CameraType = Enum.CameraType.Scriptable
runService.Heartbeat:Connect(function()
    camera.CFrame = CFrame.lookAt(root.Position + Vector3.new(0, 12, 10), root.Position)   -- вид сверху
end)
```

**Перерождение.** Проще всего задать `player.StarterCharacter`. Или вручную: серверный скрипт клонирует модель заново и назначает `player.Character`,
а клиентский подписывается на `player.CharacterAdded` и настраивает управление для новой модели.

## Анимации: Animator

Ключевые кадры делают в окне **View → Animation Editor** (см. [GUIDE.md](GUIDE.md)). Скрипт загружает анимацию в
`Animator` и получает дорожку `AnimationTrack`:

| | |
| --- | --- |
| `animator:LoadAnimation(animation)` | новая дорожка; загружайте один раз и переиспользуйте |
| `track:Play(fadeTime, weight, speed)` | с начала; за `fadeTime` секунд (0.1) набирает силу `weight` (1) |
| `track:Stop(fadeTime)` | за `fadeTime` секунд (0.1) детали возвращаются на место |
| `track:AdjustSpeed(speed)` | скорость, 1 — обычная |
| `track:AdjustWeight(weight, fadeTime)` | сила дорожки от 0 до 1 |
| `track.WeightCurrent`, `track.WeightTarget` | только чтение |
| `track.Looped`, `track.TimePosition` | можно менять |
| `track.IsPlaying`, `track.Length`, `track.Speed`, `track.Animation` | только чтение |
| `track.Stopped` | вызван `Stop` или кончилась незацикленная анимация |
| `track.Priority` | `Enum.AnimationPriority`: `Core`, `Idle`, `Movement`, `Action` … `Action4`; можно менять |
| `track.MarkerReached(имя, параметр)` | анимация дошла до события |
| `track:GetMarkerReachedSignal("имя")` | то же для одного события; приходит параметр (строка) |

События ставят в строке **Animation Events** окна анимаций. Звук шага на событии `Step`:

```lua
walk:GetMarkerReachedSignal("Step"):Connect(function() stepSound:Play() end)
```

### Ключи анимации кодом

Работает в редакторе (так анимации делает Claude). В запущенной игре доступно только чтение.

| | |
| --- | --- |
| `animation:SetKeyframes(кадры, оси)` | заменяет **все** ключи; `Length` растёт, если последний ключ дальше |
| `animation:GetKeyframes()` | те же кадры таблицей: можно изменить и вернуть в `SetKeyframes` |
| `animation:SetMarkers(список)`, `animation:GetMarkers()` | события: `{{Time = 0.2, Name = "Step", Value = ""}}` |
| `animation.Length` | длина в секундах; менять можно только в редакторе |

Кадр — `{Time = 0.5, Easing = "Linear", Poses = {ИмяДеталиИлиКости = поза}}`. Поза — `CFrame` или
`{Rotation = Vector3 в градусах, Position = Vector3, Easing = "..."}`. Поза считается от обычного положения детали.

`оси`: `"Bone"` (по умолчанию) — оси самой детали или кости, `"Model"` — оси персонажа: X вбок, Y вверх, Z назад. Для
костей удобнее `"Model"`, потому что их собственные оси смотрят в разные стороны.

`Easing`: `Linear`, `Smooth`, `Constant`, `EaseIn`, `EaseOut`, `Back`, `Bounce`, `Elastic`, `CubicIn`, `CubicOut`,
`CubicInOut`, `BounceIn`, `BounceInOut`, `ElasticIn`, `ElasticInOut`.

```lua
local nod = Instance.new("Animation")
nod.Name = "Nod"
nod.Parent = workspace.Character.Animator
nod.Length = 1
nod:SetKeyframes({
	{Time = 0, Poses = {Head = CFrame.new()}},
	{Time = 0.5, Easing = "Smooth", Poses = {Head = CFrame.Angles(math.rad(-15), 0, 0)}},
	{Time = 1, Poses = {Head = CFrame.new()}},
}, "Model")
```

### Кадры текстуры

Картинка с кадрами сеткой, например 4 × 4. `UVScale` показывает один кадр, `UVOffset` выбирает какой (`0, 0` — левый нижний):

```lua
local face = workspace.Character.Mouth.SurfaceAppearance
face.UVScale = Vector2.new(1 / 4, 1 / 4)

local function show(column, row) -- столбец слева, ряд сверху, оба с нуля
	face.UVOffset = Vector2.new(column / 4, (3 - row) / 4)
end
show(2, 0)
```

Кадры в самой анимации — дорожки `frames` в поле `anim` (окно анимаций или `set_object` в MCP). `part` — имя детали,
`surface` — имя её `SurfaceAppearance` (можно не писать), `t` — секунды, `uv` — `UVOffset`:

```json
{"anim": {"frames": [{"part": "Mouth", "keys": [{"t": 0, "uv": [0, 0.75]}, {"t": 0.4, "uv": [0.25, 0.75]}]}]}}
```

`frames` заменяется целиком, обычные дорожки при этом остаются. `SetKeyframes` кадры не трогает, `GetKeyframes` их не показывает.
Кадр, поставленный скриптом, виден, пока его не перекрыла анимация; скрипт читает значение без анимации.

### Дорожки в игре

Дорожку, запущенную сервером, видит и клиент. Запущенная в `LocalScript` есть только у этого клиента.
Из дорожек, которые двигают одну деталь, видна та, у которой выше `Priority`. При равном приоритете позже
запущенная перекрывает запущенные раньше — в меру своей силы. Поэтому переход
делается так: `walk:Stop(0.2) run:Play(0.2)`. `Stopped` приходит сразу при `Stop`, затухание идёт после.

Дорожка **сервера** двигает и столкновения закреплённых деталей (дверь, мост, ловушка); `Position` в
скриптах при этом остаётся прежним. Для отклика на анимацию подходят `Touched` и `workspace:Raycast`.

Ходьба персонажа (`LocalScript` в `LocalScriptService`; анимация `Walk` лежит в `Animator` внутри `Humanoid`):

```lua
local RunService = game:GetService("RunService")
local player = game:GetService("Players").LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local animator = humanoid:WaitForChild("Animator")
local walk = animator:LoadAnimation(animator:WaitForChild("Walk"))

RunService.Heartbeat:Connect(function()
    local moving = humanoid.MoveDirection.Magnitude > 0.1
    if moving and not walk.IsPlaying then
        walk:Play()
    elseif not moving and walk.IsPlaying then
        walk:Stop()
    end
end)
```

`MoveDirection` меняется, когда персонажа ведёт сам `Humanoid`. Если ваш скрипт двигает его через
`BodyVelocity`, проверяйте вместо этого свой признак движения (например, переменную `Moving`).

## Плавные движения: TweenService

Запуск как в Roblox:

```lua
local TweenService = game:GetService("TweenService")
local info = TweenInfo.new(1, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
TweenService:Create(workspace.Door, info, {Position = Vector3.new(0, 10, 0)}):Play()
```

`TweenInfo.new(Time, EasingStyle, EasingDirection, RepeatCount, Reverses, DelayTime)` — все аргументы
необязательны; `RepeatCount = -1` повторяет без конца.

Плавно меняются числа, `bool` (в конце), `Vector3`, `Color3`, `CFrame` и `UDim2`: положение, размер, поворот,
прозрачность, цвет, интерфейс, камера, объекты-значения.

### Управление из другого скрипта

`Create` кладёт объект `Tween` внутрь TweenService. Дайте ему имя (и при желании папку) — другой скрипт найдёт его.

```lua
-- скрипт 1
local TweenService = game:GetService("TweenService")
local open = TweenService:Create(workspace.Door, TweenInfo.new(3), {Position = Vector3.new(0, 10, 0)})
open.Name = "Open"
open.Parent = TweenService:WaitForChild("Doors")   -- папку Doors создали в Explorer
open:Play()
```

```lua
-- скрипт 2
local open = game:GetService("TweenService"):WaitForChild("Doors"):WaitForChild("Open")
task.wait(1)
open:Pause()
task.wait(1)
open:Play()        -- с того же места
open.Completed:Connect(function(state) print("дверь:", state) end)
```

| У Tween | |
|---|---|
| `Play()`, `Pause()`, `Cancel()` | после `Cancel` или окончания `Play` начинает заново из текущих значений |
| `Completed` | событие, получает `Enum.PlaybackState` |
| `PlaybackState`, `Instance`, `TweenInfo` | только чтение |

- Движение с именем `Tween` (не переименованное и не убранное в папку) после окончания само уходит из
  TweenService, чтобы там не копились отработавшие. Переименованные и лежащие в папках остаются.
- Движение управляется той стороной, где создано. Движения серверного `Script` управляются из `Script`;
  `LocalScript` их видит, но `Play`/`Pause` у него даст ошибку — просите сервер через `RemoteEvent`.
  Движения `LocalScript` есть только у клиента.
- Новое движение того же свойства того же объекта отменяет прежнее.
- `TweenService:GetValue(alpha, style, direction)` — доля пути для своих расчётов.

## Эффекты освещения

Объекты внутри `Lighting`: `Atmosphere`, `BlurEffect`, `ColorCorrectionEffect`, `DepthOfFieldEffect`.
Свойства — как в редакторе (см. [GUIDE.md](GUIDE.md), «Освещение и эффекты»), у всех есть `Enabled`.
Новый `Instance.new("BlurEffect")` называется `Blur`, остальные — `ColorCorrection`, `DepthOfField`,
`Atmosphere`.

Изменения из `Script` видят все игроки, из `LocalScript` — только свой. Пример: размытие на время меню
(`LocalScript`):

```lua
local blur = Instance.new("BlurEffect")
blur.Size = 0
blur.Parent = game:GetService("Lighting")

for size = 0, 20 do
    blur.Size = size
    task.wait()
end
```

## Лампы, неон и время суток

```lua
local lamp = workspace.Part
lamp.Material = Enum.Material.Neon

local light = Instance.new("PointLight")   -- или "SpotLight" (ещё Angle и Face)
light.Color = Color3.fromRGB(255, 180, 80)
light.Brightness = 2
light.Range = 16
light.Shadows = true                       -- детали заслоняют свет (по умолчанию включено)
light.Parent = lamp

Instance.new("BloomEffect", game:GetService("Lighting"))
```

Смена дня и ночи (`Script`), `ClockTime` — часы от 0 до 24:

```lua
local lighting = game:GetService("Lighting")
local RunService = game:GetService("RunService")

RunService.Heartbeat:Connect(function(dt)
    lighting.ClockTime = (lighting.ClockTime + dt * 0.5) % 24   -- сутки за 48 секунд
end)
```

Эффекты `BloomEffect` и `SunRaysEffect` в редакторе называются `Bloom` и `SunRays`.

## Звуки: Sound

```lua
local sound = Instance.new("Sound")
sound.SoundId = "builtin:Coin"        -- готовый звук движка
sound.Volume = 0.5
sound.Parent = workspace.Coin          -- слышно из этой детали; в SoundService - везде одинаково
sound:Play()
```

Методы: `Play`, `Stop`, `Pause`, `Resume`. Свойства: `SoundId`, `Volume`, `PlaybackSpeed`, `Looped`, `Playing`,
`TimePosition`, `TimeLength`, `IsPlaying`, `IsLoaded`, `RollOffMinDistance`, `RollOffMaxDistance`. События: `Played`,
`Ended`. Звук, запущенный сервером, слышен игроку, запущенный в `LocalScript` — тоже.
`SoundService:PlayLocalSound(sound)` запускает звук сначала. Файлы добавляют в редакторе (см. [GUIDE.md](GUIDE.md), «Звуки»).

## Частицы: ParticleEmitter

`emitter:Emit(20)` выпускает 20 частиц сразу, `emitter:Clear()` убирает все. Для вспышки по событию поставьте
`Rate = 0` и вызывайте `Emit`. Остальное — свойства из Properties: `Enabled`, `Rate`, `Lifetime`, `Speed`,
`SpreadAngle`, `Acceleration`, `Drag`, `RotSpeed`, `LightEmission`, `Shape`, `EmissionDirection` и другие.

## ClickDetector

События: `MouseClick`, `RightMouseClick`, `MouseHoverEnter`, `MouseHoverLeave`; во все передаётся `Player`.
Подключаться можно и из `Script` (на сервере), и из `LocalScript`. Свойство — `MaxActivationDistance`.

Дверь, которая открывается по щелчку (`Script` внутри детали с `ClickDetector`):

```lua
local door = script.Parent
local detector = door.ClickDetector

detector.MouseClick:Connect(function(player)
    door.CanCollide = not door.CanCollide
    door.Transparency = door.CanCollide and 0 or 0.6
end)
```

## Highlight

Свойства: `Enabled`, `Adornee`, `FillColor`, `FillTransparency`, `OutlineColor`, `OutlineTransparency`,
`DepthMode` (`Enum.HighlightDepthMode.AlwaysOnTop` или `Occluded`).

Обводка, когда на деталь наведена мышь (`LocalScript` в `LocalScriptService`; деталь `Door` с
`ClickDetector` лежит в `Workspace`):

```lua
local part = workspace:WaitForChild("Door")
local detector = part:WaitForChild("ClickDetector")

local highlight = Instance.new("Highlight")
highlight.FillTransparency = 1          -- только обводка
highlight.Enabled = false
highlight.Parent = part

detector.MouseHoverEnter:Connect(function() highlight.Enabled = true end)
detector.MouseHoverLeave:Connect(function() highlight.Enabled = false end)
```

## Интерфейс игры

Как расставлять элементы мышью, описано в [GUIDE.md](GUIDE.md), раздел «Интерфейс игры». Здесь — свойства и события.

| Объект | Свойства и события |
|---|---|
| ScreenGui | `Enabled`, `ResetOnSpawn`; в игре виден в `PlayerGui` игрока |
| любой элемент | `Position`, `Size` (UDim2), `AnchorPoint` (Vector2), `Rotation`, `Visible`, `ZIndex`, `LayoutOrder`, `ClipsDescendants`, `BackgroundColor3`, `BackgroundTransparency`; только чтение: `AbsolutePosition`, `AbsoluteSize`. События `MouseEnter`, `MouseLeave` |
| TextLabel, TextButton, TextBox | `Text`, `TextColor3`, `TextSize`, `Font`, `TextWrapped`, `TextScaled`, `TextTransparency`, `TextXAlignment`, `TextYAlignment` |
| TextButton, ImageButton | `AutoButtonColor`; события `MouseButton1Click`, `Activated`, `MouseButton1Down`, `MouseButton1Up`, `MouseButton2Click` |
| ImageLabel, ImageButton | `Image`, `ImageColor3`, `ImageTransparency`, `ScaleType` (`Stretch`, `Fit`, `Crop`, `Tile`), `TileSize` (Vector2, пиксели) |
| TextBox | `PlaceholderText`, `PlaceholderColor3`, `ClearTextOnFocus`, `MultiLine`, `TextEditable`; методы `CaptureFocus`, `ReleaseFocus`, `IsFocused`; события `Focused`, `FocusLost(enterPressed)` |
| ScrollingFrame | `CanvasSize`, `AutomaticCanvasSize`, `CanvasPosition`, `ScrollBarThickness`, `ScrollBarImageColor3`, `ScrollingEnabled`, `AbsoluteCanvasSize` |

Оформление — объекты, которые кладут внутрь элемента:

| Объект | Что делает | Свойства |
|---|---|---|
| UICorner | скругляет углы | `CornerRadius` (UDim); `UDim.new(0.5, 0)` — круг или «таблетка» |
| UIStroke | обводит рамку, а у текста — буквы | `Color`, `Thickness`, `Transparency`, `ApplyStrokeMode` (`Contextual`, `Border` — всегда рамку) |
| UIGradient | плавно меняет цвет | `ColorFrom`, `ColorTo`, `TransparencyFrom`, `TransparencyTo`, `Rotation` |
| UIPadding | отступы от краёв | `PaddingLeft`, `PaddingRight`, `PaddingTop`, `PaddingBottom` (UDim) |
| UIListLayout | ставит детей в ряд или столбик | `FillDirection`, `Padding`, `HorizontalAlignment`, `VerticalAlignment`, `SortOrder`, `Wraps` |
| UIGridLayout | ставит детей сеткой | `CellSize`, `CellPadding` (UDim2), `FillDirection`, `FillDirectionMaxCells`, выравнивание и `SortOrder` |
| UIAspectRatioConstraint | держит пропорции | `AspectRatio` (ширина / высота) |
| UISizeConstraint | ограничивает размер | `MinSize`, `MaxSize` (Vector2, пиксели) |
| UIScale | увеличивает элемент вместе с содержимым | `Scale` |

События и ввод работают только у клиента. Пока игрок печатает в TextBox, `UserInputService` сообщает о клавишах с
`gameProcessed = true`, а `UserInputService:GetFocusedTextBox()` возвращает это поле.

`Image` принимает объект `Texture` или путь к картинке проекта: `label.Image = game.ReplicatedStorage.MyTexture`.

```lua
-- поле ввода: приветствие после Enter
local box = script.Parent
box.FocusLost:Connect(function(enterPressed)
    if enterPressed then print("Привет, " .. box.Text) end
end)
```

```lua
-- список, который заполняет скрипт: ScrollingFrame с UIListLayout внутри
local list = script.Parent
for i = 1, 20 do
    local row = Instance.new("TextLabel")
    row.Size = UDim2.new(1, -12, 0, 40)
    row.LayoutOrder = i
    row.Text = "Строка " .. i
    row.Parent = list
end
```

`TextXAlignment` (`Left`, `Center`, `Right`) и `TextYAlignment`
(`Top`, `Center`, `Bottom`), значения из `Enum.TextXAlignment` и `Enum.TextYAlignment`.
Надписи и рамки поверх кнопки не мешают её нажать.

При перетаскивании элемент примагничивается серединой и краями к родителю, экрану и соседям, а розовая линия
показывает, к чему именно. Кнопка **Snap** выключает это совсем, зажатый Alt - на время.

Позицию (X и Y разом) копируют кнопками `PositionClipboard` в Properties, правой кнопкой по экрану или
Ctrl+Shift+C / Ctrl+Shift+V. Размер - кнопками `SizeClipboard` или правой кнопкой. Вставка действует на все
выбранные элементы.

`UDim2.new(scaleX, offsetX, scaleY, offsetY)`, `UDim2.fromScale`, `UDim2.fromOffset`: доля от родителя плюс пиксели.

LocalScript внутри TextButton:

```lua
local button = script.Parent
local count = 0
button.MouseButton1Click:Connect(function()
    count += 1
    button.Text = "Нажато: " .. count
end)
```

Шрифты (`Enum.Font`): `Default` (шрифт интерфейса редактора), `Bold`, `Mono`, `Serif`, `Comic`, `Heavy` — с латиницей и
кириллицей. Кроме `Default`, они берутся из Windows, в папку игры не копируются.

Отличия от Roblox: у `UIGradient` два цвета вместо `ColorSequence`; повёрнутая рамка не обрезает содержимое; нет
`UIPageLayout`, `UITableLayout`, `ViewportFrame`, `CanvasGroup`, `RichText`, `AutomaticSize` у обычных элементов.

### Разрешения

Над экраном два списка. **Разрешение** — под что вы делаете интерфейс (сохраняется в проекте, по умолчанию
1920×1080; есть готовые варианты и своё значение). **Проверить на** — временно показать тот же интерфейс на другом
экране. Элементы, которые не помещаются, обведены красным, их число написано над экраном.

В Properties можно набрать одно число вместо пары: `1` в `SizeScale` и Enter даёт `1, 1` (весь экран). Так же
работают все векторные поля (`Position`, `Size`, `Offset`, `Orientation`): `5` превращается в `5, 5, 5`.

Интерфейс меняется вместе с окном: `Offset` и размер текста заданы для основного разрешения и растут или
уменьшаются вместе с окном (по той стороне, где места меньше). Доли (`Scale` в UDim2) считаются от всего окна,
поэтому при других пропорциях экрана элементы у краёв остаются у краёв.

Игра использует тот же шрифт, что и редактор («Настройки»): при сборке файл шрифта копируется в папку
`Data/Fonts` игры. Проверьте, что лицензия выбранного шрифта разрешает раздавать его с игрой.

Окно собранной игры можно тянуть за края, разворачивать и сворачивать; `F11` — на весь экран и обратно,
`Esc` — выход. На мониторе 1920×1080 (или меньше) оно открывается развёрнутым, на большем — 1920×1080.

Во время теста в редакторе окно сцены показывает экран выбранного разрешения целиком (уменьшает, чтобы он
помещался над Output). Разрешение берётся из **Проверить на**, а если там «Основном» — из **Разрешение**.

### Папка собранной игры

```
Builds/<Игра>/
  Release/   <Игра>.exe и DLL (запускать отсюда)
  Data/      game.mtscene, assets, Fonts
  Logs/      game.log - сообщения и ошибки последнего запуска
```

Раздавать нужно всю папку `<Игра>`. Если в ней остались файлы сборки прежней раскладки (прямо в корне),
редактор их не удаляет, а только предупреждает в Output.

### PlayerGui

GuiService — это шаблон. При запуске его содержимое копируется в `Player.PlayerGui`, и на экране виден именно
этот экземпляр: `Players.LocalPlayer.PlayerGui.ScreenGui`. Менять интерфейс во время игры нужно там
(правки в GuiService на экран не попадут). Сервер этих копий не видит.

При новом появлении персонажа копии создаются заново. `ScreenGui` с `ResetOnSpawn = false` остаётся как был.

```lua
local gui = game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui")
local label = gui:WaitForChild("ScreenGui"):WaitForChild("TextLabel")
label.Text = "Привет"
```

## Где объект не сработает

Объект, который в выбранном месте работать не будет (например, LocalScript в ServerScriptService), в меню и в
обозревателе показан серым, а в Properties есть предупреждение. Создать или переместить его туда всё равно можно.

## Чего пока нет

- Касаний, вибрации геймпада и выбора кнопок интерфейса с геймпада.
- Суставов `Motor6D` (вместо них — сварки).
- Выбрасывания предметов клавишей (`CanBeDropped`), значков предметов.
- Соединений `CylindricalConstraint`, `UniversalConstraint`, `TorsionSpringConstraint`.
- Несталкивающаяся деталь, приваренная к обычной сборке, не вызывает `Touched`.
- Игры по сети в собранном `.exe`: несколько игроков бывает только в Team Test из редактора.

## Свой шейдер: ShaderEffect

```lua
local fx = Instance.new("ShaderEffect")
fx.Source = [[
uniform float Strength = 0.5;
uniform vec3 TintColor = vec3(1.0, 0.8, 0.8);
void mainImage(inout vec4 color, in vec2 uv) {
    color.rgb = mix(color.rgb, color.rgb * TintColor, Strength);
}
]]
fx.Parent = game:GetService("ShaderService")

fx.Strength = 0.9                          -- параметры из uniform
fx.TintColor = Color3.new(1, 0.5, 0.5)     -- vec3 принимает Color3 или Vector3
fx.Enabled = false
```

`Source` — текст шейдера, `Enabled` — включён ли. Параметры (`uniform float`, `int`, `bool`, `vec3`) читаются и пишутся по имени.
Имена, начинающиеся на `u` и заглавную букву (`uTime`, `uImage`), заняты движком.

Готовые шейдеры — отдельные классы (`CRTEffect`, `PixelateEffect`, `FilmGrainEffect`, `NightVisionEffect`, `OutlineEffect` и др., полный список в GUIDE.md).
Их параметры меняются так же:

```lua
local tv = Instance.new("CRTEffect")
tv.Parent = game:GetService("ShaderService")
tv.Curve = 0.3
tv.Scanlines = 0.5
tv.Enabled = false
```

У любого шейдера есть `Intensity` (0..1): `tv.Intensity = 0.5` — эффект наполовину. Плавно менять его можно через TweenService.
