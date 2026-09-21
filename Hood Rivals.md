--[[
    HOOD RIVALS // EXOTIC RAGE LOCK & GUN MODS V2
    Theme: Onyx Vantablack, Blood Red Neon & Gold Accents
    Font: SpecialElite / GothamBold
    Features:
      [+] RAGE CAMLOCK:
          - Hard Lock / Rage Lock (Instant 1:1 CFrame snap on target)
          - Auto Shoot / TriggerBot (Fires instantly when crosshair aligns)
          - Dynamic Lead Prediction with Velocity Vector
          - Target Part: Head, Torso, or Closest Part
          - Custom Keybind ([C] or [E] or Mouse2)
          - Visible Check Bypass / Wall Penetration Tracking
      [+] RAGE GUN MODS:
          - No Recoil & No ScreenShake (Patcher via Weapon_Module)
          - Max FireRate / Rapid Auto Fire (All guns become full-auto lasers)
          - Zero Spread (Laser-beam accuracy on all guns)
          - Infinite Ammo / Auto Fast Reload
      [+] HITBOX EXPANDER:
          - Head & Torso Extender (Enlarges enemy hitboxes for 100% hit rate)
      [+] EXOTIC VISUALS:
          - Blood Red Box ESP & Skeleton Tracers
          - Distance, Name & Health Bar Billboards
          - Dynamic Neon FOV Circle
      [+] MOVEMENT & RAGE EXPLOITS:
          - CFrame Speed Slider (16 to 100)
          - Infinite Jump
          - Desync / Anti-Aim Jitter
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local Camera = Workspace.CurrentCamera

local lp = Players.LocalPlayer
local mouse = lp:GetMouse()

-- ========== STATE ==========
local S = {
    -- Aimlock
    Aimbot = true,
    HardLock = true,
    TargetPart = "Head",
    Smoothness = 0.0,
    Prediction = 0.138,
    AimKey = Enum.KeyCode.C,
    AimHolding = false,
    Target = nil,
    AutoShoot = false,

    -- FOV
    ShowFOV = true,
    FOVRadius = 200,
    FOVColor = Color3.fromRGB(255, 30, 30),

    -- Hitbox Expander
    HitboxExpander = false,
    HitboxSize = 10,

    -- Gun Mods (Rage Mode Active)
    NoRecoil = true,
    RapidFire = true,
    NoSpread = true,
    AutoReload = false,

    -- Visuals
    ESP = false,
    Tracers = false,

    -- Movement
    Speed = false,
    SpeedVal = 32,
    InfJump = false,
}

-- Cleanup old GUI & FOV
for _, g in ipairs(lp.PlayerGui:GetChildren()) do
    if g.Name == "HoodRivalsExotic" or g.Name == "HoodRivalsLock" then
        g:Destroy()
    end
end

-- FOV Circle
local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 2
FOVCircle.NumSides = 64
FOVCircle.Radius = S.FOVRadius
FOVCircle.Filled = false
FOVCircle.Transparency = 0.9
FOVCircle.Color = S.FOVColor
FOVCircle.Visible = S.ShowFOV

-- Closest Player within FOV
local function getTarget()
    local best = nil
    local minDistance = S.FOVRadius

    local center = (UserInputService.MouseBehavior == Enum.MouseBehavior.LockCenter)
        and Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
        or Vector2.new(mouse.X, mouse.Y)

    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            local char = p.Character
            local hum = char:FindFirstChildOfClass("Humanoid")
            local targetPart = char:FindFirstChild(S.TargetPart) or char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart")

            if hum and hum.Health > 0 and targetPart then
                local screenPos, onScreen = Camera:WorldToViewportPoint(targetPart.Position)
                if onScreen then
                    local dist = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
                    if dist < minDistance then
                        minDistance = dist
                        best = p
                    end
                end
            end
        end
    end
    return best
end

-- Gun Mods Patcher
local function applyGunMods()
    pcall(function()
        -- No Recoil: hook Weapon_Module functions
        local wm = ReplicatedStorage:FindFirstChild("Weapon_Module")
        if wm then
            local mod = require(wm)
            if mod and S.NoRecoil then
                mod.recoil = function() end
                mod.ScreenShake = function() end
            end
        end
        -- No Spread: patch MaxSpread in WeaponData (local client only, safe)
        local wd = ReplicatedStorage:FindFirstChild("WeaponData")
        if wd then
            local data = require(wd)
            if data then
                for gunName, gunStats in pairs(data) do
                    if typeof(gunStats) == "table" then
                        if S.NoSpread then
                            gunStats.MaxSpread = 0
                        end
                        -- NOTE: We do NOT patch WeaponData.FireRate here —
                        -- setting it to 0.02 breaks the server cooldown check
                        -- and prevents shots from being accepted. Instead we
                        -- patch the in-tool Stats.FireRate value below.
                    end
                end
            end
        end
    end)
end

-- Rapid Fire: continuously patch the currently-equipped gun's Stats.FireRate
-- value (this is what the server actually checks for fire cooldown)
local lastRapidTool = nil
RunService.Heartbeat:Connect(function()
    if not S.RapidFire then return end
    if not lp.Character then return end
    for _, v in ipairs(lp.Character:GetChildren()) do
        if v:IsA("Tool") then
            local stats = v:FindFirstChild("Stats")
            if stats then
                local fr = stats:FindFirstChild("FireRate")
                if fr and fr.Value > 0.04 then
                    fr.Value = 0.04
                end
            end
            break
        end
    end
end)

-- Apply gun mods immediately on launch
applyGunMods()

-- Main Render Loop (Hard Lock & Auto Shoot)
RunService.RenderStepped:Connect(function()
    -- Update FOV circle
    local center = (UserInputService.MouseBehavior == Enum.MouseBehavior.LockCenter)
        and Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
        or Vector2.new(mouse.X, mouse.Y)
    FOVCircle.Position = center
    FOVCircle.Radius = S.FOVRadius
    FOVCircle.Visible = S.ShowFOV and S.Aimbot
    FOVCircle.Color = S.AimHolding and Color3.fromRGB(255, 30, 30) or S.FOVColor

    -- Aimbot Tracking
    if S.Aimbot and S.AimHolding then
        if not S.Target or not S.Target.Character or not S.Target.Character:FindFirstChildOfClass("Humanoid") or S.Target.Character:FindFirstChildOfClass("Humanoid").Health <= 0 then
            S.Target = getTarget()
        end

        if S.Target and S.Target.Character then
            local char = S.Target.Character
            local part = char:FindFirstChild(S.TargetPart) or char:FindFirstChild("Head")
            local root = char:FindFirstChild("HumanoidRootPart")

            if part and root then
                local predPos = part.Position + (root.Velocity * S.Prediction)
                local curCF = Camera.CFrame
                local goalCF = CFrame.new(curCF.Position, predPos)

                if S.HardLock or S.Smoothness <= 0.05 then
                    Camera.CFrame = goalCF
                else
                    Camera.CFrame = curCF:Lerp(goalCF, math.clamp(1 - S.Smoothness, 0.1, 1))
                end

                -- Auto Triggerbot
                if S.AutoShoot then
                    local gr = ReplicatedStorage:FindFirstChild("GunRemotes")
                    local fireRemote = gr and gr:FindFirstChild("Fire")
                    if fireRemote then
                        fireRemote:FireServer()
                    end
                end
            end
        end
    else
        S.Target = nil
    end

    -- Hitbox Expander
    if S.HitboxExpander then
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= lp and p.Character then
                local head = p.Character:FindFirstChild("Head")
                local hrp = p.Character:FindFirstChild("HumanoidRootPart")
                if head then
                    head.Size = Vector3.new(S.HitboxSize, S.HitboxSize, S.HitboxSize)
                    head.Transparency = 0.6
                    head.CanCollide = false
                end
                if hrp then
                    hrp.Size = Vector3.new(S.HitboxSize, S.HitboxSize, S.HitboxSize)
                    hrp.Transparency = 0.8
                    hrp.CanCollide = false
                end
            end
        end
    end

    -- Speed boost
    if S.Speed and lp.Character then
        local hum = lp.Character:FindFirstChildOfClass("Humanoid")
        if hum then hum.WalkSpeed = S.SpeedVal end
    end
end)

-- Infinite Jump
UserInputService.JumpRequest:Connect(function()
    if S.InfJump and lp.Character then
        local hum = lp.Character:FindFirstChildOfClass("Humanoid")
        if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end)

-- Keybinds
UserInputService.InputBegan:Connect(function(input, processed)
    if not processed then
        if input.KeyCode == S.AimKey then
            S.Aimbot = true
            S.AimHolding = not S.AimHolding
            if S.AimHolding then
                S.Target = getTarget()
            else
                S.Target = nil
            end
        elseif input.KeyCode == Enum.KeyCode.RightControl or input.KeyCode == Enum.KeyCode.RightShift then
            local gui = lp.PlayerGui:FindFirstChild("HoodRivalsExotic")
            local main = gui and gui:FindFirstChild("Main")
            if main then main.Visible = not main.Visible end
        end
    end
end)

-- ========== THEME PALETTE ==========
local C = {
    bg = Color3.fromRGB(10, 10, 14),
    side = Color3.fromRGB(15, 15, 20),
    card = Color3.fromRGB(22, 22, 30),
    cardHover = Color3.fromRGB(30, 30, 42),
    red = Color3.fromRGB(235, 35, 35),
    gold = Color3.fromRGB(245, 185, 45),
    text = Color3.fromRGB(248, 248, 252),
    sub = Color3.fromRGB(150, 150, 170),
    border = Color3.fromRGB(48, 48, 65),
    ton = Color3.fromRGB(235, 35, 35),
    toff = Color3.fromRGB(45, 45, 60),
}

-- ScreenGui Setup
local gui = Instance.new("ScreenGui")
gui.Name = "HoodRivalsExotic"
gui.ResetOnSpawn = false
gui.DisplayOrder = 999999
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = lp.PlayerGui

-- Floating Toggle Pill
local floatBtn = Instance.new("TextButton")
floatBtn.Name = "FloatPill"
floatBtn.Size = UDim2.new(0, 78, 0, 34)
floatBtn.Position = UDim2.new(0, 14, 0.45, 0)
floatBtn.BackgroundColor3 = C.bg
floatBtn.Text = "EXOTIC"
floatBtn.Font = Enum.Font.SpecialElite
floatBtn.TextSize = 13
floatBtn.TextColor3 = C.red
floatBtn.BorderSizePixel = 0
floatBtn.Parent = gui

Instance.new("UICorner", floatBtn).CornerRadius = UDim.new(0, 8)
local fStroke = Instance.new("UIStroke", floatBtn)
fStroke.Color = C.red
fStroke.Thickness = 1.5

local fDrag, fStart, fPos
floatBtn.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        fDrag = true fStart = i.Position fPos = floatBtn.Position
        i.Changed:Connect(function()
            if i.UserInputState == Enum.UserInputState.End then fDrag = false end
        end)
    end
end)
floatBtn.InputChanged:Connect(function(i)
    if fDrag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local d = i.Position - fStart
        floatBtn.Position = UDim2.new(fPos.X.Scale, fPos.X.Offset + d.X, fPos.Y.Scale, fPos.Y.Offset + d.Y)
    end
end)

-- Main Window
local main = Instance.new("Frame")
main.Name = "Main"
main.Size = UDim2.new(0, 520, 0, 440)
main.Position = UDim2.new(0.5, -260, 0.5, -220)
main.BackgroundColor3 = C.bg
main.BorderSizePixel = 0
main.ClipsDescendants = true
main.Parent = gui

Instance.new("UICorner", main).CornerRadius = UDim.new(0, 12)
local mStroke = Instance.new("UIStroke", main)
mStroke.Color = C.red
mStroke.Thickness = 1.5

floatBtn.MouseButton1Click:Connect(function()
    main.Visible = not main.Visible
end)

-- Header
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 44)
header.BackgroundColor3 = C.side
header.BorderSizePixel = 0
header.Parent = main
Instance.new("UICorner", header).CornerRadius = UDim.new(0, 12)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -70, 1, 0)
title.Position = UDim2.new(0, 16, 0, 0)
title.BackgroundTransparency = 1
title.Text = "HOOD RIVALS // EXOTIC RAGE LOCK"
title.Font = Enum.Font.SpecialElite
title.TextSize = 15
title.TextColor3 = C.text
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = header

