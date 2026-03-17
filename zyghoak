--[[
    Zyghok 0.1 | Blade Ball
    - Парри режимы: мяч летит в нужную сторону (игрок НЕ поворачивается)
    - Auto Parry заранее по скорости
    - Новые функции World и Moment
]]

pcall(function() game:GetService("CoreGui"):FindFirstChild("ZyghokGui"):Destroy() end)
pcall(function() game.Players.LocalPlayer.PlayerGui:FindFirstChild("ZyghokGui"):Destroy() end)

local LocalPlayer = game.Players.LocalPlayer
while not LocalPlayer do LocalPlayer = game.Players.LocalPlayer; task.wait() end
while not LocalPlayer.Character do task.wait() end

local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local VirtualInputManager = game:GetService("VirtualInputManager")
local Mouse = LocalPlayer:GetMouse()
local Camera = workspace.CurrentCamera

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ZyghokGui"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.DisplayOrder = 999

local placed = false
if not placed then pcall(function() ScreenGui.Parent = gethui(); placed = true end) end
if not placed then pcall(function() ScreenGui.Parent = game:GetService("CoreGui"); placed = true end) end
if not placed then pcall(function() ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui", 10); placed = true end) end
if not placed then pcall(function() syn.protect_gui(ScreenGui); ScreenGui.Parent = game:GetService("CoreGui"); placed = true end) end
if not placed then pcall(function() ScreenGui.Parent = LocalPlayer.PlayerGui; placed = true end) end
if not ScreenGui.Parent then return end

-- ═══════════════════════════════════════════
--  ПЕРЕМЕННЫЕ
-- ═══════════════════════════════════════════
local Conns = {}
local Alive = true
local RemovedMapParts = {}
local GlowHighlights = {}
local BallOriginalData = {}
local TracerLines = {}
local BallTracerLine = nil
local CachedBall = nil
local BallLastSearch = 0
local SpamEnabled = false
local ManualSpamActive = false
local ClickTPActive = false
local AutoParryOn = false
local BallEffectsOn = false
local SwordEffectsOn = false
local BallTracerOn = false
local PlayerTracerOn = false
local HUDActive = false
local SpeedOn = false
local SpeedValue = 16
local ESPOn = false
local ESPBillboards = {}
local ParryMode = "Random"
local AccentColor = Color3.fromRGB(120, 0, 255)
local AccentElements = {}
local allToggleBars = {}
local allToggleBtns = {}

local OrigLight = {}
pcall(function()
    OrigLight.GlobalShadows = Lighting.GlobalShadows
    OrigLight.Brightness = Lighting.Brightness
    OrigLight.FogEnd = Lighting.FogEnd
    OrigLight.FogStart = Lighting.FogStart
    OrigLight.Ambient = Lighting.Ambient
    OrigLight.OutdoorAmbient = Lighting.OutdoorAmbient
    OrigLight.EnvDiff = Lighting.EnvironmentDiffuseScale
    OrigLight.EnvSpec = Lighting.EnvironmentSpecularScale
end)

local OrigEffects = {}
pcall(function()
    for _, v in pairs(Lighting:GetChildren()) do
        if v:IsA("PostEffect") or v:IsA("Atmosphere") or v:IsA("Sky") then
            OrigEffects[v] = v.Enabled
        end
    end
end)

-- ═══════════════════════════════════════════
--  ПОИСК МЯЧА
-- ═══════════════════════════════════════════
local function FindBall()
    if CachedBall and CachedBall.Parent then return CachedBall end
    if tick() - BallLastSearch < 0.3 then return nil end
    BallLastSearch = tick()
    CachedBall = nil

    for _, v in pairs(workspace:GetChildren()) do
        local nm = v.Name:lower()
        if nm == "ball" or nm == "orb" then
            if v:IsA("BasePart") or v:IsA("MeshPart") then CachedBall = v; return v end
            if v:IsA("Model") then
                local p = v:FindFirstChildWhichIsA("BasePart")
                if p then CachedBall = p; return p end
            end
        end
    end

    for _, fn in pairs({"Balls", "balls"}) do
        local f = workspace:FindFirstChild(fn)
        if f then
            for _, v in pairs(f:GetChildren()) do
                if v:IsA("BasePart") or v:IsA("MeshPart") then CachedBall = v; return v end
                if v:IsA("Model") then
                    local p = v:FindFirstChildWhichIsA("BasePart")
                    if p then CachedBall = p; return p end
                end
            end
        end
    end
    return nil
end

workspace.DescendantAdded:Connect(function(v)
    local nm = v.Name:lower()
    if (nm == "ball" or nm == "orb") and (v:IsA("BasePart") or v:IsA("MeshPart")) then
        CachedBall = v
    end
end)

-- ═══════════════════════════════════════════
--  ТЕМА
-- ═══════════════════════════════════════════
local function SetTheme(color)
    AccentColor = color
    for _, d in pairs(AccentElements) do
        pcall(function()
            if d.prop == "BackgroundColor3" then d.obj.BackgroundColor3 = color
            elseif d.prop == "Color" then d.obj.Color = color
            elseif d.prop == "TextColor3" then d.obj.TextColor3 = color
            elseif d.prop == "ScrollBarImageColor3" then d.obj.ScrollBarImageColor3 = color end
        end)
    end
    for _, bar in pairs(allToggleBars) do
        if bar.BackgroundColor3 ~= Color3.fromRGB(45, 45, 60) then
            bar.BackgroundColor3 = AccentColor
        end
    end
    for _, b in pairs(allToggleBtns) do
        if b.Text == "ON" then b.BackgroundColor3 = AccentColor end
    end
end

local function RegAccent(obj, prop)
    table.insert(AccentElements, {obj = obj, prop = prop})
end

-- ═══════════════════════════════════════════
--  GUI ОСНОВА
-- ═══════════════════════════════════════════
local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 430, 0, 420)
Main.Position = UDim2.new(0.5, -215, 0.5, -210)
Main.BackgroundColor3 = Color3.fromRGB(15, 15, 22)
Main.BorderSizePixel = 0
Main.Parent = ScreenGui

for _, data in pairs({
    {UDim2.new(1, 0, 0, 2), UDim2.new(0, 0, 0, 0)},
    {UDim2.new(1, 0, 0, 2), UDim2.new(0, 0, 1, -2)},
    {UDim2.new(0, 2, 1, 0), UDim2.new(0, 0, 0, 0)},
    {UDim2.new(0, 2, 1, 0), UDim2.new(1, -2, 0, 0)},
}) do
    local l = Instance.new("Frame")
    l.Size = data[1]; l.Position = data[2]
    l.BackgroundColor3 = AccentColor; l.BorderSizePixel = 0; l.ZIndex = 10; l.Parent = Main
    RegAccent(l, "BackgroundColor3")
end

local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, -4, 0, 32)
Header.Position = UDim2.new(0, 2, 0, 2)
Header.BackgroundColor3 = Color3.fromRGB(22, 22, 30)
Header.BorderSizePixel = 0
Header.Parent = Main

