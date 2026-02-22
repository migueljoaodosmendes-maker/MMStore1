--[[
    MMStorePvP v2.0 - FINAL VERSION
    Press F1 to toggle
]]

wait(1)

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local LocalPlayer = Players.LocalPlayer

-- KEY SYSTEM
local CorrectKey = "mM"
local KeyEntered = false

local KeyGui = Instance.new("ScreenGui")
KeyGui.Name = "KeySystem"
KeyGui.ResetOnSpawn = false
KeyGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

pcall(function()
    KeyGui.Parent = game:GetService("CoreGui")
end)
if not KeyGui.Parent then
    KeyGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

print("Key system GUI created! Parent:", KeyGui.Parent.Name)

local function CreateUICorner(parent, radius)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, radius or 8)
    corner.Parent = parent
end

-- Key Frame
local KeyFrame = Instance.new("Frame")
KeyFrame.Size = UDim2.new(0, 400, 0, 250)
KeyFrame.Position = UDim2.new(0.5, -200, 0.5, -125)
KeyFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
KeyFrame.BorderSizePixel = 0
KeyFrame.Parent = KeyGui
CreateUICorner(KeyFrame, 16)

local KeyStroke = Instance.new("UIStroke")
KeyStroke.Color = Color3.fromRGB(88, 101, 242)
KeyStroke.Thickness = 2
KeyStroke.Parent = KeyFrame

-- Logo
local Logo = Instance.new("Frame")
Logo.Size = UDim2.new(0, 60, 0, 60)
Logo.Position = UDim2.new(0.5, -30, 0, 20)
Logo.BackgroundColor3 = Color3.fromRGB(88, 101, 242)
Logo.BorderSizePixel = 0
Logo.Parent = KeyFrame
CreateUICorner(Logo, 12)

local LogoText = Instance.new("TextLabel")
LogoText.Size = UDim2.new(1, 0, 1, 0)
LogoText.BackgroundTransparency = 1
LogoText.Text = "MM"
LogoText.TextColor3 = Color3.fromRGB(255, 255, 255)
LogoText.TextSize = 28
LogoText.Font = Enum.Font.GothamBold
LogoText.Parent = Logo

-- Title
local KeyTitle = Instance.new("TextLabel")
KeyTitle.Size = UDim2.new(1, 0, 0, 30)
KeyTitle.Position = UDim2.new(0, 0, 0, 90)
KeyTitle.BackgroundTransparency = 1
KeyTitle.Text = "MMStorePvP"
KeyTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
KeyTitle.TextSize = 24
KeyTitle.Font = Enum.Font.GothamBold
KeyTitle.Parent = KeyFrame

-- Subtitle
local KeySubtitle = Instance.new("TextLabel")
KeySubtitle.Size = UDim2.new(1, 0, 0, 20)
KeySubtitle.Position = UDim2.new(0, 0, 0, 120)
KeySubtitle.BackgroundTransparency = 1
KeySubtitle.Text = "Enter Key to Continue"
KeySubtitle.TextColor3 = Color3.fromRGB(150, 155, 165)
KeySubtitle.TextSize = 14
KeySubtitle.Font = Enum.Font.Gotham
KeySubtitle.Parent = KeyFrame

-- Key Input Box
local KeyBox = Instance.new("TextBox")
KeyBox.Size = UDim2.new(0, 300, 0, 45)
KeyBox.Position = UDim2.new(0.5, -150, 0, 155)
KeyBox.BackgroundColor3 = Color3.fromRGB(25, 27, 33)
KeyBox.BorderSizePixel = 0
KeyBox.Text = ""
KeyBox.PlaceholderText = "Enter Key..."
KeyBox.TextColor3 = Color3.fromRGB(255, 255, 255)
KeyBox.PlaceholderColor3 = Color3.fromRGB(100, 100, 110)
KeyBox.TextSize = 16
KeyBox.Font = Enum.Font.Gotham
KeyBox.ClearTextOnFocus = false
KeyBox.Parent = KeyFrame
CreateUICorner(KeyBox, 8)