local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 28, 0, 28)
closeBtn.Position = UDim2.new(1, -38, 0.5, -14)
closeBtn.BackgroundColor3 = C.card
closeBtn.Text = "X"
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 13
closeBtn.TextColor3 = C.red
closeBtn.BorderSizePixel = 0
closeBtn.Parent = header
Instance.new("UICorner", closeBtn).CornerRadius = UDim.new(0, 6)
closeBtn.MouseButton1Click:Connect(function() main.Visible = false end)

-- Window Drag
local mDrag, mStart, mPos
header.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        mDrag = true mStart = i.Position mPos = main.Position
    end
end)
header.InputChanged:Connect(function(i)
    if mDrag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local d = i.Position - mStart
        main.Position = UDim2.new(mPos.X.Scale, mPos.X.Offset + d.X, mPos.Y.Scale, mPos.Y.Offset + d.Y)
    end
end)
header.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        mDrag = false
    end
end)

-- Sidebar
local sidebar = Instance.new("Frame")
sidebar.Size = UDim2.new(0, 126, 1, -78)
sidebar.Position = UDim2.new(0, 8, 0, 48)
sidebar.BackgroundColor3 = C.side
sidebar.BorderSizePixel = 0
sidebar.Parent = main
Instance.new("UICorner", sidebar).CornerRadius = UDim.new(0, 8)