local function MakeDraggable(frame, handle)
    local dr, ds, sp, di = false, nil, nil, nil
    handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dr = true; ds = input.Position; sp = frame.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dr = false end
            end)
        end
    end)
    handle.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            di = input
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if input == di and dr then
            local d = input.Position - ds
            frame.Position = UDim2.new(sp.X.Scale, sp.X.Offset + d.X, sp.Y.Scale, sp.Y.Offset + d.Y)
        end
    end)
end

MakeDraggable(Main, Header)

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -40, 1, 0)
Title.Position = UDim2.new(0, 10, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "Zyghok 0.1 | Blade Ball"
Title.TextColor3 = AccentColor
Title.Font = Enum.Font.GothamBold
Title.TextSize = 13
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Header
RegAccent(Title, "TextColor3")

local XBtn = Instance.new("TextButton")
XBtn.Size = UDim2.new(0, 26, 0, 26)
XBtn.Position = UDim2.new(1, -30, 0, 3)
XBtn.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
XBtn.BorderSizePixel = 0
XBtn.Text = utf8.char(10006)
XBtn.TextColor3 = Color3.fromRGB(200, 200, 220)
XBtn.Font = Enum.Font.GothamBold
XBtn.TextSize = 14
XBtn.ZIndex = 5
XBtn.Parent = Header
XBtn.MouseEnter:Connect(function() XBtn.BackgroundColor3 = Color3.fromRGB(200, 30, 30) end)
XBtn.MouseLeave:Connect(function() XBtn.BackgroundColor3 = Color3.fromRGB(35, 35, 45) end)

-- ВКЛАДКИ
local TabBar = Instance.new("Frame")
TabBar.Size = UDim2.new(1, -10, 0, 26)
TabBar.Position = UDim2.new(0, 5, 0, 38)
TabBar.BackgroundTransparency = 1
TabBar.Parent = Main

local TBL = Instance.new("UIListLayout")
TBL.FillDirection = Enum.FillDirection.Horizontal
TBL.Padding = UDim.new(0, 2)
TBL.Parent = TabBar

local tabs = {}
local pages = {}

local function MakeTab(name)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 68, 1, 0)
    btn.BackgroundColor3 = Color3.fromRGB(30, 30, 42)
    btn.BorderSizePixel = 0
    btn.Text = name
    btn.TextColor3 = Color3.fromRGB(160, 160, 180)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 9
    btn.AutoButtonColor = false
    btn.Parent = TabBar
    tabs[name] = btn

    local page = Instance.new("ScrollingFrame")
    page.Size = UDim2.new(1, -10, 1, -76)
    page.Position = UDim2.new(0, 5, 0, 68)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 3
    page.ScrollBarImageColor3 = AccentColor
    page.CanvasSize = UDim2.new(0, 0, 0, 0)
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.Visible = false
    page.Parent = Main
    RegAccent(page, "ScrollBarImageColor3")

    local lay = Instance.new("UIListLayout", page)
    lay.SortOrder = Enum.SortOrder.LayoutOrder
    lay.Padding = UDim.new(0, 4)
    Instance.new("UIPadding", page).PaddingTop = UDim.new(0, 2)

    pages[name] = page
    return page
end

local function SwitchTab(name)
    for n, b in pairs(tabs) do
        b.BackgroundColor3 = n == name and AccentColor or Color3.fromRGB(30, 30, 42)
        b.TextColor3 = n == name and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(160, 160, 180)
    end
    for n, p in pairs(pages) do
        p.Visible = n == name
    end
end

local pCmb = MakeTab("Combat")
local pMom = MakeTab("Moment")
local pVis = MakeTab("Visual")
local pWorld = MakeTab("World")
local pTheme = MakeTab("Themes")

tabs["Combat"].MouseButton1Click:Connect(function() SwitchTab("Combat") end)
tabs["Moment"].MouseButton1Click:Connect(function() SwitchTab("Moment") end)
tabs["Visual"].MouseButton1Click:Connect(function() SwitchTab("Visual") end)
tabs["World"].MouseButton1Click:Connect(function() SwitchTab("World") end)
tabs["Themes"].MouseButton1Click:Connect(function() SwitchTab("Themes") end)
SwitchTab("Combat")

-- ═══════════════════════════════════════════
--  ЭЛЕМЕНТЫ GUI
-- ═══════════════════════════════════════════
local function Tog(parent, name, desc, order, fn)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1, 0, 0, 42)
    f.BackgroundColor3 = Color3.fromRGB(22, 22, 30)
    f.BorderSizePixel = 0
    f.LayoutOrder = order
    f.Parent = parent

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(0, 3, 1, -8)
    bar.Position = UDim2.new(0, 0, 0, 4)
    bar.BackgroundColor3 = Color3.fromRGB(45, 45, 60)
    bar.BorderSizePixel = 0
    bar.Parent = f

    local t = Instance.new("TextLabel")
    t.Size = UDim2.new(1, -70, 0, 17)
    t.Position = UDim2.new(0, 12, 0, 4)
    t.BackgroundTransparency = 1
    t.Text = name
    t.TextColor3 = Color3.fromRGB(220, 220, 240)
    t.Font = Enum.Font.GothamBold
    t.TextSize = 11
    t.TextXAlignment = Enum.TextXAlignment.Left
    t.Parent = f

    local d = Instance.new("TextLabel")
    d.Size = UDim2.new(1, -70, 0, 12)
    d.Position = UDim2.new(0, 12, 0, 23)
    d.BackgroundTransparency = 1
    d.Text = desc
    d.TextColor3 = Color3.fromRGB(75, 75, 100)
    d.Font = Enum.Font.Gotham
    d.TextSize = 9
    d.TextXAlignment = Enum.TextXAlignment.Left
    d.Parent = f

    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0, 40, 0, 20)
    b.Position = UDim2.new(1, -48, 0.5, -10)
    b.BackgroundColor3 = Color3.fromRGB(35, 35, 48)
    b.BorderSizePixel = 0
    b.Text = "OFF"
    b.TextColor3 = Color3.fromRGB(120, 120, 140)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 9
    b.AutoButtonColor = false
    b.Parent = f

    table.insert(allToggleBars, bar)
    table.insert(allToggleBtns, b)

    local state = false
    b.MouseButton1Click:Connect(function()
        state = not state
        b.BackgroundColor3 = state and AccentColor or Color3.fromRGB(35, 35, 48)
        b.Text = state and "ON" or "OFF"
        b.TextColor3 = state and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(120, 120, 140)
        bar.BackgroundColor3 = state and AccentColor or Color3.fromRGB(45, 45, 60)
        pcall(fn, state)
    end)

    f.MouseEnter:Connect(function() f.BackgroundColor3 = Color3.fromRGB(26, 26, 36) end)
    f.MouseLeave:Connect(function() f.BackgroundColor3 = Color3.fromRGB(22, 22, 30) end)