-- Submit Button
local SubmitBtn = Instance.new("TextButton")
SubmitBtn.Size = UDim2.new(0, 300, 0, 45)
SubmitBtn.Position = UDim2.new(0.5, -150, 1, -55)
SubmitBtn.BackgroundColor3 = Color3.fromRGB(88, 101, 242)
SubmitBtn.BorderSizePixel = 0
SubmitBtn.Text = "Submit"
SubmitBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
SubmitBtn.TextSize = 16
SubmitBtn.Font = Enum.Font.GothamBold
SubmitBtn.Parent = KeyFrame
CreateUICorner(SubmitBtn, 8)

-- Status Label
local StatusLabel = Instance.new("TextLabel")
StatusLabel.Size = UDim2.new(1, 0, 0, 20)
StatusLabel.Position = UDim2.new(0, 0, 0, 205)
StatusLabel.BackgroundTransparency = 1
StatusLabel.Text = ""
StatusLabel.TextColor3 = Color3.fromRGB(255, 80, 80)
StatusLabel.TextSize = 13
StatusLabel.Font = Enum.Font.Gotham
StatusLabel.Parent = KeyFrame

-- Key Validation
local function CheckKey()
    local enteredKey = KeyBox.Text
    
    if enteredKey == CorrectKey then
        StatusLabel.Text = "✓ Correct Key! Loading..."
        StatusLabel.TextColor3 = Color3.fromRGB(67, 181, 129)
        KeyEntered = true
        
        wait(1)
        
        -- Fade out animation
        TweenService:Create(KeyFrame, TweenInfo.new(0.5), {
            Size = UDim2.new(0, 0, 0, 0),
            Position = UDim2.new(0.5, 0, 0.5, 0)
        }):Play()
        
        wait(0.5)
        KeyGui:Destroy()
        
        -- Load main script
        LoadMainScript()
    else
        StatusLabel.Text = "✗ Incorrect Key!"
        StatusLabel.TextColor3 = Color3.fromRGB(255, 80, 80)
        
        -- Shake animation
        for i = 1, 3 do
            KeyFrame.Position = UDim2.new(0.5, -210, 0.5, -125)
            wait(0.05)
            KeyFrame.Position = UDim2.new(0.5, -190, 0.5, -125)
            wait(0.05)
        end
        KeyFrame.Position = UDim2.new(0.5, -200, 0.5, -125)
    end
end

SubmitBtn.MouseButton1Click:Connect(CheckKey)
KeyBox.FocusLost:Connect(function(enterPressed)
    if enterPressed then
        CheckKey()
    end
end)

-- Main Script Function
function LoadMainScript()

local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local VirtualUser = game:GetService("VirtualUser")
local TeleportService = game:GetService("TeleportService")

local Mouse = LocalPlayer:GetMouse()
local Camera = workspace.CurrentCamera

local Connections = {}
local ESPObjects = {}

local Config = {
    Aimbot = false,
    AimbotFOV = 150,
    AimbotSmoothing = 0.5,
    TeamCheck = true,
    KillAura = false,
    KillAuraRange = 20,
    WalkSpeed = 16,
    JumpPower = 50,
    Fly = false,
    FlySpeed = 50,
    NoClip = false,
    InfiniteJump = false,
    GodMode = false,
    ESP = false,
    ESPNames = true,
    ESPHealth = true,
    ESPDistance = true,
    FullBright = false,
    RemoveFog = false,
    FOVCircle = false,
    InfiniteAmmo = false,
    NoRecoil = false,
    Wallbang = false,
    AntiAFK = false,
    ThemeColor = Color3.fromRGB(88, 101, 242),
    BackgroundColor = Color3.fromRGB(15, 15, 20),
    SidebarColor = Color3.fromRGB(20, 20, 28)
}

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "MMStorePvP"
ScreenGui.ResetOnSpawn = false

pcall(function()
    ScreenGui.Parent = game:GetService("CoreGui")
end)
if not ScreenGui.Parent then
    ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local function CreateUICorner(parent, radius)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, radius or 8)
    corner.Parent = parent
end

local function MakeDraggable(frame)
    local dragging, dragInput, dragStart, startPos
    
    frame.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            dragStart = input.Position
            startPos = frame.Position
        end
    end)
    
    frame.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement then
            dragInput = input
        end
    end)
    
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input == dragInput then
            local delta = input.Position - dragStart
            frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
    
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
end

-- MAIN FRAME
local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 700, 0, 500)
Main.Position = UDim2.new(0.5, -350, 0.5, -250)
Main.BackgroundColor3 = Config.BackgroundColor
Main.BorderSizePixel = 0
Main.Parent = ScreenGui
CreateUICorner(Main, 12)
MakeDraggable(Main)

