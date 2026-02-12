local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local StarterGui = game:GetService("StarterGui")

local Player = Players.LocalPlayer

local Remotes = ReplicatedStorage:WaitForChild("RemoteEvents")
local GiveTool = Remotes:WaitForChild("GiveTool")
local EnergyRemote = Remotes:WaitForChild("Energy")
local HitBadguy = Remotes:WaitForChild("HitBadguy")

local Rayfield = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()

local Window = Rayfield:CreateWindow({
    Name = "Painel Tools",
    LoadingTitle = "Carregando...",
    LoadingSubtitle = "by Among Us",
    ConfigurationSaving = { Enabled = false }
})

local ToolsTab = Window:CreateTab("Puxar itens", 4483362458)
local CombatTab = Window:CreateTab("Combate", 4483362458)

local ToolsCriadas = {}

local function CriarBotaoTool(nomeTool)
    if ToolsCriadas[nomeTool] then return end
    ToolsCriadas[nomeTool] = true

    ToolsTab:CreateButton({
        Name = nomeTool,
        Callback = function()
            GiveTool:FireServer(nomeTool)
        end
    })
end

for _,obj in pairs(game:GetDescendants()) do
    if obj:IsA("Tool") then
        CriarBotaoTool(obj.Name)
    end
end

game.DescendantAdded:Connect(function(obj)
    if obj:IsA("Tool") then
        CriarBotaoTool(obj.Name)
    end
end)

local AutoHeal = false

CombatTab:CreateToggle({
    Name = "Auto Curar Vida",
    CurrentValue = false,
    Callback = function(Value)
        AutoHeal = Value
    end
})

task.spawn(function()
    while true do
        task.wait(0.08)

        if AutoHeal then
            pcall(function()
                GiveTool:FireServer("Apple")
                EnergyRemote:FireServer(15,"Apple")
            end)
        end
    end
end)

local AutoAttack = false
local DamageValue = 10
local Notificando = false

CombatTab:CreateSlider({
    Name = "Dano do Ataque",
    Range = {1,50},
    Increment = 1,
    CurrentValue = 10,
    Callback = function(Value)
        DamageValue = Value
    end
})

CombatTab:CreateToggle({
    Name = "Auto Atacar Mobs",
    CurrentValue = false,
    Callback = function(Value)
        AutoAttack = Value
    end
})

local function GetMobMaisPerto()
    local Character = Player.Character
    if not Character then return end

    local Root = Character:FindFirstChild("HumanoidRootPart")
    if not Root then return end

    local PastaMobs = workspace:FindFirstChild("BadGuys")
    if not PastaMobs then return end

    local MaisPerto = nil
    local Distancia = math.huge

    for _,mob in pairs(PastaMobs:GetChildren()) do
        local MobRoot = mob:FindFirstChild("HumanoidRootPart")
        if MobRoot then
            local Dist = (Root.Position - MobRoot.Position).Magnitude

            if Dist < Distancia then
                Distancia = Dist
                MaisPerto = mob
            end
        end
    end

    return MaisPerto
end

task.spawn(function()
    while true do
        task.wait(0.1)

        if AutoAttack then
            local Mob = GetMobMaisPerto()

            if Mob then
                StarterGui:SetCore("SendNotification",{
                    Title = "Auto Attack",
                    Text = "Atacando "..Mob.Name,
                    Duration = 1
                })

                pcall(function()
                    HitBadguy:FireServer(Mob, DamageValue)
                end)
            end
        end
    end
end)