end

local function MakeSelector(parent, name, options, default, order, onChange)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1, 0, 0, 42)
    f.BackgroundColor3 = Color3.fromRGB(22, 22, 30)
    f.BorderSizePixel = 0
    f.LayoutOrder = order
    f.Parent = parent

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(0, 3, 1, -8)
    bar.Position = UDim2.new(0, 0, 0, 4)
    bar.BackgroundColor3 = AccentColor
    bar.BorderSizePixel = 0
    bar.Parent = f
    RegAccent(bar, "BackgroundColor3")

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(0, 80, 1, 0)
    lbl.Position = UDim2.new(0, 12, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = name
    lbl.TextColor3 = Color3.fromRGB(220, 220, 240)
    lbl.Font = Enum.Font.GothamBold
    lbl.TextSize = 11
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = f

    local btnContainer = Instance.new("Frame")
    btnContainer.Size = UDim2.new(0, 220, 0, 22)
    btnContainer.Position = UDim2.new(1, -228, 0.5, -11)
    btnContainer.BackgroundTransparency = 1
    btnContainer.Parent = f

    local btnLayout = Instance.new("UIListLayout")
    btnLayout.FillDirection = Enum.FillDirection.Horizontal
    btnLayout.Padding = UDim.new(0, 3)
    btnLayout.Parent = btnContainer

    local current = default
    local modeBtns = {}

    for _, opt in pairs(options) do
        local mb = Instance.new("TextButton")
        mb.Size = UDim2.new(0, 52, 1, 0)
        mb.BackgroundColor3 = opt == current and AccentColor or Color3.fromRGB(35, 35, 48)
        mb.BorderSizePixel = 0
        mb.Text = opt
        mb.TextColor3 = opt == current and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(120, 120, 140)
        mb.Font = Enum.Font.GothamBold
        mb.TextSize = 8
        mb.AutoButtonColor = false
        mb.Parent = btnContainer
        modeBtns[opt] = mb

        mb.MouseButton1Click:Connect(function()
            current = opt
            for o, btn in pairs(modeBtns) do
                btn.BackgroundColor3 = o == current and AccentColor or Color3.fromRGB(35, 35, 48)
                btn.TextColor3 = o == current and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(120, 120, 140)
            end
            onChange(opt)
        end)
    end

    f.MouseEnter:Connect(function() f.BackgroundColor3 = Color3.fromRGB(26, 26, 36) end)
    f.MouseLeave:Connect(function() f.BackgroundColor3 = Color3.fromRGB(22, 22, 30) end)
end

local function MakeSlider(parent, name, min, max, default, order, onChange)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1, 0, 0, 50)
    f.BackgroundColor3 = Color3.fromRGB(22, 22, 30)
    f.BorderSizePixel = 0
    f.LayoutOrder = order
    f.Parent = parent

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -10, 0, 16)
    lbl.Position = UDim2.new(0, 12, 0, 4)
    lbl.BackgroundTransparency = 1
    lbl.Text = name .. ": " .. default
    lbl.TextColor3 = Color3.fromRGB(220, 220, 240)
    lbl.Font = Enum.Font.GothamBold
    lbl.TextSize = 10
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = f

    local bg = Instance.new("TextButton")
    bg.Size = UDim2.new(1, -24, 0, 10)
    bg.Position = UDim2.new(0, 12, 0, 26)
    bg.BackgroundColor3 = Color3.fromRGB(35, 35, 48)
    bg.BorderSizePixel = 0
    bg.Text = ""
    bg.AutoButtonColor = false
    bg.Parent = f

    local fill = Instance.new("Frame")
    fill.Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    fill.BackgroundColor3 = AccentColor
    fill.BorderSizePixel = 0
    fill.Parent = bg
    RegAccent(fill, "BackgroundColor3")

    local knob = Instance.new("Frame")
    knob.Size = UDim2.new(0, 14, 0, 14)
    knob.Position = UDim2.new((default - min) / (max - min), -7, 0.5, -7)
    knob.BackgroundColor3 = Color3.fromRGB(200, 200, 255)
    knob.BorderSizePixel = 0
    knob.ZIndex = 3
    knob.Parent = bg

    local sliding = false
    local function upd(ix)
        local r = ix - bg.AbsolutePosition.X
        local p = math.clamp(r / bg.AbsoluteSize.X, 0, 1)
        local v = math.floor(min + (max - min) * p)
        fill.Size = UDim2.new(p, 0, 1, 0)
        knob.Position = UDim2.new(p, -7, 0.5, -7)
        lbl.Text = name .. ": " .. v
        onChange(v)
    end

    bg.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then sliding = true; upd(i.Position.X) end
    end)
    bg.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then sliding = false end
    end)
    UserInputService.InputChanged:Connect(function(i)
        if sliding and i.UserInputType == Enum.UserInputType.MouseMovement then upd(i.Position.X) end
    end)
    UserInputService.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then sliding = false end
    end)
end

-- SPAM ИКОНКА
local SpamIcon = Instance.new("Frame")
SpamIcon.Size = UDim2.new(0, 120, 0, 34)
SpamIcon.Position = UDim2.new(0.5, -60, 0, 10)
SpamIcon.BackgroundColor3 = Color3.fromRGB(20, 20, 28)
SpamIcon.BorderSizePixel = 0
SpamIcon.Visible = false
SpamIcon.ZIndex = 20
SpamIcon.Parent = ScreenGui

local spS = Instance.new("UIStroke", SpamIcon)
spS.Color = AccentColor
RegAccent(spS, "Color")

local sDot = Instance.new("Frame")
sDot.Size = UDim2.new(0, 10, 0, 10)
sDot.Position = UDim2.new(0, 8, 0.5, -5)
sDot.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
sDot.BorderSizePixel = 0
sDot.ZIndex = 21
sDot.Parent = SpamIcon
Instance.new("UICorner", sDot).CornerRadius = UDim.new(1, 0)

local sTxt = Instance.new("TextLabel")
sTxt.Size = UDim2.new(1, -26, 1, 0)
sTxt.Position = UDim2.new(0, 24, 0, 0)
sTxt.BackgroundTransparency = 1
sTxt.Text = "SPAM: OFF"
sTxt.TextColor3 = Color3.fromRGB(255, 80, 80)
sTxt.Font = Enum.Font.GothamBold
sTxt.TextSize = 12
sTxt.TextXAlignment = Enum.TextXAlignment.Left
sTxt.ZIndex = 21
sTxt.Parent = SpamIcon

local function UpdSpam()
    sDot.BackgroundColor3 = SpamEnabled and Color3.fromRGB(0, 255, 80) or Color3.fromRGB(255, 50, 50)
    sTxt.Text = SpamEnabled and "SPAM: ON" or "SPAM: OFF"
    sTxt.TextColor3 = SpamEnabled and Color3.fromRGB(0, 255, 80) or Color3.fromRGB(255, 80, 80)
