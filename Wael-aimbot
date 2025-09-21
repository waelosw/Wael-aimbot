local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- ⚙️ Paramètres FOV
local FOV_RADIUS = 120
local FOV_COLOR = Color3.fromRGB(255, 0, 0)
local aimbotEnabled = true
local lockEnabled = false
local lockedTarget = nil

-- 🎯 Cercle FOV fixe
local fovCircle = Drawing.new("Circle")
fovCircle.Visible = true
fovCircle.Radius = FOV_RADIUS
fovCircle.Color = FOV_COLOR
fovCircle.Thickness = 2
fovCircle.Filled = false
fovCircle.Transparency = 1
fovCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)

RunService.RenderStepped:Connect(function()
    fovCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
end)

-- 🔍 Fonction pour trouver le joueur le plus proche dans le cercle
local function getClosestTarget()
    local closest = nil
    local shortestDistance = math.huge

    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Head") then
            local head = player.Character.Head
            local screenPos, visible = Camera:WorldToViewportPoint(head.Position)
            if visible then
                local distance = (Vector2.new(screenPos.X, screenPos.Y) - fovCircle.Position).Magnitude
                if distance < FOV_RADIUS and distance < shortestDistance then
                    shortestDistance = distance
                    closest = head
                end
            end
        end
    end

    return closest
end

-- 🎯 Aimbot actif
RunService.RenderStepped:Connect(function()
    if aimbotEnabled then
        if lockEnabled and lockedTarget then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, lockedTarget.Position)
        else
            local target = getClosestTarget()
            if target then
                Camera.CFrame = CFrame.new(Camera.CFrame.Position, target.Position)
            end
        end
    end
end)

-- 🧩 Interface mobile en haut à gauche
local gui = Instance.new("ScreenGui", game:GetService("CoreGui"))

-- 📸 Logo WDR
local logo = Instance.new("ImageLabel", gui)
logo.Size = UDim2.new(0, 40, 0, 40)
logo.Position = UDim2.new(0, 10, 0, 10)
logo.BackgroundTransparency = 1
logo.Image = "rbxassetid://15191180804" -- Ton logo WDR

-- 🟢 Bouton Aimbot ON/OFF
local toggleBtn = Instance.new("TextButton", gui)
toggleBtn.Size = UDim2.new(0, 140, 0, 40)
toggleBtn.Position = UDim2.new(0, 60, 0, 10)
toggleBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleBtn.Font = Enum.Font.GothamBold
toggleBtn.TextSize = 16
toggleBtn.Text = "🟢 Aimbot ON"
toggleBtn.BorderSizePixel = 0

-- 🔘 Logique ON/OFF
toggleBtn.MouseButton1Click:Connect(function()
    aimbotEnabled = not aimbotEnabled
    toggleBtn.Text = aimbotEnabled and "🟢 Aimbot ON" or "🔴 Aimbot OFF"
end)

-- 🔒 Bouton Bloquer cible
local lockBtn = Instance.new("TextButton", gui)
lockBtn.Size = UDim2.new(0, 140, 0, 40)
lockBtn.Position = UDim2.new(0, 60, 0, 55)
lockBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
lockBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
lockBtn.Font = Enum.Font.GothamBold
lockBtn.TextSize = 16
lockBtn.Text = "🎯 Verrouiller cible"
lockBtn.BorderSizePixel = 0

-- 🧠 Logique du verrouillage
lockBtn.MouseButton1Click:Connect(function()
    if not lockEnabled then
        lockedTarget = getClosestTarget()
        if lockedTarget then
            lockEnabled = true
            lockBtn.Text = "🔓 Déverrouiller"
        end
    else
        lockEnabled = false
        lockedTarget = nil
        lockBtn.Text = "🎯 Verrouiller cible"
    end
end)
