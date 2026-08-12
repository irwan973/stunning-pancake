-- [[ LIGHTING CONTROLLER - MAX 5 LEVEL + RESET ]] --
local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")

-- Simpan settingan awal bawaan game biar bisa di-reset
local defaultLighting = {
    Brightness = Lighting.Brightness,
    ClockTime = Lighting.ClockTime,
    FogEnd = Lighting.FogEnd,
    GlobalShadows = Lighting.GlobalShadows,
    Ambient = Lighting.Ambient
}

-- Clean up GUI lama jika ada
if CoreGui:FindFirstChild("LightControlCyberGUI") then
    CoreGui.LightControlCyberGUI:Destroy()
end

-- ScreenGui Setup
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "LightControlCyberGUI"
ScreenGui.Parent = CoreGui
ScreenGui.ResetOnSpawn = false

-- Frame Utama (Panel)
local Frame = Instance.new("Frame", ScreenGui)
Frame.Name = "MainFrame"
Frame.BackgroundColor3 = Color3.fromRGB(20, 20, 28)
Frame.Position = UDim2.new(0.4, 0, 0.35, 0)
Frame.Size = UDim2.new(0, 180, 0, 135)
Frame.Active = true
Frame.Draggable = true
Frame.ClipsDescendants = true
Instance.new("UICorner", Frame).CornerRadius = UDim.new(0, 10)

-- Border RGB Animation
local FrameStroke = Instance.new("UIStroke", Frame)
FrameStroke.Thickness = 2.5

RunService.RenderStepped:Connect(function()
    if ScreenGui.Parent then
        local hue = tick() % 5 / 5
        FrameStroke.Color = Color3.fromHSV(hue, 1, 1)
    end
end)

-- Header Bar
local Header = Instance.new("Frame", Frame)
Header.Size = UDim2.new(1, 0, 0, 26)
Header.BackgroundColor3 = Color3.fromRGB(12, 12, 18)
Header.BorderSizePixel = 0
Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 10)

local Patch = Instance.new("Frame", Header)
Patch.Size = UDim2.new(1, 0, 0, 10)
Patch.Position = UDim2.new(0, 0, 1, -10)
Patch.BackgroundColor3 = Color3.fromRGB(12, 12, 18)
Patch.BorderSizePixel = 0

local TitleLabel = Instance.new("TextLabel", Header)
TitleLabel.Size = UDim2.new(1, -30, 1, 0)
TitleLabel.Position = UDim2.new(0, 8, 0, 0)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Text = "💡 LIGHT (MAX 5)"
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.TextColor3 = Color3.fromRGB(0, 255, 170)
TitleLabel.TextSize = 9
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left
TitleLabel.ZIndex = 2

-- Tombol Close (-)
local MinimizeBtn = Instance.new("TextButton", Header)
MinimizeBtn.Size = UDim2.new(0, 18, 0, 18)
MinimizeBtn.Position = UDim2.new(1, -22, 0.5, -9)
MinimizeBtn.Text = "-"
MinimizeBtn.Font = Enum.Font.GothamBold
MinimizeBtn.TextSize = 10
MinimizeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MinimizeBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 55)
MinimizeBtn.BorderSizePixel = 0
MinimizeBtn.ZIndex = 2
Instance.new("UICorner", MinimizeBtn).CornerRadius = UDim.new(0, 4)

-- Floating Toggle Icon (💡)
local OpenToggle = Instance.new("TextButton", ScreenGui)
OpenToggle.Name = "OpenToggle"
OpenToggle.Size = UDim2.new(0, 40, 0, 40)
OpenToggle.Position = UDim2.new(0, 15, 0.5, -20)
OpenToggle.Text = "💡"
OpenToggle.TextSize = 20
OpenToggle.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
OpenToggle.Visible = false
OpenToggle.Active = true
OpenToggle.Draggable = true
Instance.new("UICorner", OpenToggle).CornerRadius = UDim.new(1, 0)

local ToggleStroke = Instance.new("UIStroke", OpenToggle)
ToggleStroke.Thickness = 2
ToggleStroke.Color = Color3.fromRGB(0, 255, 170)