end

-- HUD
local HUD = Instance.new("Frame")
HUD.Size = UDim2.new(0, 260, 0, 28)
HUD.Position = UDim2.new(0, 10, 0, 10)
HUD.BackgroundColor3 = Color3.fromRGB(12, 12, 18)
HUD.BorderSizePixel = 0
HUD.Visible = false
HUD.ZIndex = 15
HUD.Active = true
HUD.Parent = ScreenGui

local hS = Instance.new("UIStroke", HUD)
hS.Color = AccentColor
RegAccent(hS, "Color")
MakeDraggable(HUD, HUD)

local hudWM = Instance.new("TextLabel")
hudWM.Size = UDim2.new(0, 100, 1, 0)
hudWM.Position = UDim2.new(0, 8, 0, 0)
hudWM.BackgroundTransparency = 1
hudWM.Text = "Zyghok Script"
hudWM.TextColor3 = AccentColor
hudWM.Font = Enum.Font.GothamBold
hudWM.TextSize = 11
hudWM.TextXAlignment = Enum.TextXAlignment.Left
hudWM.ZIndex = 16
hudWM.Parent = HUD
RegAccent(hudWM, "TextColor3")

local hudSep = Instance.new("Frame")
hudSep.Size = UDim2.new(0, 1, 0, 16)
hudSep.Position = UDim2.new(0, 112, 0.5, -8)
hudSep.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
hudSep.BorderSizePixel = 0
hudSep.ZIndex = 16
hudSep.Parent = HUD

local hudStats = Instance.new("TextLabel")
hudStats.Size = UDim2.new(1, -120, 1, 0)
hudStats.Position = UDim2.new(0, 120, 0, 0)
hudStats.BackgroundTransparency = 1
hudStats.Text = "FPS: -- | Ping: --"
hudStats.TextColor3 = Color3.fromRGB(150, 150, 180)
hudStats.Font = Enum.Font.Code
hudStats.TextSize = 10
hudStats.TextXAlignment = Enum.TextXAlignment.Left
hudStats.ZIndex = 16
hudStats.Parent = HUD
-- ═══════════════════════════════════════════
--  AUTO PARRY — ПРЕДИКТ + РЕЖИМ НАПРАВЛЕНИЯ МЯЧА
-- ═══════════════════════════════════════════

-- Направление мяча после удара (НЕ поворачивает игрока)
local function GetParryDirection(hrp)
    if ParryMode == "Random" then
        -- Случайное направление: иногда вверх, иногда в сторону
        local r = math.random(1, 10)
        if r <= 3 then
            -- Вверх
            return Vector3.new(math.random(-5, 5) / 10, 1, math.random(-5, 5) / 10).Unit
        else
            -- Случайное горизонтальное
            local angle = math.rad(math.random(0, 360))
            return Vector3.new(math.cos(angle), math.random(0, 3) / 10, math.sin(angle)).Unit
        end

    elseif ParryMode == "Nearest" then
        -- К ближайшему игроку
        local nearest, nearDist = nil, 9999
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= LocalPlayer and p.Character then
                local h = p.Character:FindFirstChild("HumanoidRootPart")
                if h then
                    local d = (h.Position - hrp.Position).Magnitude
                    if d < nearDist then nearest = h; nearDist = d end
                end
            end
        end
        if nearest then
            return (nearest.Position - hrp.Position).Unit
        end
        return Vector3.new(0, 0, 1)

    elseif ParryMode == "Cursor" then
        -- Куда мышка смотрит
        local hit = Mouse.Hit
        if hit then
            return (hit.Position - hrp.Position).Unit
        end
        return Vector3.new(0, 0, 1)

    elseif ParryMode == "Up" then
        -- Всегда вверх
        return Vector3.new(0, 1, 0)
    end

    return Vector3.new(0, 1, 0)
end

local function F_AutoParry(on)
    AutoParryOn = on
    if on then
        local wasTargeting = false
        local didParry = false

        Conns["ap"] = RunService.Heartbeat:Connect(function()
            if not AutoParryOn then return end
            local char = LocalPlayer.Character
            if not char then return end
            local hrp = char:FindFirstChild("HumanoidRootPart")
            if not hrp then return end
            local ball = FindBall()
            if not ball then didParry = false; wasTargeting = false; return end

            pcall(function()
                local bPos = ball.Position
                local pPos = hrp.Position
                local bVel = ball.Velocity
                local speed = bVel.Magnitude
                local dist = (bPos - pPos).Magnitude

                if speed < 1 then didParry = false; wasTargeting = false; return end

                local dirToMe = (pPos - bPos).Unit
                local bDir = bVel.Unit
                local dot = dirToMe:Dot(bDir)
                local targeting = dot > 0.1

                -- Мяч перестал лететь к нам — сброс
                if not targeting and wasTargeting then
                    didParry = false
                    wasTargeting = false
                    return
                end
                if not targeting then wasTargeting = false; return end

                wasTargeting = true
                if didParry then return end

                -- Скорость сближения
                local closingSpeed = bVel:Dot(dirToMe)
                local timeToHit = 999
                if closingSpeed > 0 then timeToHit = dist / closingSpeed end

                -- РАННЕЕ НАЖАТИЕ: чем быстрее мяч, тем раньше
                local earlyTime
                if speed < 80 then earlyTime = 0.3
                elseif speed < 150 then earlyTime = 0.45
                elseif speed < 300 then earlyTime = 0.6
                elseif speed < 500 then earlyTime = 0.8
                else earlyTime = 1.0 end

                -- Дистанция
                local parryDist
                if speed < 80 then parryDist = 20
                elseif speed < 150 then parryDist = 35
                elseif speed < 300 then parryDist = 50
                elseif speed < 500 then parryDist = 70
                else parryDist = 90 end

                -- Предсказание
                local lookAhead = math.min(timeToHit, 0.15)
                local predPos = bPos + bVel * lookAhead
                local predDist = (predPos - pPos).Magnitude

                local shouldParry = false

                if timeToHit < earlyTime and timeToHit > 0 then shouldParry = true end
                if dist < parryDist and predDist < dist then shouldParry = true end
                if dist < 10 then shouldParry = true end
                if predDist < 8 and speed > 10 then shouldParry = true end

                if shouldParry then
                    didParry = true

                    -- Направление мяча после удара через velocity
                    local parryDir = GetParryDirection(hrp)
                    pcall(function()
                        ball.Velocity = parryDir * speed * 1.2
                    end)

                    -- Удар
                    local tool = char:FindFirstChildOfClass("Tool")
                    if tool then tool:Activate() end
                    pcall(function()
                        VirtualInputManager:SendMouseButtonEvent(0, 0, 0, true, game, 1)
                        task.defer(function()
                            VirtualInputManager:SendMouseButtonEvent(0, 0, 0, false, game, 1)
                        end)
                    end)
                end
            end)
        end)
    else
        if Conns["ap"] then Conns["ap"]:Disconnect(); Conns["ap"] = nil end
    end