local UIStroke = Instance.new("UIStroke")
UIStroke.Color = Config.ThemeColor
UIStroke.Thickness = 2
UIStroke.Parent = Main

-- HEADER
local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, 60)
Header.Position = UDim2.new(0, 0, 0, 0)
Header.BackgroundColor3 = Config.SidebarColor
Header.BorderSizePixel = 0
Header.Parent = Main
CreateUICorner(Header, 12)

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(0, 200, 1, 0)
Title.Position = UDim2.new(0, 20, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "MMStorePvP"
Title.TextColor3 = Config.ThemeColor
Title.TextSize = 24
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Header

local Version = Instance.new("TextLabel")
Version.Size = UDim2.new(0, 150, 0, 18)
Version.Position = UDim2.new(0, 20, 0, 35)
Version.BackgroundTransparency = 1
Version.Text = "v2.0 Premium - Press F1"
Version.TextColor3 = Color3.fromRGB(150, 155, 165)
Version.TextSize = 11
Version.Font = Enum.Font.Gotham
Version.TextXAlignment = Enum.TextXAlignment.Left
Version.Parent = Header

-- CLOSE BUTTON
local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 40, 0, 40)
CloseBtn.Position = UDim2.new(1, -50, 0, 10)
CloseBtn.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.TextSize = 18
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.BorderSizePixel = 0
CloseBtn.Parent = Header
CreateUICorner(CloseBtn, 8)

CloseBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
    for _, conn in pairs(Connections) do
        if conn then conn:Disconnect() end
    end
end)

-- MINIMIZE BUTTON
local MinBtn = Instance.new("TextButton")
MinBtn.Size = UDim2.new(0, 40, 0, 40)
MinBtn.Position = UDim2.new(1, -100, 0, 10)
MinBtn.BackgroundColor3 = Color3.fromRGB(255, 170, 0)
MinBtn.Text = "_"
MinBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MinBtn.TextSize = 18
MinBtn.Font = Enum.Font.GothamBold
MinBtn.BorderSizePixel = 0
MinBtn.Parent = Header
CreateUICorner(MinBtn, 8)

-- CONTENT HOLDER
local ContentHolder = Instance.new("Frame")
ContentHolder.Name = "Content"
ContentHolder.Size = UDim2.new(1, 0, 1, -60)
ContentHolder.Position = UDim2.new(0, 0, 0, 60)
ContentHolder.BackgroundTransparency = 1
ContentHolder.Parent = Main

-- SIDEBAR
local Sidebar = Instance.new("Frame")
Sidebar.Size = UDim2.new(0, 180, 1, -10)
Sidebar.Position = UDim2.new(0, 10, 0, 5)
Sidebar.BackgroundColor3 = Config.SidebarColor
Sidebar.BorderSizePixel = 0
Sidebar.Parent = ContentHolder
CreateUICorner(Sidebar, 10)

local SideList = Instance.new("UIListLayout")
SideList.Padding = UDim.new(0, 5)
SideList.Parent = Sidebar

local SidePad = Instance.new("UIPadding")
SidePad.PaddingTop = UDim.new(0, 5)
SidePad.PaddingLeft = UDim.new(0, 5)
SidePad.PaddingRight = UDim.new(0, 5)
SidePad.Parent = Sidebar

-- PAGES CONTAINER
local PagesContainer = Instance.new("Frame")
PagesContainer.Size = UDim2.new(1, -200, 1, -10)
PagesContainer.Position = UDim2.new(0, 195, 0, 5)
PagesContainer.BackgroundTransparency = 1
PagesContainer.Parent = ContentHolder

local CurrentPage = nil
local Pages = {}

-- MINIMIZE FUNCTIONALITY
local isMin = false
MinBtn.MouseButton1Click:Connect(function()
    isMin = not isMin
    if isMin then
        Main.Size = UDim2.new(0, 700, 0, 60)
        ContentHolder.Visible = false
    else
        Main.Size = UDim2.new(0, 700, 0, 500)
        ContentHolder.Visible = true
    end
end)

