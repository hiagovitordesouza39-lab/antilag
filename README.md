
-- ANTI-LAG PANEL + FPS
-- LocalScript em StarterPlayerScripts

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Lighting = game:GetService("Lighting")

local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "PerformancePanel"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local function corner(obj)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 8)
    c.Parent = obj
end

-- Painel
local panel = Instance.new("Frame")
panel.Size = UDim2.fromOffset(190, 125)
panel.Position = UDim2.new(0, 20, 0, 100)
panel.BackgroundColor3 = Color3.fromRGB(22, 22, 30)
panel.BorderSizePixel = 0
panel.Active = true
panel.Parent = gui
corner(panel)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 35)
title.BackgroundColor3 = Color3.fromRGB(35, 35, 48)
title.Text = "  PERFORMANCE PANEL"
title.TextColor3 = Color3.fromRGB(0, 255, 150)
title.Font = Enum.Font.GothamBold
title.TextSize = 12
title.Parent = panel
corner(title)

-- FPS
local fpsLabel = Instance.new("TextLabel")
fpsLabel.Size = UDim2.new(1, -16, 0, 25)
fpsLabel.Position = UDim2.fromOffset(8, 40)
fpsLabel.BackgroundTransparency = 1
fpsLabel.Text = "FPS: 0"
fpsLabel.TextColor3 = Color3.new(1, 1, 1)
fpsLabel.Font = Enum.Font.GothamBold
fpsLabel.TextSize = 15
fpsLabel.Parent = panel

-- Botão Anti-Lag
local button = Instance.new("TextButton")
button.Size = UDim2.new(1, -20, 0, 35)
button.Position = UDim2.fromOffset(10, 80)
button.BackgroundColor3 = Color3.fromRGB(170, 45, 45)
button.Text = "ANTI-LAG: OFF"
button.TextColor3 = Color3.new(1, 1, 1)
button.Font = Enum.Font.GothamBold
button.TextSize = 13
button.Parent = panel
corner(button)

local enabled = false
local original = {}

local function setAntiLag(state)
    enabled = state

    if state then
        Lighting.GlobalShadows = false

        for _, obj in ipairs(workspace:GetDescendants()) do
            if obj:IsA("ParticleEmitter")
            or obj:IsA("Trail")
            or obj:IsA("Smoke")
            or obj:IsA("Fire")
            or obj:IsA("Sparkles") then

                if original[obj] == nil then
                    original[obj] = obj.Enabled
                end
                obj.Enabled = false

            elseif obj:IsA("BasePart") then
                if original[obj] == nil then
                    original[obj] = obj.CastShadow
                end
                obj.CastShadow = false
            end
        end

        button.Text = "ANTI-LAG: ON"
        button.BackgroundColor3 = Color3.fromRGB(30, 160, 85)

    else
        for obj, value in pairs(original) do
            if obj and obj.Parent then
                if obj:IsA("BasePart") then
                    obj.CastShadow = value
                elseif obj:IsA("ParticleEmitter")
                or obj:IsA("Trail")
                or obj:IsA("Smoke")
                or obj:IsA("Fire")
                or obj:IsA("Sparkles") then
                    obj.Enabled = value
                end
            end
        end

        original = {}

        button.Text = "ANTI-LAG: OFF"
        button.BackgroundColor3 = Color3.fromRGB(170, 45, 45)
        Lighting.GlobalShadows = true
    end
end

button.MouseButton1Click:Connect(function()
    setAntiLag(not enabled)
end)

-- FPS Counter
local frames = 0
local elapsed = 0

RunService.RenderStepped:Connect(function(dt)
    frames += 1
    elapsed += dt

    if elapsed >= 0.5 then
        fpsLabel.Text = "FPS: " .. math.floor(frames / elapsed)
        frames = 0
        elapsed = 0
    end
end)

-- Arrastar painel
local dragging = false
local dragStart
local startPosition

panel.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPosition = panel.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position - dragStart

        panel.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

print("Performance Panel carregado!")