end

-- ═══════════════════════════════════════════
--  COMBAT ФУНКЦИИ
-- ═══════════════════════════════════════════
local function F_Spam(on)
    ManualSpamActive = on; SpamIcon.Visible = on
    if on then
        SpamEnabled = false; UpdSpam()
        Conns["st"] = UserInputService.InputBegan:Connect(function(i, g)
            if g or not ManualSpamActive then return end
            if i.KeyCode == Enum.KeyCode.E then SpamEnabled = not SpamEnabled; UpdSpam() end
        end)
        Conns["sl"] = RunService.Heartbeat:Connect(function()
            if not SpamEnabled then return end
            pcall(function()
                local c = LocalPlayer.Character
                if c then local t = c:FindFirstChildOfClass("Tool"); if t then t:Activate() end end
                VirtualInputManager:SendMouseButtonEvent(0, 0, 0, true, game, 1)
                VirtualInputManager:SendMouseButtonEvent(0, 0, 0, false, game, 1)
            end)
        end)
    else
        SpamEnabled = false; SpamIcon.Visible = false
        if Conns["st"] then Conns["st"]:Disconnect(); Conns["st"] = nil end
        if Conns["sl"] then Conns["sl"]:Disconnect(); Conns["sl"] = nil end
    end
end

-- ═══════════════════════════════════════════
--  MOMENT ФУНКЦИИ (расширенные для Blade Ball)
-- ═══════════════════════════════════════════
local function F_InfJump(on)
    if on then
        Conns["ij"] = UserInputService.JumpRequest:Connect(function()
            pcall(function()
                local h = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
                if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
            end)
        end)
    else
        if Conns["ij"] then Conns["ij"]:Disconnect(); Conns["ij"] = nil end
    end
end

local function F_Speed(on)
    SpeedOn = on
    if on then
        Conns["sp"] = RunService.Heartbeat:Connect(function()
            pcall(function()
                local h = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
                if h then h.WalkSpeed = SpeedValue end
            end)
        end)
    else
        if Conns["sp"] then Conns["sp"]:Disconnect(); Conns["sp"] = nil end
        pcall(function()
            local h = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
            if h then h.WalkSpeed = 16 end
        end)
    end
end

local function F_ClickTP(on)
    ClickTPActive = on
    if on then
        Conns["ct"] = Mouse.Button1Down:Connect(function()
            if not ClickTPActive then return end
            pcall(function()
                local mp = UserInputService:GetMouseLocation()
                local a = Main.AbsolutePosition; local s = Main.AbsoluteSize
                if Main.Visible and mp.X >= a.X and mp.X <= a.X + s.X and mp.Y >= a.Y and mp.Y <= a.Y + s.Y then return end
                local c = LocalPlayer.Character; if not c then return end
                local h = c:FindFirstChild("HumanoidRootPart"); if not h then return end
                if Mouse.Hit then h.CFrame = CFrame.new(Mouse.Hit.Position + Vector3.new(0, 4, 0)) end
            end)
        end)
    else
        if Conns["ct"] then Conns["ct"]:Disconnect(); Conns["ct"] = nil end
    end
end

local function F_Gravity(on)
    workspace.Gravity = on and 80 or 196.2
end

-- Авто-респавн
local function F_AutoRespawn(on)
    if on then
        Conns["ar"] = LocalPlayer.CharacterAdded:Connect(function(char)
            task.wait(0.5)
            pcall(function()
                local hum = char:FindFirstChildOfClass("Humanoid")
                if hum then hum.Health = 0 end
            end)
        end)
    else
        if Conns["ar"] then Conns["ar"]:Disconnect(); Conns["ar"] = nil end
    end
end

-- Авто-прыжок
local function F_AutoJump(on)
    if on then
        Conns["aj"] = RunService.Heartbeat:Connect(function()
            pcall(function()
                local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
                if hum then hum.Jump = true end
            end)
        end)
    else
        if Conns["aj"] then Conns["aj"]:Disconnect(); Conns["aj"] = nil end
    end
end

-- Anti AFK
local function F_AntiAFK(on)
    if on then
        Conns["afk"] = LocalPlayer.Idled:Connect(function()
            pcall(function()
                VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.Space, false, game)
                task.wait(0.1)
                VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.Space, false, game)
            end)
        end)
    else
        if Conns["afk"] then Conns["afk"]:Disconnect(); Conns["afk"] = nil end
    end
end

-- ═══════════════════════════════════════════
--  WORLD ФУНКЦИИ (расширенная оптимизация)
-- ═══════════════════════════════════════════
local function F_Shadows(on)
    if on then
        Lighting.GlobalShadows = false
        Lighting.FogEnd = 9e9; Lighting.FogStart = 9e9
        Lighting.EnvironmentDiffuseScale = 0
        Lighting.EnvironmentSpecularScale = 0
        for _, v in pairs(Lighting:GetChildren()) do
            pcall(function()
                if v:IsA("BloomEffect") or v:IsA("BlurEffect") or v:IsA("DepthOfFieldEffect") or
                   v:IsA("SunRaysEffect") or v:IsA("Atmosphere") or v:IsA("ColorCorrectionEffect") then
                    v.Enabled = false
                end
            end)
        end
        for _, v in pairs(workspace:GetDescendants()) do
            pcall(function() if v:IsA("Light") then v.Shadows = false end end)
        end
    else
        pcall(function()
            Lighting.GlobalShadows = OrigLight.GlobalShadows; Lighting.Brightness = OrigLight.Brightness
            Lighting.FogEnd = OrigLight.FogEnd; Lighting.FogStart = OrigLight.FogStart
            Lighting.Ambient = OrigLight.Ambient; Lighting.OutdoorAmbient = OrigLight.OutdoorAmbient
            Lighting.EnvironmentDiffuseScale = OrigLight.EnvDiff
            Lighting.EnvironmentSpecularScale = OrigLight.EnvSpec
        end)
        for o, w in pairs(OrigEffects) do pcall(function() o.Enabled = w end) end
    end
end

local function F_Textures(on)
    if on then
        local function s(v)
            pcall(function()
                if v:IsA("Texture") or v:IsA("Decal") then v.Transparency = 1 end
                if v:IsA("BasePart") then v.Material = Enum.Material.SmoothPlastic end
                if v:IsA("MeshPart") then v.Material = Enum.Material.SmoothPlastic; v.TextureID = "" end
                if v:IsA("SpecialMesh") then v.TextureId = "" end
                if v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Beam") or
                   v:IsA("Fire") or v:IsA("Smoke") or v:IsA("Sparkles") then v.Enabled = false end
            end)
        end
        for _, v in pairs(workspace:GetDescendants()) do s(v) end
        Conns["tex"] = workspace.DescendantAdded:Connect(function(v) task.wait() s(v) end)
    else
        if Conns["tex"] then Conns["tex"]:Disconnect(); Conns["tex"] = nil end
    end