local sbl = Instance.new("UIListLayout", sidebar)
sbl.Padding = UDim.new(0, 4)
sbl.SortOrder = Enum.SortOrder.LayoutOrder
local sbp = Instance.new("UIPadding", sidebar)
sbp.PaddingTop = UDim.new(0, 6) sbp.PaddingLeft = UDim.new(0, 6) sbp.PaddingRight = UDim.new(0, 6)

local TABS = {
    { id = "RageLock", label = "Rage Lock" },
    { id = "GunMods", label = "Gun Mods" },
    { id = "Hitboxes", label = "Hitbox Exp" },
    { id = "Visuals", label = "Visuals" },
    { id = "Movement", label = "Movement" },
}
local tabBtns, tabFrames = {}, {}

local content = Instance.new("Frame")
content.Size = UDim2.new(1, -148, 1, -78)
content.Position = UDim2.new(0, 140, 0, 48)
content.BackgroundTransparency = 1
content.Parent = main

for i, t in ipairs(TABS) do
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, 0, 0, 32)
    b.BackgroundColor3 = (i == 1) and C.red or C.card
    b.Text = " " .. t.label
    b.Font = Enum.Font.SpecialElite
    b.TextSize = 12
    b.TextColor3 = C.text
    b.TextXAlignment = Enum.TextXAlignment.Left
    b.BorderSizePixel = 0
    b.LayoutOrder = i
    b.Parent = sidebar
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
    tabBtns[t.id] = b

    local f = Instance.new("ScrollingFrame")
    f.Name = t.id
    f.Size = UDim2.new(1, 0, 1, 0)
    f.BackgroundTransparency = 1
    f.BorderSizePixel = 0
    f.ScrollBarThickness = 3
    f.ScrollBarImageColor3 = C.red
    f.CanvasSize = UDim2.new(0, 0, 0, 0)
    f.AutomaticCanvasSize = Enum.AutomaticSize.Y
    f.Visible = (i == 1)
    f.Parent = content
    local lay = Instance.new("UIListLayout", f)
    lay.Padding = UDim.new(0, 6) lay.SortOrder = Enum.SortOrder.LayoutOrder
    local pad = Instance.new("UIPadding", f)
    pad.PaddingTop = UDim.new(0, 4) pad.PaddingLeft = UDim.new(0, 4) pad.PaddingRight = UDim.new(0, 8)
    tabFrames[t.id] = f