-- UI FUNCTIONS
local function CreateToggle(page, text, default, callback)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, -20, 0, 40)
    frame.BackgroundColor3 = Config.SidebarColor
    frame.BorderSizePixel = 0
    frame.Parent = page
    CreateUICorner(frame, 8)
    
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -60, 1, 0)
    label.Position = UDim2.new(0, 15, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextSize = 14
    label.Font = Enum.Font.Gotham
    label.TextColor3 = Color3.fromRGB(220, 220, 230)
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame
    
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 45, 0, 22)
    btn.Position = UDim2.new(1, -55, 0.5, -11)
    btn.BackgroundColor3 = default and Config.ThemeColor or Color3.fromRGB(60, 60, 70)
    btn.Text = ""
    btn.BorderSizePixel = 0
    btn.Parent = frame
    CreateUICorner(btn, 11)
    
    local circle = Instance.new("Frame")
    circle.Size = UDim2.new(0, 18, 0, 18)
    circle.Position = default and UDim2.new(1, -20, 0.5, -9) or UDim2.new(0, 2, 0.5, -9)
    circle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    circle.BorderSizePixel = 0
    circle.Parent = btn
    CreateUICorner(circle, 9)
    
    local enabled = default
    btn.MouseButton1Click:Connect(function()
        enabled = not enabled
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = enabled and Config.ThemeColor or Color3.fromRGB(60, 60, 70)}):Play()
        TweenService:Create(circle, TweenInfo.new(0.2), {Position = enabled and UDim2.new(1, -20, 0.5, -9) or UDim2.new(0, 2, 0.5, -9)}):Play()
        pcall(callback, enabled)
    end)
end

local function CreateSlider(page, text, min, max, default, callback)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, -20, 0, 55)
    frame.BackgroundColor3 = Config.SidebarColor
    frame.BorderSizePixel = 0
    frame.Parent = page
    CreateUICorner(frame, 8)
    
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -80, 0, 20)
    label.Position = UDim2.new(0, 15, 0, 5)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextSize = 14
    label.Font = Enum.Font.Gotham
    label.TextColor3 = Color3.fromRGB(220, 220, 230)
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame
    
    local value = Instance.new("TextLabel")
    value.Size = UDim2.new(0, 60, 0, 20)
    value.Position = UDim2.new(1, -70, 0, 5)
    value.BackgroundTransparency = 1
    value.Text = tostring(default)
    value.TextSize = 14
    value.Font = Enum.Font.GothamBold
    value.TextColor3 = Config.ThemeColor
    value.TextXAlignment = Enum.TextXAlignment.Right
    value.Parent = frame
    
    local back = Instance.new("Frame")
    back.Size = UDim2.new(1, -30, 0, 6)
    back.Position = UDim2.new(0, 15, 1, -15)
    back.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
    back.BorderSizePixel = 0
    back.Parent = frame
    CreateUICorner(back, 3)
    
    local fill = Instance.new("Frame")
    fill.Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    fill.BackgroundColor3 = Config.ThemeColor
    fill.BorderSizePixel = 0
    fill.Parent = back
    CreateUICorner(fill, 3)
    
    local dragging = false
    back.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = true end
    end)
    
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
    end)
    
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            local pos = math.clamp((input.Position.X - back.AbsolutePosition.X) / back.AbsoluteSize.X, 0, 1)
            local val = math.floor(min + (max - min) * pos)
            fill.Size = UDim2.new(pos, 0, 1, 0)
            value.Text = tostring(val)
            pcall(callback, val)
        end
    end)
end

local function CreateButton(page, text, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -20, 0, 40)
    btn.BackgroundColor3 = Config.ThemeColor
    btn.Text = text
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.TextSize = 15
    btn.Font = Enum.Font.GothamBold
    btn.BorderSizePixel = 0
    btn.Parent = page
    CreateUICorner(btn, 8)
    btn.MouseButton1Click:Connect(function() pcall(callback) end)
end

local function CreateSection(page, text)
    local sec = Instance.new("Frame")
    sec.Size = UDim2.new(1, -20, 0, 30)
    sec.BackgroundTransparency = 1
    sec.Parent = page
    
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextSize = 16
    label.Font = Enum.Font.GothamBold
    label.TextColor3 = Config.ThemeColor
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = sec
end