end

local function F_Map(on)
    if on then
        for _, v in pairs(workspace:GetDescendants()) do
            pcall(function()
                if not (v:IsA("BasePart") or v:IsA("UnionOperation")) or not v.Anchored then return end
                for _, p in pairs(Players:GetPlayers()) do
                    if p.Character and v:IsDescendantOf(p.Character) then return end
                end
                local fl = v.Size.Y < 6 and (v.Size.X > 18 or v.Size.Z > 18)
                table.insert(RemovedMapParts, {P = v, T = v.Transparency, C = v.CanCollide, M = v.Material, Co = v.Color})
                if fl then
                    v.Transparency = 0.85; v.CanCollide = true
                    v.Material = Enum.Material.SmoothPlastic; v.Color = Color3.fromRGB(20, 20, 30)
                else
                    v.Transparency = 1; v.CanCollide = false
                end
            end)
        end
    else
        for _, d in pairs(RemovedMapParts) do
            pcall(function() d.P.Transparency = d.T; d.P.CanCollide = d.C; d.P.Material = d.M; d.P.Color = d.Co end)
        end
        RemovedMapParts = {}
    end
end

local function F_BallFX(on)
    BallEffectsOn = on
    if on then
        local function clean()
            local ball = FindBall(); if not ball then return end
            local items = {}
            if ball:IsA("Model") then items = ball:GetDescendants()
            else table.insert(items, ball); for _, d in pairs(ball:GetDescendants()) do table.insert(items, d) end end
            for _, v in pairs(items) do
                pcall(function()
                    if v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Beam") or v:IsA("Fire") or v:IsA("Smoke") or
                       v:IsA("Sparkles") or v:IsA("Light") or v:IsA("Highlight") or v:IsA("BillboardGui") or v:IsA("SurfaceGui") then
                        if not BallOriginalData[v] then BallOriginalData[v] = {t = "e", v = v.Enabled} end
                        v.Enabled = false
                    end
                    if v:IsA("BasePart") or v:IsA("MeshPart") then
                        if not BallOriginalData[v] then BallOriginalData[v] = {t = "v", c = v.Color, m = v.Material, tr = v.Transparency} end
                        v.Color = Color3.fromRGB(255, 30, 30)
                        v.Material = Enum.Material.SmoothPlastic
                        v.Transparency = 0
                    end
                end)
            end
        end
        clean()
        Conns["ba"] = workspace.DescendantAdded:Connect(function() if BallEffectsOn then task.wait(0.1); clean() end end)
        task.spawn(function() while BallEffectsOn and Alive do clean(); task.wait(2) end end)
    else
        if Conns["ba"] then Conns["ba"]:Disconnect(); Conns["ba"] = nil end
        for o, d in pairs(BallOriginalData) do
            pcall(function()
                if d.t == "e" then o.Enabled = d.v end
                if d.t == "v" then o.Color = d.c; o.Material = d.m; o.Transparency = d.tr end
            end)
        end
        BallOriginalData = {}
    end
end

local function F_SwordFX(on)
    SwordEffectsOn = on
    if on then
        Conns["sw"] = workspace.DescendantAdded:Connect(function(v)
            if not SwordEffectsOn then return end; task.wait()
            pcall(function()
                local n = v.Name:lower()
                if n:find("slash") or n:find("swing") or n:find("hit") or n:find("effect") or n:find("vfx") or n:find("trail") then
                    if v:IsA("BasePart") or v:IsA("MeshPart") then v.Transparency = 1 end
                    if v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Beam") or v:IsA("Fire") or
                       v:IsA("Smoke") or v:IsA("Sparkles") or v:IsA("Light") then v.Enabled = false end
                end
            end)
        end)
    else
        if Conns["sw"] then Conns["sw"]:Disconnect(); Conns["sw"] = nil end
    end
end

-- Убрать звуки
local function F_NoSounds(on)
    if on then
        local function mute(v)
            pcall(function()
                if v:IsA("Sound") then v.Volume = 0 end
            end)
        end
        for _, v in pairs(workspace:GetDescendants()) do mute(v) end
        Conns["snd"] = workspace.DescendantAdded:Connect(function(v) task.wait() mute(v) end)
    else
        if Conns["snd"] then Conns["snd"]:Disconnect(); Conns["snd"] = nil end
    end
end

-- Низкое качество мешей
local function F_LowMesh(on)
    if on then
        for _, v in pairs(workspace:GetDescendants()) do
            pcall(function()
                if v:IsA("MeshPart") then v.RenderFidelity = Enum.RenderFidelity.Performance end
            end)
        end
        Conns["lm"] = workspace.DescendantAdded:Connect(function(v) task.wait()
            pcall(function() if v:IsA("MeshPart") then v.RenderFidelity = Enum.RenderFidelity.Performance end end)
        end)
    else
        if Conns["lm"] then Conns["lm"]:Disconnect(); Conns["lm"] = nil end
    end
end

-- ═══════════════════════════════════════════
--  VISUAL ФУНКЦИИ
-- ═══════════════════════════════════════════
local function F_Fullbright(on)
    if on then
        Lighting.Brightness = 3
        Lighting.Ambient = Color3.fromRGB(178, 178, 178)
        Lighting.OutdoorAmbient = Color3.fromRGB(178, 178, 178)
    else
        pcall(function()
            Lighting.Brightness = OrigLight.Brightness
            Lighting.Ambient = OrigLight.Ambient
            Lighting.OutdoorAmbient = OrigLight.OutdoorAmbient
        end)
    end
end

local hasDrawing = pcall(function() return Drawing.new end)
local function MkLine(c, th)
    if not hasDrawing then return nil end
    local ok, l = pcall(function()
        local x = Drawing.new("Line"); x.Visible = false; x.Color = c; x.Thickness = th; x.Transparency = 1; return x
    end)
    return ok and l or nil
end
local function W2S(p) local v, s = Camera:WorldToViewportPoint(p); return Vector2.new(v.X, v.Y), s end

local function F_BallTracer(on)
    BallTracerOn = on
    if on then
        if hasDrawing then BallTracerLine = MkLine(Color3.fromRGB(255, 30, 30), 2) end
        Conns["bt"] = RunService.RenderStepped:Connect(function()
            if not BallTracerOn then return end
            local ball = FindBall()
            if hasDrawing and BallTracerLine then
                local c = LocalPlayer.Character
                local h = c and c:FindFirstChild("HumanoidRootPart")
                if ball and ball.Parent and h then
                    local bs, bo = W2S(ball.Position)
                    local ps, po = W2S(h.Position)
                    if bo and po then BallTracerLine.From = ps; BallTracerLine.To = bs; BallTracerLine.Visible = true
                    else BallTracerLine.Visible = false end
                else BallTracerLine.Visible = false end
            end
        end)
    else
        if Conns["bt"] then Conns["bt"]:Disconnect(); Conns["bt"] = nil end
        if BallTracerLine then pcall(function() BallTracerLine:Remove() end); BallTracerLine = nil end
    end