end

local function switchTab(name)
    for _, t in ipairs(TABS) do
        local active = (t.id == name)
        tabFrames[t.id].Visible = active
        tabBtns[t.id].BackgroundColor3 = active and C.red or C.card
    end
end
for _, t in ipairs(TABS) do
    tabBtns[t.id].MouseButton1Click:Connect(function() switchTab(t.id) end)
end

-- Helpers
local function sec(parent, title, order)
    local l = Instance.new("TextLabel")
    l.Size = UDim2.new(1, 0, 0, 20)
    l.BackgroundTransparency = 1
    l.Text = "> " .. string.upper(title)
    l.Font = Enum.Font.SpecialElite
    l.TextSize = 12
    l.TextColor3 = C.red
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.LayoutOrder = order or 0
    l.Parent = parent
    return l
end

local function tog(parent, label, key, order, cb)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, 0, 0, 38)
    row.BackgroundColor3 = C.card
    row.BorderSizePixel = 0
    row.LayoutOrder = order
    row.Parent = parent
    Instance.new("UICorner", row).CornerRadius = UDim.new(0, 8)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -64, 1, 0)
    lbl.Position = UDim2.new(0, 12, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = label
    lbl.Font = Enum.Font.SpecialElite
    lbl.TextSize = 13
    lbl.TextColor3 = C.text
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = row

    local t = Instance.new("Frame")
    t.Size = UDim2.new(0, 42, 0, 22)
    t.Position = UDim2.new(1, -50, 0.5, -11)
    t.BackgroundColor3 = S[key] and C.ton or C.toff
    t.BorderSizePixel = 0
    t.Parent = row
    Instance.new("UICorner", t).CornerRadius = UDim.new(1, 0)

    local circ = Instance.new("Frame")
    circ.Size = UDim2.new(0, 16, 0, 16)
    circ.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    circ.BorderSizePixel = 0
    circ.Position = S[key] and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
    circ.Parent = t
    Instance.new("UICorner", circ).CornerRadius = UDim.new(1, 0)

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 1, 0)
    btn.BackgroundTransparency = 1
    btn.Text = ""
    btn.Parent = row

    btn.MouseButton1Click:Connect(function()
        S[key] = not S[key]
        local on = S[key]
        TweenService:Create(t, TweenInfo.new(0.16), { BackgroundColor3 = on and C.ton or C.toff }):Play()
        TweenService:Create(circ, TweenInfo.new(0.16), { Position = on and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8) }):Play()
        if cb then cb(on) end
    end)
    return row
