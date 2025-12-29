1-- [[ KAZUO HUB - ADICIONAIS UPDATE ]]

-- 1. SUPER BYPASS ANTI-KICK & DETECTION
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local mt = getrawmetatable(game)
local oldNamecall = mt.__namecall
setreadonly(mt, false)
mt.__namecall = newcclosure(function(self, ...)
    local method = getnamecallmethod()
    if (method == "Kick" or method == "kick") and self == LocalPlayer then return nil end
    return oldNamecall(self, ...)
end)
setreadonly(mt, true)

-- 2. CARREGAMENTO DO MENU
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "PVP HUB",
   LoadingTitle = "Iniciando Sistema Completo...",
   LoadingSubtitle = "by KAZUO",
   KeySystem = true,
   KeySettings = {
      Title = "Sistema de Key",
      Subtitle = "PVP HUB",
      Note = "Key: KAZUO777",
      FileName = "KazuoKey",
      SaveKey = true,
      Key = {"KAZUO777"}
   }
})

-- Variáveis de Controle
local AimAssistEnabled = false
local FOVSize = 50
local HitboxEnabled = false
local EspLineEnabled = false
local EspSkeletonEnabled = false
local InfiniteAmmoEnabled = false
local NoRecoilEnabled = false
local FastReloadEnabled = false
local HitboxSize = 12 
local Smoothness = 0.08

-- Variáveis Adicionais (Speed & Jump)
local SpeedEnabled = false
local SpeedValue = 16 -- Padrão Roblox
local JumpEnabled = false
local JumpValue = 50 -- Padrão Roblox

-- Círculo Visual do FOV
local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 1.5
FOVCircle.NumSides = 100
FOVCircle.Radius = FOVSize
FOVCircle.Filled = false
FOVCircle.Visible = false
FOVCircle.Transparency = 1

-- Loop de Cor Rainbow
local RainbowColor = Color3.new(1,1,1)
task.spawn(function()
    while task.wait() do
        RainbowColor = Color3.fromHSV(tick() % 5 / 5, 1, 1)
        FOVCircle.Color = RainbowColor
    end
end)

--- SEÇÃO AIM ASSIST
local TabAim = Window:CreateTab("AIM ASSIST")
TabAim:CreateToggle({
   Name = "Ativar Mira Dinâmica",
   CurrentValue = false,
   Callback = function(v) AimAssistEnabled = v; FOVCircle.Visible = v end,
})
TabAim:CreateSlider({
   Name = "FOV",
   Range = {0, 100},
   Increment = 1,
   CurrentValue = 50,
   Callback = function(Value) FOVSize = Value; FOVCircle.Radius = Value end,
})

--- SEÇÃO VISUAIS
local TabVisual = Window:CreateTab("VISUAIS")
TabVisual:CreateToggle({Name = "Hitbox Rainbow", Callback = function(v) HitboxEnabled = v end})
TabVisual:CreateToggle({Name = "ESP Lines Rainbow", Callback = function(v) EspLineEnabled = v end})
TabVisual:CreateToggle({Name = "ESP Skeleton Rainbow", Callback = function(v) EspSkeletonEnabled = v end})

--- SEÇÃO MUNIÇÃO
local TabAmmo = Window:CreateTab("MUNIÇÃO")
TabAmmo:CreateToggle({Name = "Munição Infinita", Callback = function(v) InfiniteAmmoEnabled = v end})
TabAmmo:CreateToggle({Name = "NORECOIL (Laser)", Callback = function(v) NoRecoilEnabled = v end})

--- SEÇÃO ADICIONAIS (NOVA)
local TabExtra = Window:CreateTab("ADICIONAIS")

TabExtra:CreateToggle({
   Name = "SPEED (Velocidade)",
   CurrentValue = false,
   Callback = function(v) SpeedEnabled = v end,
})

TabExtra:CreateSlider({
   Name = "Ajustar Velocidade",
   Range = {1, 5},
   Increment = 1,
   CurrentValue = 1,
   Callback = function(Value)
      -- 1 = 16 (Normal), 5 = 100 (Muito rápido)
      SpeedValue = 16 + (Value - 1) * 21
   end,
})

TabExtra:CreateDivider()

TabExtra:CreateToggle({
   Name = "SUPER JUMP (Pulo Alto)",
   CurrentValue = false,
   Callback = function(v) JumpEnabled = v end,
})