-- Fungsi Buka / Tutup
MinimizeBtn.MouseButton1Click:Connect(function()
    Frame.Visible = false
    OpenToggle.Visible = true
end)

OpenToggle.MouseButton1Click:Connect(function()
    Frame.Visible = true
    OpenToggle.Visible = false
end)

-- LOGIKA FITUR LIGHTING
local currentLightLevel = 2
local MAX_LIGHT = 5

local LightBtnFrame = Instance.new("Frame", Frame)
LightBtnFrame.Size = UDim2.new(0.9, 0, 0, 32)
LightBtnFrame.Position = UDim2.new(0.05, 0, 0.28, 0)
LightBtnFrame.BackgroundTransparency = 1

local LightMinus = Instance.new("TextButton", LightBtnFrame)
LightMinus.Size = UDim2.new(0.48, -2, 1, 0)
LightMinus.Position = UDim2.new(0, 0, 0, 0)
LightMinus.Text = "−"
LightMinus.Font = Enum.Font.GothamBold
LightMinus.TextSize = 20
LightMinus.BackgroundColor3 = Color3.fromRGB(200, 40, 50)
LightMinus.TextColor3 = Color3.fromRGB(255, 255, 255)
LightMinus.BorderSizePixel = 0
Instance.new("UICorner", LightMinus).CornerRadius = UDim.new(0, 6)

local LightPlus = Instance.new("TextButton", LightBtnFrame)
LightPlus.Size = UDim2.new(0.48, -2, 1, 0)
LightPlus.Position = UDim2.new(0.52, 2, 0, 0)
LightPlus.Text = "+"
LightPlus.Font = Enum.Font.GothamBold
LightPlus.TextSize = 20
LightPlus.BackgroundColor3 = Color3.fromRGB(0, 180, 100)
LightPlus.TextColor3 = Color3.fromRGB(255, 255, 255)
LightPlus.BorderSizePixel = 0
Instance.new("UICorner", LightPlus).CornerRadius = UDim.new(0, 6)

-- Tombol RESET
local ResetBtn = Instance.new("TextButton", Frame)
ResetBtn.Size = UDim2.new(0.9, 0, 0, 26)
ResetBtn.Position = UDim2.new(0.05, 0, 0.56, 0)
ResetBtn.Text = " RESET LIGHT"
ResetBtn.Font = Enum.Font.GothamBold
ResetBtn.TextSize = 9
ResetBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
ResetBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ResetBtn.BorderSizePixel = 0
Instance.new("UICorner", ResetBtn).CornerRadius = UDim.new(0, 6)

local LightStatus = Instance.new("TextLabel", Frame)
LightStatus.Size = UDim2.new(1, 0, 0, 18)
LightStatus.Position = UDim2.new(0, 0, 0.82, 0)
LightStatus.BackgroundTransparency = 1
LightStatus.Text = "Level: 2 / 5"
LightStatus.TextColor3 = Color3.fromRGB(200, 200, 220)
LightStatus.Font = Enum.Font.GothamMedium
LightStatus.TextSize = 9

local function updateLighting()
    Lighting.Brightness = currentLightLevel
    Lighting.ClockTime = 14
    Lighting.FogEnd = 100000
    Lighting.GlobalShadows = false
    Lighting.Ambient = Color3.fromRGB(255, 255, 255)
    LightStatus.Text = "Level: " .. currentLightLevel .. " / 5"
end

LightPlus.MouseButton1Click:Connect(function()
    if currentLightLevel < MAX_LIGHT then
        currentLightLevel = currentLightLevel + 1
        updateLighting()
    end
end)

LightMinus.MouseButton1Click:Connect(function()
    if currentLightLevel > 0 then
        currentLightLevel = currentLightLevel - 1
        updateLighting()
    end
end)

-- Fungsi Reset ke Bawaan Game
ResetBtn.MouseButton1Click:Connect(function()
    Lighting.Brightness = defaultLighting.Brightness
    Lighting.ClockTime = defaultLighting.ClockTime
    Lighting.FogEnd = defaultLighting.FogEnd
    Lighting.GlobalShadows = defaultLighting.GlobalShadows
    Lighting.Ambient = defaultLighting.Ambient
    currentLightLevel = 0
    LightStatus.Text = "Level: RESET (Normal)"
end)