end

local function F_PlayerTracers(on)
    PlayerTracerOn = on
    if on then
        Conns["pt"] = RunService.RenderStepped:Connect(function()
            if not PlayerTracerOn then return end
            local c = LocalPlayer.Character
            local mh = c and c:FindFirstChild("HumanoidRootPart"); if not mh then return end
            local ms, mo = W2S(mh.Position)
            if not mo then for _, l in pairs(TracerLines) do if l then l.Visible = false end end; return end
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= LocalPlayer and p.Character then
                    local h = p.Character:FindFirstChild("HumanoidRootPart")
                    if h and hasDrawing then
                        local k = "t" .. p.UserId
                        if not TracerLines[k] then TracerLines[k] = MkLine(AccentColor, 1.5) end
                        local l = TracerLines[k]
                        if l then
                            local sp, os = W2S(h.Position)
                            if os then l.From = ms; l.To = sp; l.Visible = true else l.Visible = false end
                        end
                    end
                end
            end
        end)
    else
        if Conns["pt"] then Conns["pt"]:Disconnect(); Conns["pt"] = nil end
        for _, l in pairs(TracerLines) do pcall(function() l:Remove() end) end; TracerLines = {}
    end
end

local function F_ESP(on)
    ESPOn = on
    if on then
        local function addESP(char, plr)
            pcall(function()
                local o = char:FindFirstChild("_HL"); if o then o:Destroy() end
                local ob = char:FindFirstChild("_EN"); if ob then ob:Destroy() end
                local h = Instance.new("Highlight"); h.Name = "_HL"; h.FillColor = AccentColor; h.FillTransparency = 0.6
                h.OutlineColor = Color3.fromRGB(255, 255, 255); h.OutlineTransparency = 0
                h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop; h.Parent = char
                table.insert(GlowHighlights, h)
                local head = char:FindFirstChild("Head")
                if head then
                    local bb = Instance.new("BillboardGui"); bb.Name = "_EN"; bb.Size = UDim2.new(0, 200, 0, 40)
                    bb.StudsOffset = Vector3.new(0, 3, 0); bb.AlwaysOnTop = true; bb.Adornee = head; bb.Parent = char
                    local nl = Instance.new("TextLabel"); nl.Size = UDim2.new(1, 0, 0.5, 0); nl.BackgroundTransparency = 1
                    nl.Text = plr.DisplayName; nl.TextColor3 = AccentColor; nl.Font = Enum.Font.GothamBold; nl.TextSize = 14
                    nl.TextStrokeTransparency = 0; nl.TextStrokeColor3 = Color3.fromRGB(0, 0, 0); nl.Parent = bb
                    local dl = Instance.new("TextLabel"); dl.Size = UDim2.new(1, 0, 0.5, 0); dl.Position = UDim2.new(0, 0, 0.5, 0)
                    dl.BackgroundTransparency = 1; dl.Text = ""; dl.TextColor3 = Color3.fromRGB(200, 200, 220)
                    dl.Font = Enum.Font.Code; dl.TextSize = 11; dl.TextStrokeTransparency = 0
                    dl.TextStrokeColor3 = Color3.fromRGB(0, 0, 0); dl.Parent = bb
                    table.insert(ESPBillboards, {bb = bb, dl = dl, plr = plr})
                end
            end)
        end
        for _, p in pairs(Players:GetPlayers()) do if p ~= LocalPlayer and p.Character then addESP(p.Character, p) end end
        for _, p in pairs(Players:GetPlayers()) do if p ~= LocalPlayer then
            Conns["e" .. p.UserId] = p.CharacterAdded:Connect(function(c) task.wait(0.5) addESP(c, p) end)
        end end
        Conns["ej"] = Players.PlayerAdded:Connect(function(p)
            Conns["e" .. p.UserId] = p.CharacterAdded:Connect(function(c) task.wait(0.5) addESP(c, p) end)
        end)
        Conns["ed"] = RunService.Heartbeat:Connect(function()
            if not ESPOn then return end
            local mC = LocalPlayer.Character; local mH = mC and mC:FindFirstChild("HumanoidRootPart")
            for _, d in pairs(ESPBillboards) do
                pcall(function()
                    if d.plr.Character and mH and d.dl.Parent then
                        local pH = d.plr.Character:FindFirstChild("HumanoidRootPart")
                        if pH then d.dl.Text = "[" .. math.floor((pH.Position - mH.Position).Magnitude) .. " studs]" end
                    end
                end)
            end
        end)
    else
        for _, h in pairs(GlowHighlights) do pcall(function() h:Destroy() end) end; GlowHighlights = {}
        for _, d in pairs(ESPBillboards) do pcall(function() d.bb:Destroy() end) end; ESPBillboards = {}
        for k, c in pairs(Conns) do
            if tostring(k):sub(1, 1) == "e" then pcall(function() c:Disconnect() end); Conns[k] = nil end
        end
    end
end

local function F_HUD(on)
    HUDActive = on; HUD.Visible = on
    if on then
        local fc2, lt2 = 0, tick()
        Conns["hd"] = RunService.Heartbeat:Connect(function()
            if not HUDActive then return end; fc2 = fc2 + 1
            if tick() - lt2 >= 0.5 then
                pcall(function()
                    local fps = math.floor(fc2 / (tick() - lt2))
                    local ping = math.floor(LocalPlayer:GetNetworkPing() * 1000)
                    hudStats.Text = "FPS: " .. fps .. " | Ping: " .. ping .. "ms"
                end)
                fc2 = 0; lt2 = tick()
            end
        end)
    else
        if Conns["hd"] then Conns["hd"]:Disconnect(); Conns["hd"] = nil end
    end
end

-- ═══════════════════════════════════════════
--  ТОГЛЫ
-- ═══════════════════════════════════════════

-- COMBAT
Tog(pCmb, "Auto Parry", "Предикт заранее по скорости", 1, F_AutoParry)
MakeSelector(pCmb, "Parry Mode", {"Random", "Nearest", "Cursor", "Up"}, "Random", 2, function(mode)
    ParryMode = mode
end)
Tog(pCmb, "Manual Spam", "E вкл/выкл", 3, F_Spam)

-- MOMENT
Tog(pMom, "Infinite Jump", "Беск. прыжок", 1, F_InfJump)
Tog(pMom, "Speed Boost", "Ускорение", 2, F_Speed)
MakeSlider(pMom, "Speed", 16, 100, 16, 3, function(v)
    SpeedValue = v
    if SpeedOn then
        pcall(function()
            local h = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
            if h then h.WalkSpeed = v end
        end)
    end
end)
Tog(pMom, "Click TP", "ЛКМ телепорт", 4, F_ClickTP)
Tog(pMom, "Low Gravity", "Низкая гравитация", 5, F_Gravity)
Tog(pMom, "Auto Respawn", "Мгновенный респавн", 6, F_AutoRespawn)
Tog(pMom, "Auto Jump", "Постоянный прыжок", 7, F_AutoJump)
Tog(pMom, "Anti AFK", "Не кикнет за AFK", 8, F_AntiAFK)