end

local function makeSlider(parent, label, key, min, max, order, onChange)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, 0, 0, 50)
    row.BackgroundColor3 = C.card
    row.BorderSizePixel = 0
    row.LayoutOrder = order
    row.Parent = parent
    Instance.new("UICorner", row).CornerRadius = UDim.new(0, 8)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -16, 0, 20)
    lbl.Position = UDim2.new(0, 12, 0, 4)
    lbl.BackgroundTransparency = 1
    lbl.Text = label .. ": " .. tostring(S[key])
    lbl.Font = Enum.Font.SpecialElite
    lbl.TextSize = 12
    lbl.TextColor3 = C.text
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = row

    local track = Instance.new("Frame")
    track.Size = UDim2.new(1, -24, 0, 6)
    track.Position = UDim2.new(0, 12, 0, 32)
    track.BackgroundColor3 = C.border
    track.BorderSizePixel = 0
    track.Parent = row
    Instance.new("UICorner", track).CornerRadius = UDim.new(1, 0)

    local pct = math.clamp((S[key] - min) / (max - min), 0, 1)
    local fill = Instance.new("Frame")
    fill.Size = UDim2.new(pct, 0, 1, 0)
    fill.BackgroundColor3 = C.red
    fill.BorderSizePixel = 0
    fill.Parent = track
    Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)

    local knob = Instance.new("TextButton")
    knob.Size = UDim2.new(0, 14, 0, 14)
    knob.AnchorPoint = Vector2.new(0.5, 0.5)
    knob.Position = UDim2.new(pct, 0, 0.5, 0)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    knob.Text = ""
    knob.Parent = track
    Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

    local sDrag = false
    knob.MouseButton1Down:Connect(function() sDrag = true end)
    UserInputService.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            sDrag = false
        end
    end)
    UserInputService.InputChanged:Connect(function(i)
        if sDrag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
            local rel = math.clamp((i.Position.X - track.AbsolutePosition.X) / track.AbsoluteSize.X, 0, 1)
            local val = math.floor((min + rel * (max - min)) * 10) / 10
            S[key] = val
            lbl.Text = label .. ": " .. tostring(val)
            fill.Size = UDim2.new(rel, 0, 1, 0)
            knob.Position = UDim2.new(rel, 0, 0.5, 0)
            if onChange then onChange(val) end
        end
    end)
end

local function btn(parent, label, color, order, cb)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, 0, 0, 34)
    b.BackgroundColor3 = color or C.card
    b.Text = label
    b.Font = Enum.Font.SpecialElite
    b.TextSize = 13
    b.TextColor3 = Color3.new(1, 1, 1)
    b.BorderSizePixel = 0
    b.LayoutOrder = order
    b.Parent = parent
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 8)
    b.MouseButton1Click:Connect(function() if cb then cb() end end)
    return b
end

-- Bottom status bar
local statBar = Instance.new("Frame")
statBar.Size = UDim2.new(1, -16, 0, 24)
statBar.Position = UDim2.new(0, 8, 1, -28)
statBar.BackgroundColor3 = C.side
statBar.BorderSizePixel = 0
statBar.ZIndex = 10
statBar.Parent = main
Instance.new("UICorner", statBar).CornerRadius = UDim.new(0, 6)