-- CREATE PAGES
local Categories = {
    {Name = "Combat", Color = Color3.fromRGB(255, 80, 80)},
    {Name = "Player", Color = Color3.fromRGB(80, 200, 255)},
    {Name = "Visuals", Color = Color3.fromRGB(150, 80, 255)},
    {Name = "Weapons", Color = Color3.fromRGB(255, 180, 0)},
    {Name = "World", Color = Color3.fromRGB(0, 255, 150)},
    {Name = "Misc", Color = Color3.fromRGB(180, 180, 180)},
    {Name = "Settings", Color = Color3.fromRGB(100, 200, 100)}
}

for i, cat in ipairs(Categories) do
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -10, 0, 45)
    btn.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
    btn.Text = cat.Name
    btn.TextColor3 = Color3.fromRGB(200, 200, 210)
    btn.TextSize = 14
    btn.Font = Enum.Font.GothamSemibold
    btn.BorderSizePixel = 0
    btn.Parent = Sidebar
    CreateUICorner(btn, 8)
    
    local page = Instance.new("ScrollingFrame")
    page.Size = UDim2.new(1, 0, 1, 0)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 4
    page.ScrollBarImageColor3 = Config.ThemeColor
    page.Visible = false
    page.CanvasSize = UDim2.new(0, 0, 2, 0)
    page.Parent = PagesContainer
    
    local list = Instance.new("UIListLayout")
    list.Padding = UDim.new(0, 8)
    list.Parent = page
    
    local pad = Instance.new("UIPadding")
    pad.PaddingTop = UDim.new(0, 5)
    pad.Parent = page
    
    Pages[cat.Name] = page
    
    btn.MouseButton1Click:Connect(function()
        if CurrentPage then CurrentPage.Visible = false end
        page.Visible = true
        CurrentPage = page
        
        for _, b in pairs(Sidebar:GetChildren()) do
            if b:IsA("TextButton") then
                b.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
            end
        end
        btn.BackgroundColor3 = Color3.fromRGB(35, 35, 50)
    end)
end

-- FUNCIONALIDADES
local RightMouseDown = false
UserInputService.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then RightMouseDown = true end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then RightMouseDown = false end
end)

local function IsTeammate(player)
    if not Config.TeamCheck then return false end
    if not LocalPlayer.Team or not player.Team then return false end
    return LocalPlayer.Team == player.Team
end

local function GetClosestPlayer()
    local closest, shortestDistance = nil, Config.AimbotFOV
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and not IsTeammate(player) and player.Character and player.Character:FindFirstChild("Head") and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then
            local head = player.Character.Head
            local screenPoint, onScreen = Camera:WorldToScreenPoint(head.Position)
            if onScreen then
                local distance = (Vector2.new(Mouse.X, Mouse.Y) - Vector2.new(screenPoint.X, screenPoint.Y)).Magnitude
                if distance < shortestDistance then
                    closest = player
                    shortestDistance = distance
                end
            end
        end
    end
    return closest
end

Connections.Aimbot = RunService.RenderStepped:Connect(function()
    if Config.Aimbot and RightMouseDown then
        local target = GetClosestPlayer()
        if target and target.Character and target.Character:FindFirstChild("Head") then
            Camera.CFrame = Camera.CFrame:Lerp(CFrame.new(Camera.CFrame.Position, target.Character.Head.Position), Config.AimbotSmoothing)
        end
    end
end)

Connections.KillAura = RunService.Heartbeat:Connect(function()
    if Config.KillAura and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and not IsTeammate(player) and player.Character and player.Character:FindFirstChild("HumanoidRootPart") and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then
                local distance = (LocalPlayer.Character.HumanoidRootPart.Position - player.Character.HumanoidRootPart.Position).Magnitude
                if distance <= Config.KillAuraRange then
                    local tool = LocalPlayer.Character:FindFirstChildOfClass("Tool")
                    if tool then tool:Activate() end
                end
            end
        end
    end
end)

Connections.NoClip = RunService.Stepped:Connect(function()
    if Config.NoClip and LocalPlayer.Character then
        for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
            if part:IsA("BasePart") then part.CanCollide = false end
        end
    end
end)

Connections.InfiniteJump = UserInputService.JumpRequest:Connect(function()
    if Config.InfiniteJump and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end)

local bodyVelocity, bodyGyro, FlyEnabled = nil, nil, false