-- VISUAL
Tog(pVis, "Ball Tracer", "От тебя к мячу", 1, F_BallTracer)
Tog(pVis, "Player Tracers", "От тебя к игрокам", 2, F_PlayerTracers)
Tog(pVis, "ESP + Ники", "Ники + дистанция", 3, F_ESP)
Tog(pVis, "HUD", "Zyghok Script", 4, F_HUD)
Tog(pVis, "Fullbright", "Макс яркость", 5, F_Fullbright)

-- WORLD
Tog(pWorld, "Убрать тени", "Тени + эффекты", 1, F_Shadows)
Tog(pWorld, "Убрать текстуры", "SmoothPlastic", 2, F_Textures)
Tog(pWorld, "Убрать карту", "Пол остаётся", 3, F_Map)
Tog(pWorld, "Эффекты мяча", "Красный", 4, F_BallFX)
Tog(pWorld, "Эффекты мечей", "Без trail", 5, F_SwordFX)
Tog(pWorld, "Убрать звуки", "Все звуки выкл", 6, F_NoSounds)
Tog(pWorld, "Low Mesh", "Низкое качество мешей", 7, F_LowMesh)

-- THEMES
for i, th in pairs({
    {"Purple", Color3.fromRGB(120, 0, 255)}, {"Red", Color3.fromRGB(255, 30, 30)},
    {"Blue", Color3.fromRGB(0, 120, 255)}, {"Green", Color3.fromRGB(0, 200, 80)},
    {"Orange", Color3.fromRGB(255, 140, 0)}, {"Pink", Color3.fromRGB(255, 50, 150)},
    {"Cyan", Color3.fromRGB(0, 220, 220)}, {"White", Color3.fromRGB(200, 200, 200)},
    {"Gold", Color3.fromRGB(255, 200, 0)}, {"Lime", Color3.fromRGB(120, 255, 0)},
}) do
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1, 0, 0, 34)
    f.BackgroundColor3 = Color3.fromRGB(22, 22, 30)
    f.BorderSizePixel = 0
    f.LayoutOrder = i
    f.Parent = pTheme

    local cp = Instance.new("Frame")
    cp.Size = UDim2.new(0, 18, 0, 18)
    cp.Position = UDim2.new(0, 10, 0.5, -9)
    cp.BackgroundColor3 = th[2]
    cp.BorderSizePixel = 0
    cp.Parent = f

    local lb = Instance.new("TextLabel")
    lb.Size = UDim2.new(1, -80, 1, 0)
    lb.Position = UDim2.new(0, 36, 0, 0)
    lb.BackgroundTransparency = 1
    lb.Text = th[1]
    lb.TextColor3 = Color3.fromRGB(200, 200, 220)
    lb.Font = Enum.Font.GothamBold
    lb.TextSize = 11
    lb.TextXAlignment = Enum.TextXAlignment.Left
    lb.Parent = f

    local bt = Instance.new("TextButton")
    bt.Size = UDim2.new(0, 46, 0, 20)
    bt.Position = UDim2.new(1, -54, 0.5, -10)
    bt.BackgroundColor3 = th[2]
    bt.BorderSizePixel = 0
    bt.Text = "Apply"
    bt.TextColor3 = Color3.fromRGB(255, 255, 255)
    bt.Font = Enum.Font.GothamBold
    bt.TextSize = 9
    bt.AutoButtonColor = false
    bt.Parent = f

    bt.MouseButton1Click:Connect(function() SetTheme(th[2]) end)
    f.MouseEnter:Connect(function() f.BackgroundColor3 = Color3.fromRGB(26, 26, 36) end)
    f.MouseLeave:Connect(function() f.BackgroundColor3 = Color3.fromRGB(22, 22, 30) end)
end

-- FPS
local FLbl = Instance.new("TextLabel")
FLbl.Size = UDim2.new(0, 80, 0, 14)
FLbl.Position = UDim2.new(0, 10, 1, -18)
FLbl.BackgroundTransparency = 1
FLbl.Text = "FPS: --"
FLbl.TextColor3 = Color3.fromRGB(0, 200, 80)
FLbl.Font = Enum.Font.Code
FLbl.TextSize = 9
FLbl.TextXAlignment = Enum.TextXAlignment.Left
FLbl.Parent = Main

local fc, lt = 0, tick()
Conns["fp"] = RunService.Heartbeat:Connect(function()
    fc = fc + 1
    if tick() - lt >= 1 then
        pcall(function() FLbl.Text = "FPS: " .. fc end)
        fc = 0; lt = tick()
    end
end)

-- ЗАКРЫТИЕ
XBtn.MouseButton1Click:Connect(function()
    Alive = false
    for _, c in pairs(Conns) do pcall(function() c:Disconnect() end) end
    if BallTracerLine then pcall(function() BallTracerLine:Remove() end) end
    for _, l in pairs(TracerLines) do pcall(function() l:Remove() end) end
    pcall(function()
        Lighting.GlobalShadows = OrigLight.GlobalShadows; Lighting.Brightness = OrigLight.Brightness
        Lighting.FogEnd = OrigLight.FogEnd; Lighting.FogStart = OrigLight.FogStart
        Lighting.Ambient = OrigLight.Ambient; Lighting.OutdoorAmbient = OrigLight.OutdoorAmbient
        Lighting.EnvironmentDiffuseScale = OrigLight.EnvDiff
        Lighting.EnvironmentSpecularScale = OrigLight.EnvSpec
    end)
    for o, w in pairs(OrigEffects) do pcall(function() o.Enabled = w end) end
    for _, d in pairs(RemovedMapParts) do
        pcall(function() d.P.Transparency = d.T; d.P.CanCollide = d.C; d.P.Material = d.M; d.P.Color = d.Co end)
    end
    for _, h in pairs(GlowHighlights) do pcall(function() h:Destroy() end) end
    for _, d in pairs(ESPBillboards) do pcall(function() d.bb:Destroy() end) end
    for o, d in pairs(BallOriginalData) do
        pcall(function()
            if d.t == "e" then o.Enabled = d.v end
            if d.t == "v" then o.Color = d.c; o.Material = d.m; o.Transparency = d.tr end
        end)
    end
    workspace.Gravity = 196.2
    pcall(function()
        local h = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if h then h.WalkSpeed = 16 end
    end)
    pcall(function() ScreenGui:Destroy() end)
end)

Conns["cc"] = UserInputService.InputBegan:Connect(function(i, g)
    if g then return end
    if i.KeyCode == Enum.KeyCode.LeftControl then Main.Visible = not Main.Visible end
end)

print("[Zyghok 0.1 | Blade Ball] Loaded!")