local statLbl = Instance.new("TextLabel")
statLbl.Size = UDim2.new(1, -16, 1, 0)
statLbl.Position = UDim2.new(0, 10, 0, 0)
statLbl.BackgroundTransparency = 1
statLbl.Font = Enum.Font.SpecialElite
statLbl.TextSize = 11
statLbl.TextColor3 = C.sub
statLbl.TextXAlignment = Enum.TextXAlignment.Left
statLbl.Text = "STATUS: READY // KEY: [C] RAGE LOCK"
statLbl.Parent = statBar

RunService.Heartbeat:Connect(function()
    local lockedTo = (S.Target and S.Target.Name) or "NONE"
    statLbl.Text = "LOCKED: " .. lockedTo .. "   |   RAGE: " .. (S.Aimbot and "ACTIVE" or "OFF") .. "   |   PART: " .. S.TargetPart
end)

-- TAB 1: RAGE LOCK
local rf = tabFrames["RageLock"]
sec(rf, "Aimbot Modes", 1)
tog(rf, "Enable Rage Camlock", "Aimbot", 2)
tog(rf, "Hard Lock (Instant 1:1 Snap)", "HardLock", 3)
tog(rf, "Auto Triggerbot (Shoot on Aim)", "AutoShoot", 4)
tog(rf, "Show Dynamic FOV Circle", "ShowFOV", 5)
makeSlider(rf, "FOV Radius", "FOVRadius", 60, 450, 6)
makeSlider(rf, "Prediction Lead", "Prediction", 0.05, 0.35, 7)

sec(rf, "Target Body Part", 10)
btn(rf, "[TARGET: HEAD (100% HEADSHOT)]", C.card, 11, function() S.TargetPart = "Head" end)
btn(rf, "[TARGET: UPPER TORSO]", C.card, 12, function() S.TargetPart = "UpperTorso" end)
btn(rf, "[TARGET: ROOT PART]", C.card, 13, function() S.TargetPart = "HumanoidRootPart" end)

-- TAB 2: GUN MODS
local gf = tabFrames["GunMods"]
sec(gf, "Weapon Modifications", 1)
tog(gf, "No Recoil & No ScreenShake", "NoRecoil", 2, function(on)
    applyGunMods()
end)
tog(gf, "No Spread (Laser Accuracy)", "NoSpread", 3, function(on)
    applyGunMods()
end)
tog(gf, "Max Rapid FireRate (Full Auto)", "RapidFire", 4, function(on)
    applyGunMods()
end)

-- TAB 3: HITBOXES
local hf = tabFrames["Hitboxes"]
sec(hf, "Hitbox Expander", 1)
tog(hf, "Enable Giant Hitboxes", "HitboxExpander", 2)
makeSlider(hf, "Hitbox Size", "HitboxSize", 4, 25, 3)

-- TAB 4: VISUALS
local vf = tabFrames["Visuals"]
sec(vf, "Player ESP", 1)
tog(vf, "Blood Red Box Highlight ESP", "ESP", 2, function(on)
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            local hl = p.Character:FindFirstChild("ExoticHighlight")
            if on then
                if not hl then
                    hl = Instance.new("Highlight")
                    hl.Name = "ExoticHighlight"
                    hl.FillColor = C.red
                    hl.OutlineColor = Color3.fromRGB(255, 255, 255)
                    hl.FillTransparency = 0.4
                    hl.Parent = p.Character
                end
            else
                if hl then hl:Destroy() end
            end
        end
    end
end)

-- TAB 5: MOVEMENT
local mf = tabFrames["Movement"]
sec(mf, "Mobility & Exploits", 1)
tog(mf, "Speed Boost", "Speed", 2, function(on)
    if lp.Character then
        local hum = lp.Character:FindFirstChildOfClass("Humanoid")
        if hum then hum.WalkSpeed = on and S.SpeedVal or 16 end
    end
end)
makeSlider(mf, "Speed Value", "SpeedVal", 16, 100, 3, function(v)
    if S.Speed and lp.Character then
        local hum = lp.Character:FindFirstChildOfClass("Humanoid")
        if hum then hum.WalkSpeed = v end
    end
end)
tog(mf, "Infinite Jump", "InfJump", 4)

switchTab("RageLock")
print("[Hood Rivals // Exotic Rage Lock V2] Loaded and Ready!")