local function StartFly()
    if not LocalPlayer.Character or not LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then return end
    local hrp = LocalPlayer.Character.HumanoidRootPart
    bodyVelocity = Instance.new("BodyVelocity")
    bodyVelocity.MaxForce = Vector3.new(9e9, 9e9, 9e9)
    bodyVelocity.Velocity = Vector3.new(0, 0, 0)
    bodyVelocity.Parent = hrp
    bodyGyro = Instance.new("BodyGyro")
    bodyGyro.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
    bodyGyro.P = 9000
    bodyGyro.Parent = hrp
    FlyEnabled = true
end

local function StopFly()
    FlyEnabled = false
    if bodyVelocity then bodyVelocity:Destroy() bodyVelocity = nil end
    if bodyGyro then bodyGyro:Destroy() bodyGyro = nil end
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.PlatformStand = false
    end
end

Connections.Fly = RunService.Heartbeat:Connect(function()
    if Config.Fly and FlyEnabled and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") and bodyVelocity and bodyGyro then
        LocalPlayer.Character.Humanoid.PlatformStand = true
        local moveDirection = Vector3.new(0, 0, 0)
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then moveDirection = moveDirection + (Camera.CFrame.LookVector * Config.FlySpeed) end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then moveDirection = moveDirection - (Camera.CFrame.LookVector * Config.FlySpeed) end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then moveDirection = moveDirection - (Camera.CFrame.RightVector * Config.FlySpeed) end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then moveDirection = moveDirection + (Camera.CFrame.RightVector * Config.FlySpeed) end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then moveDirection = moveDirection + Vector3.new(0, Config.FlySpeed, 0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then moveDirection = moveDirection - Vector3.new(0, Config.FlySpeed, 0) end
        bodyVelocity.Velocity = moveDirection
        bodyGyro.CFrame = Camera.CFrame
    elseif FlyEnabled and not Config.Fly then
        StopFly()
    elseif Config.Fly and not FlyEnabled then
        StartFly()
    end
end)

local function GetTeamColor(player)
    if player.Team and player.Team.TeamColor then return player.Team.TeamColor.Color end
    return Color3.fromRGB(255, 255, 255)
end

local function CreateESP(player)
    if player == LocalPlayer then return end
    local function AddESP(character)
        if not Config.ESP then return end
        pcall(function()
            local billboard = Instance.new("BillboardGui")
            billboard.Name = "ESP_" .. player.Name
            billboard.AlwaysOnTop = true
            billboard.Size = UDim2.new(0, 200, 0, 50)
            billboard.StudsOffset = Vector3.new(0, 3, 0)
            billboard.Parent = character:WaitForChild("Head")
            
            local nameLabel = Instance.new("TextLabel")
            nameLabel.BackgroundTransparency = 1
            nameLabel.Size = UDim2.new(1, 0, 0.4, 0)
            nameLabel.Text = Config.ESPNames and player.Name or ""
            nameLabel.TextColor3 = GetTeamColor(player)
            nameLabel.TextStrokeTransparency = 0
            nameLabel.TextScaled = true
            nameLabel.Font = Enum.Font.GothamBold
            nameLabel.Parent = billboard
            
            local healthLabel = Instance.new("TextLabel")
            healthLabel.BackgroundTransparency = 1
            healthLabel.Size = UDim2.new(1, 0, 0.3, 0)
            healthLabel.Position = UDim2.new(0, 0, 0.4, 0)
            healthLabel.TextStrokeTransparency = 0
            healthLabel.TextScaled = true
            healthLabel.Font = Enum.Font.Gotham
            healthLabel.Parent = billboard
            
            local distanceLabel = Instance.new("TextLabel")
            distanceLabel.BackgroundTransparency = 1
            distanceLabel.Size = UDim2.new(1, 0, 0.3, 0)
            distanceLabel.Position = UDim2.new(0, 0, 0.7, 0)
            distanceLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
            distanceLabel.TextStrokeTransparency = 0
            distanceLabel.TextScaled = true
            distanceLabel.Font = Enum.Font.Gotham
            distanceLabel.Parent = billboard
            
            table.insert(ESPObjects, billboard)
            
            Connections["ESP_" .. player.Name] = RunService.RenderStepped:Connect(function()
                if Config.ESP and character and character:FindFirstChild("Humanoid") and character:FindFirstChild("HumanoidRootPart") and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
                    local humanoid = character.Humanoid
                    local distance = (character.HumanoidRootPart.Position - LocalPlayer.Character.HumanoidRootPart.Position).Magnitude
                    nameLabel.TextColor3 = GetTeamColor(player)
                    if Config.ESPHealth then
                        healthLabel.Text = math.floor(humanoid.Health) .. " HP"
                        healthLabel.TextColor3 = Color3.fromRGB(255 * (1 - humanoid.Health / humanoid.MaxHealth), 255 * (humanoid.Health / humanoid.MaxHealth), 0)
                    else
                        healthLabel.Text = ""
                    end
                    if Config.ESPDistance then
                        distanceLabel.Text = math.floor(distance) .. " studs"
                    else
                        distanceLabel.Text = ""
                    end
                else
                    billboard:Destroy()
                    if Connections["ESP_" .. player.Name] then Connections["ESP_" .. player.Name]:Disconnect() end
                end
            end)
        end)
    end
    if player.Character then AddESP(player.Character) end
    player.CharacterAdded:Connect(AddESP)
end

Connections.GodMode = RunService.Heartbeat:Connect(function()
    if Config.GodMode and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.Health = LocalPlayer.Character.Humanoid.MaxHealth
    end
end)

Connections.UpdateStats = RunService.Heartbeat:Connect(function()
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.WalkSpeed = Config.WalkSpeed
        LocalPlayer.Character.Humanoid.JumpPower = Config.JumpPower
    end
end)

Connections.AntiAFK = Players.LocalPlayer.Idled:Connect(function()
    if Config.AntiAFK then
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end
end)

Connections.WeaponMods = RunService.Heartbeat:Connect(function()
    if LocalPlayer.Character then
        local tool = LocalPlayer.Character:FindFirstChildOfClass("Tool")
        if tool then
            if Config.InfiniteAmmo then
                for _, obj in pairs(tool:GetDescendants()) do
                    if obj:IsA("IntValue") or obj:IsA("NumberValue") then
                        if obj.Name:lower():match("ammo") or obj.Name:lower():match("mag") then obj.Value = 9999 end
                    end
                end
            end
            if Config.NoRecoil then
                for _, obj in pairs(tool:GetDescendants()) do
                    if obj:IsA("NumberValue") and (obj.Name:lower():match("recoil") or obj.Name:lower():match("spread")) then obj.Value = 0 end
                end
            end
        end
    end
end)

-- FOV Circle
local FOVCircle = Instance.new("Frame")
FOVCircle.AnchorPoint = Vector2.new(0.5, 0.5)
FOVCircle.BackgroundTransparency = 1
FOVCircle.Visible = false
FOVCircle.ZIndex = 999
FOVCircle.Parent = ScreenGui
local FOVStroke = Instance.new("UIStroke")
FOVStroke.Color = Config.ThemeColor
FOVStroke.Thickness = 2
FOVStroke.Parent = FOVCircle
CreateUICorner(FOVCircle, 9999)

Connections.FOVCircle = RunService.RenderStepped:Connect(function()
    if Config.FOVCircle then
        FOVCircle.Visible = true
        FOVCircle.Size = UDim2.new(0, Config.AimbotFOV * 2, 0, Config.AimbotFOV * 2)
        FOVCircle.Position = UDim2.new(0.5, 0, 0.5, 0)
        FOVStroke.Color = Config.ThemeColor
    else
        FOVCircle.Visible = false
    end
end)

-- POPULATE PAGES
local page = Pages["Combat"]
CreateSection(page, "Aimbot")
CreateToggle(page, "Aimbot (Hold Right Click)", false, function(v) Config.Aimbot = v end)
CreateToggle(page, "Show FOV Circle", false, function(v) Config.FOVCircle = v end)
CreateToggle(page, "Team Check", true, function(v) Config.TeamCheck = v end)
CreateSlider(page, "FOV", 50, 500, 150, function(v) Config.AimbotFOV = v end)
CreateSlider(page, "Smoothness", 0, 10, 5, function(v) Config.AimbotSmoothing = v / 10 end)
CreateSection(page, "Combat")
CreateToggle(page, "Kill Aura", false, function(v) Config.KillAura = v end)
CreateSlider(page, "Kill Aura Range", 5, 50, 20, function(v) Config.KillAuraRange = v end)

page = Pages["Player"]
CreateSection(page, "Movement")
CreateSlider(page, "Walk Speed", 16, 200, 16, function(v) Config.WalkSpeed = v end)
CreateSlider(page, "Jump Power", 50, 200, 50, function(v) Config.JumpPower = v end)
CreateToggle(page, "Infinite Jump", false, function(v) Config.InfiniteJump = v end)
CreateSection(page, "Fly & NoClip")
CreateToggle(page, "Fly (WASD+Space/Shift)", false, function(v) Config.Fly = v if v then StartFly() else StopFly() end end)
CreateSlider(page, "Fly Speed", 10, 150, 50, function(v) Config.FlySpeed = v end)
CreateToggle(page, "NoClip", false, function(v) Config.NoClip = v end)
CreateSection(page, "Protection")
CreateToggle(page, "God Mode", false, function(v) Config.GodMode = v end)

page = Pages["Visuals"]
CreateSection(page, "ESP")
CreateToggle(page, "Enable ESP", false, function(v)
    Config.ESP = v
    if v then
        for _, p in pairs(Players:GetPlayers()) do CreateESP(p) end
        Players.PlayerAdded:Connect(CreateESP)
    else
        for _, esp in pairs(ESPObjects) do if esp then esp:Destroy() end end
        ESPObjects = {}
    end
end)
CreateToggle(page, "Show Names", true, function(v) Config.ESPNames = v end)
CreateToggle(page, "Show Health", true, function(v) Config.ESPHealth = v end)
CreateToggle(page, "Show Distance", true, function(v) Config.ESPDistance = v end)
CreateSection(page, "Environment")
CreateToggle(page, "Full Bright", false, function(v)
    Config.FullBright = v
    Lighting.Brightness = v and 2 or 1
    Lighting.ClockTime = v and 14 or 12
    Lighting.GlobalShadows = not v
end)
CreateToggle(page, "Remove Fog", false, function(v)
    Config.RemoveFog = v
    Lighting.FogEnd = v and 100000 or 9e9
end)

page = Pages["Weapons"]
CreateSection(page, "Weapon Mods")
CreateToggle(page, "Infinite Ammo", false, function(v) Config.InfiniteAmmo = v end)
CreateToggle(page, "No Recoil", false, function(v) Config.NoRecoil = v end)

page = Pages["World"]
CreateSection(page, "Server")
CreateButton(page, "Server Hop", function() TeleportService:Teleport(game.PlaceId, LocalPlayer) end)
CreateButton(page, "Rejoin", function() TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer) end)