TabExtra:CreateSlider({
   Name = "Ajustar Pulo",
   Range = {1, 5},
   Increment = 1,
   CurrentValue = 1,
   Callback = function(Value)
      -- 1 = 50 (Normal), 5 = 150 (Muito alto)
      JumpValue = 50 + (Value - 1) * 25
   end,
})

-- LOOP PARA SPEED E JUMP (Evita que o jogo resete)
RunService.Heartbeat:Connect(function()
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        if SpeedEnabled then
            LocalPlayer.Character.Humanoid.WalkSpeed = SpeedValue
        end
        if JumpEnabled then
            LocalPlayer.Character.Humanoid.JumpPower = JumpValue
            LocalPlayer.Character.Humanoid.UseJumpPower = true
        end
    end
end)

-- [ Lógica de Mira e Skeleton mantidas abaixo ]
local function GetTargetInFOV()
    local Target = nil
    local ClosestDistance = FOVSize
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and p.Character.Humanoid.Health > 0 then
            local pos, onScreen = workspace.CurrentCamera:WorldToViewportPoint(p.Character.HumanoidRootPart.Position)
            if onScreen then
                local MousePos = UserInputService:GetMouseLocation()
                local Distance = (Vector2.new(pos.X, pos.Y) - MousePos).Magnitude
                if Distance < ClosestDistance then
                    Target = p
                    ClosestDistance = Distance
                end
            end
        end
    end
    return Target
end

RunService.RenderStepped:Connect(function()
    FOVCircle.Position = UserInputService:GetMouseLocation()
    if AimAssistEnabled then
        local Target = GetTargetInFOV()
        if Target then
            local cam = workspace.CurrentCamera
            cam.CFrame = cam.CFrame:Lerp(CFrame.new(cam.CFrame.Position, Target.Character.HumanoidRootPart.Position), Smoothness)
        end
    end
end)

-- ESP SKELETON LOGIC
local function CreateSkeleton(p)
    local Lines = {}
    for i=1, 5 do Lines[i] = Drawing.new("Line"); Lines[i].Thickness = 1.5 end
    RunService.RenderStepped:Connect(function()
        if EspSkeletonEnabled and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and p.Character.Humanoid.Health > 0 then
            local char = p.Character
            local cam = workspace.CurrentCamera
            local function GetPos(part)
                if char:FindFirstChild(part) then
                    local pos, vis = cam:WorldToViewportPoint(char[part].Position)
                    return Vector2.new(pos.X, pos.Y), vis
                end
                return nil, false
            end
            local h, hV = GetPos("Head")
            local t, tV = GetPos("UpperTorso") or GetPos("Torso")
            local la, laV = GetPos("LeftUpperArm") or GetPos("Left Arm")
            local ra, raV = GetPos("RightUpperArm") or GetPos("Right Arm")
            local ll, llV = GetPos("LeftUpperLeg") or GetPos("Left Leg")
            if hV and tV then
                Lines[1].Visible = true; Lines[1].From = h; Lines[1].To = t; Lines[1].Color = RainbowColor
                Lines[2].Visible = true; Lines[2].From = t; Lines[2].To = la; Lines[2].Color = RainbowColor
                Lines[3].Visible = true; Lines[3].From = t; Lines[3].To = ra; Lines[3].Color = RainbowColor
                Lines[4].Visible = true; Lines[4].From = t; Lines[4].To = ll; Lines[4].Color = RainbowColor
            else for i=1, 5 do Lines[i].Visible = false end end
        else for i=1, 5 do Lines[i].Visible = false end end
    end)
end

for _, p in pairs(Players:GetPlayers()) do if p ~= LocalPlayer then CreateSkeleton(p) end end
Players.PlayerAdded:Connect(CreateSkeleton)

-- Hitbox Loop
task.spawn(function()
    while task.wait(0.5) do
        if HitboxEnabled then
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                    pcall(function()
                        p.Character.HumanoidRootPart.Size = Vector3.new(HitboxSize, HitboxSize, HitboxSize)
                        p.Character.HumanoidRootPart.Color = RainbowColor
                        p.Character.HumanoidRootPart.Transparency = 0.7
                        p.Character.HumanoidRootPart.CanCollide = false
                    end)
                end
            end
        end
    end
end)
