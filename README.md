local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

getgenv().HitboxSize = 20
getgenv().BringSpeed = 0.2
getgenv().PlayerSpeed = 16
getgenv().HitboxOn = false
getgenv().LoopBring = false
getgenv().EnemyGoalCF = nil
getgenv().AutoGolLoop = false

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local player = Players.LocalPlayer

local function GetBall()
    return workspace:FindFirstChild("SoccerBall", true)
end
local function GetHRP()
    local char = player.Character
    if char then return char:FindFirstChild("HumanoidRootPart") end
end

local Window = Rayfield:CreateWindow({
   Name = "SoccerBall OP - Auto Gol",
   LoadingTitle = "SoccerBall Hub",
   LoadingSubtitle = "Rayfield + Auto Gol",
   ConfigurationSaving = { Enabled = false },
   KeySystem = false
})

local MainTab = Window:CreateTab("Hitbox", 4483362458)
local BringTab = Window:CreateTab("Bring", 6026568198)
local GolTab = Window:CreateTab("Auto Gol", 9741094723)
local SpeedTab = Window:CreateTab("Speed", 7733960981)

-- HITBOX
MainTab:CreateSlider({
   Name = "Hitbox Size",
   Range = {2, 100}, Increment = 1, Suffix = "Size", CurrentValue = 20,
   Flag = "HitboxSize",
   Callback = function(V) getgenv().HitboxSize = V end,
})
MainTab:CreateToggle({
   Name = "Ativar Hitbox SoccerBall",
   CurrentValue = false, Flag = "HitboxToggle",
   Callback = function(V)
        getgenv().HitboxOn = V
        if not V then
            local ball = GetBall()
            if ball then ball.Size = Vector3.new(2,2,2) ball.Transparency = 0 ball.Massless = false end
        end
   end,
})
task.spawn(function()
    while task.wait(0.15) do
        if getgenv().HitboxOn then
            local ball = GetBall()
            if ball and ball:IsA("BasePart") then
                ball.CanCollide = false
                ball.Massless = true
                ball.Transparency = 0.5
                ball.Size = Vector3.new(getgenv().HitboxSize, getgenv().HitboxSize, getgenv().HitboxSize)
            end
        end
    end
end)

-- BRING
BringTab:CreateSlider({
   Name = "Bring Speed", Range = {0.01, 1}, Increment = 0.01, Suffix = "s", CurrentValue = 0.2, Flag = "BringSpeed",
   Callback = function(V) getgenv().BringSpeed = V end,
})
BringTab:CreateButton({
   Name = "Bring Pra Mim",
   Callback = function()
        local ball, hrp = GetBall(), GetHRP()
        if ball and hrp then
            ball.AssemblyLinearVelocity = Vector3.zero
            ball.CFrame = hrp.CFrame + hrp.CFrame.LookVector * 4
        end
   end,
})
BringTab:CreateToggle({
   Name = "Loop Bring (Grudar)", CurrentValue = false, Flag = "LoopBring",
   Callback = function(V) getgenv().LoopBring = V end,
})
task.spawn(function()
    while task.wait(0.05) do
        if getgenv().LoopBring then
            local ball, hrp = GetBall(), GetHRP()
            if ball and hrp then
                TweenService:Create(ball, TweenInfo.new(getgenv().BringSpeed, Enum.EasingStyle.Linear), {
                    CFrame = hrp.CFrame + hrp.CFrame.LookVector * 3 + Vector3.new(0,1,0)
                }):Play()
            end
        end
    end
end)

-- AUTO GOL
GolTab:CreateSection("Configurar Gol")

GolTab:CreateButton({
   Name = "SETAR GOL INIMIGO (Fique no gol)",
   Callback = function()
        local hrp = GetHRP()
        if hrp then
            getgenv().EnemyGoalCF = hrp.CFrame + Vector3.new(0,0,0)
            Rayfield:Notify({Title = "Gol Setado!", Content = "Posição salva: "..tostring(math.floor(hrp.Position.X))..", "..tostring(math.floor(hrp.Position.Z)), Duration = 3})
        end
   end,
})

GolTab:CreateButton({
   Name = "AUTO GOL - CHUTAR 1 VEZ",
   Callback = function()
        if not getgenv().EnemyGoalCF then
            Rayfield:Notify({Title = "Erro", Content = "Seta o gol inimigo primeiro!", Duration = 3})
            return
        end
        local ball = GetBall()
        if ball then
            ball.AssemblyLinearVelocity = Vector3.zero
            TweenService:Create(ball, TweenInfo.new(getgenv().BringSpeed, Enum.EasingStyle.Linear), {
                CFrame = getgenv().EnemyGoalCF
            }):Play()
        end
   end,
})

GolTab:CreateToggle({
   Name = "Loop Auto Gol (Faz gol sozinho)",
   CurrentValue = false, Flag = "AutoGolLoop",
   Callback = function(V) getgenv().AutoGolLoop = V end,
})

GolTab:CreateSlider({
   Name = "Força do Auto Gol", Range = {0.05, 2}, Increment = 0.05, Suffix = "seg", CurrentValue = 0.2, Flag = "GolForce",
   Callback = function(V) getgenv().BringSpeed = V end,
})

-- Loop Auto Gol
task.spawn(function()
    while task.wait(0.2) do
        if getgenv().AutoGolLoop and getgenv().EnemyGoalCF then
            local ball = GetBall()
            if ball then
                ball.AssemblyLinearVelocity = Vector3.zero
                ball.CFrame = getgenv().EnemyGoalCF
            end
        end
    end
end)

-- SPEED
SpeedTab:CreateSlider({
   Name = "Player Speed", Range = {16, 250}, Increment = 1, Suffix = "Speed", CurrentValue = 16, Flag = "PSSpeed",
   Callback = function(V)
        getgenv().PlayerSpeed = V
        local hum = player.Character and player.Character:FindFirstChildOfClass("Humanoid")
        if hum then hum.WalkSpeed = V end
   end,
})

player.CharacterAdded:Connect(function(char)
    char:WaitForChild("Humanoid").WalkSpeed = getgenv().PlayerSpeed
end)

Rayfield:Notify({Title = "Pronto!", Content = "Vai no gol inimigo e clica em SETAR GOL", Duration = 4})