page = Pages["Misc"]
CreateSection(page, "Utilities")
CreateToggle(page, "Anti-AFK", false, function(v) Config.AntiAFK = v end)
CreateButton(page, "Respawn", function()
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.Health = 0
    end
end)

page = Pages["Settings"]
CreateSection(page, "Colors")
CreateButton(page, "Blue", function() Config.ThemeColor = Color3.fromRGB(88, 101, 242) end)
CreateButton(page, "Red", function() Config.ThemeColor = Color3.fromRGB(237, 66, 69) end)
CreateButton(page, "Green", function() Config.ThemeColor = Color3.fromRGB(67, 181, 129) end)
CreateButton(page, "Orange", function() Config.ThemeColor = Color3.fromRGB(250, 166, 26) end)
CreateButton(page, "Purple", function() Config.ThemeColor = Color3.fromRGB(155, 89, 182) end)
CreateSection(page, "System")
CreateButton(page, "Destroy Menu", function()
    ScreenGui:Destroy()
    for _, conn in pairs(Connections) do if conn then conn:Disconnect() end end
end)

-- Open first page
task.wait(0.1)
if Sidebar:FindFirstChild("TextButton") then
    Sidebar:FindFirstChild("TextButton").MouseButton1Click:Fire()
end

-- F1 Toggle
UserInputService.InputBegan:Connect(function(input, gp)
    if not gp and input.KeyCode == Enum.KeyCode.F1 then
        Main.Visible = not Main.Visible
    end
end)

game:GetService("StarterGui"):SetCore("SendNotification", {
    Title = "MMStorePvP",
    Text = "Loaded! Press F1",
    Duration = 5
})

print("MMStorePvP v2.0 loaded successfully!")
end

-- Wait for key system
print("MMStorePvP - Waiting for key...")
