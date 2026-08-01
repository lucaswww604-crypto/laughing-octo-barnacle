-- DUELOS FACA VS ARMA | by Lucas | Delta Mobile

local LP = game:GetService("Players").LocalPlayer
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera

local states = {Aimbot=false, ESP=false, Speed=false, InfJump=false}
local Conns = {}

local function disco(n)
    if Conns[n] then pcall(function() Conns[n]:Disconnect() end); Conns[n]=nil end
end

-- CHECA TIME CORRETAMENTE
local function isEnemy(p)
    if p == LP then return false end
    -- Tenta pegar o time pelo nome do team
    local myTeam = LP.Team
    local pTeam = p.Team
    -- Se nao tem time configurado, ignora
    if myTeam == nil and pTeam == nil then return false end
    if myTeam == nil or pTeam == nil then return true end
    -- So e inimigo se for de time diferente
    return myTeam ~= pTeam
end

local function getHRP(p) return p.Character and p.Character:FindFirstChild("HumanoidRootPart") end
local function getHum(p) return p.Character and p.Character:FindFirstChildOfClass("Humanoid") end
local function getHead(p) return p.Character and p.Character:FindFirstChild("Head") end

-- PEGA INIMIGO MAIS PROXIMO DO CENTRO DA TELA
local function getTarget()
    local best, bestDist = nil, math.huge
    local cx = Camera.ViewportSize.X / 2
    local cy = Camera.ViewportSize.Y / 2
    for _, p in ipairs(Players:GetPlayers()) do
        if isEnemy(p) then
            local hum = getHum(p)
            local hrp = getHRP(p)
            if hum and hum.Health > 0 and hrp then
                local sp, vis = Camera:WorldToViewportPoint(hrp.Position)
                if vis and sp.Z > 0 then
                    local d = math.sqrt((sp.X-cx)^2 + (sp.Y-cy)^2)
                    if d < bestDist then
                        bestDist = d
                        best = p
                    end
                end
            end
        end
    end
    return best
end

-- AIMBOT TRAVADO - usa lerp alto pra nao sair
local function setAimbot(on)
    disco("aimbot")
    if not on then return end
    Conns["aimbot"] = RunService.RenderStepped:Connect(function()
        local t = getTarget()
        if not t then return end
        local head = getHead(t)
        local hrp = getHRP(t)
        if not hrp then return end
        local hum = getHum(t)
        if not hum or hum.Health <= 0 then return end
        -- Mira na cabeca se tiver, senao no corpo
        local pos = head and head.Position or hrp.Position
        pcall(function()
            -- Lerp 0.8 = muito travado, quase instantaneo
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, pos)
        end)
    end)
end

-- ESP COM HIGHLIGHT
local espObjs = {}
local function setESP(on)
    disco("esp")
    for _, h in pairs(espObjs) do pcall(function() h:Destroy() end) end
    espObjs = {}
    if not on then return end
    Conns["esp"] = RunService.Heartbeat:Connect(function()
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= LP and p.Character then
                if not espObjs[p] or not espObjs[p].Parent then
                    local h = Instance.new("Highlight")
                    h.FillColor = isEnemy(p) and Color3.fromRGB(255,50,50) or Color3.fromRGB(0,100,255)
                    h.OutlineColor = isEnemy(p) and Color3.fromRGB(255,220,0) or Color3.fromRGB(255,255,255)
                    h.FillTransparency = 0.4
                    h.OutlineTransparency = 0
                    h.Adornee = p.Character
                    h.Parent = p.Character
                    espObjs[p] = h
                else
                    -- Atualiza cor se time mudar
                    espObjs[p].FillColor = isEnemy(p) and Color3.fromRGB(255,50,50) or Color3.fromRGB(0,100,255)
                end
            end
        end
        for p, h in pairs(espObjs) do
            if not p.Parent then pcall(function() h:Destroy() end); espObjs[p]=nil end
        end
    end)
end

-- SPEED
local function setSpeed(on)
    disco("speed")
    if on then
        Conns["speed"] = RunService.Heartbeat:Connect(function()
            local c = LP.Character
            if c then local h = c:FindFirstChildOfClass("Humanoid")
                if h then h.WalkSpeed = 50 end end
        end)
    else
        local c = LP.Character
        if c then local h = c:FindFirstChildOfClass("Humanoid")
            if h then h.WalkSpeed = 16 end end
    end
end

-- INF JUMP
local function setInfJump(on)
    disco("infjump")
    if on then
        Conns["infjump"] = UIS.JumpRequest:Connect(function()
            local c = LP.Character
            if c then local h = c:FindFirstChildOfClass("Humanoid")
                if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end end
        end)
    end
end

-- ============ GUI ============
local pgui = LP:WaitForChild("PlayerGui")
local old = pgui:FindFirstChild("DuelosGUI")
if old then old:Destroy() end

local gui = Instance.new("ScreenGui")
gui.Name = "DuelosGUI"
gui.ResetOnSpawn = false
gui.Parent = pgui

-- BOTAO ABRIR
local abrir = Instance.new("TextButton")
abrir.Size = UDim2.new(0, 110, 0, 40)
abrir.Position = UDim2.new(0, 10, 0, 10)
abrir.BackgroundColor3 = Color3.fromRGB(200, 30, 30)
abrir.Text = "ABRIR MENU"
abrir.TextColor3 = Color3.fromRGB(255, 255, 255)
abrir.Font = Enum.Font.GothamBold
abrir.TextSize = 14
abrir.Parent = gui
Instance.new("UICorner", abrir).CornerRadius = UDim.new(0, 10)

-- MAIN
local main = Instance.new("Frame")
main.Size = UDim2.new(0, 230, 0, 260)
main.Position = UDim2.new(0.5, -115, 0.5, -130)
main.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
main.BorderSizePixel = 0
main.Visible = false
main.Active = true
main.Parent = gui
Instance.new("UICorner", main).CornerRadius = UDim.new(0, 12)
local ms = Instance.new("UIStroke", main)
ms.Color = Color3.fromRGB(255, 50, 50)
ms.Thickness = 2

-- TITULO
local titulo = Instance.new("TextLabel")
titulo.Size = UDim2.new(1, 0, 0, 42)
titulo.BackgroundColor3 = Color3.fromRGB(200, 30, 30)
titulo.Text = "DUELOS FACA VS ARMA"
titulo.TextColor3 = Color3.fromRGB(255, 255, 255)
titulo.Font = Enum.Font.GothamBold
titulo.TextSize = 14
titulo.Parent = main
Instance.new("UICorner", titulo).CornerRadius = UDim.new(0, 12)

-- FECHAR
local fechar = Instance.new("TextButton")
fechar.Size = UDim2.new(0, 34, 0, 34)
fechar.Position = UDim2.new(1, -38, 0, 4)
fechar.BackgroundColor3 = Color3.fromRGB(120, 0, 0)
fechar.Text = "X"
fechar.TextColor3 = Color3.fromRGB(255, 255, 255)
fechar.Font = Enum.Font.GothamBold
fechar.TextSize = 15
fechar.Parent = main
Instance.new("UICorner", fechar).CornerRadius = UDim.new(0, 8)

abrir.MouseButton1Click:Connect(function()
    main.Visible = not main.Visible
    abrir.Text = main.Visible and "FECHAR" or "ABRIR MENU"
end)
fechar.MouseButton1Click:Connect(function()
    main.Visible = false
    abrir.Text = "ABRIR MENU"
end)

-- ARRASTAR
local drag, dS, dP = false, nil, nil
main.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.Touch
    or i.UserInputType == Enum.UserInputType.MouseButton1 then
        drag=true; dS=i.Position; dP=main.Position
    end
end)
UIS.InputChanged:Connect(function(i)
    if drag and (i.UserInputType == Enum.UserInputType.Touch
    or i.UserInputType == Enum.UserInputType.MouseMovement) then
        local d = i.Position - dS
        main.Position = UDim2.new(dP.X.Scale, dP.X.Offset+d.X, dP.Y.Scale, dP.Y.Offset+d.Y)
    end
end)
UIS.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.Touch
    or i.UserInputType == Enum.UserInputType.MouseButton1 then drag=false end
end)

-- TOGGLES
local function makeToggle(txt, key, cor, y)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(0.9, 0, 0, 46)
    row.Position = UDim2.new(0.05, 0, 0, y)
    row.BackgroundColor3 = Color3.fromRGB(20, 20, 28)
    row.BorderSizePixel = 0
    row.Parent = main
    Instance.new("UICorner", row).CornerRadius = UDim.new(0, 8)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(0.6, 0, 1, 0)
    lbl.Position = UDim2.new(0, 10, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = txt
    lbl.TextColor3 = Color3.fromRGB(220, 220, 220)
    lbl.Font = Enum.Font.GothamBold
    lbl.TextSize = 12
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = row

    local tog = Instance.new("TextButton")
    tog.Size = UDim2.new(0, 58, 0, 30)
    tog.Position = UDim2.new(1, -64, 0.5, -15)
    tog.BackgroundColor3 = Color3.fromRGB(50, 50, 55)
    tog.Text = "OFF"
    tog.TextColor3 = Color3.fromRGB(160, 160, 160)
    tog.Font = Enum.Font.GothamBold
    tog.TextSize = 13
    tog.Parent = row
    Instance.new("UICorner", tog).CornerRadius = UDim.new(0, 10)

    tog.MouseButton1Click:Connect(function()
        states[key] = not states[key]
        if states[key] then
            tog.Text = "ON"
            tog.BackgroundColor3 = cor
            tog.TextColor3 = Color3.fromRGB(255, 255, 255)
        else
            tog.Text = "OFF"
            tog.BackgroundColor3 = Color3.fromRGB(50, 50, 55)
            tog.TextColor3 = Color3.fromRGB(160, 160, 160)
        end
        if key == "Aimbot" then setAimbot(states[key]) end
        if key == "ESP" then setESP(states[key]) end
        if key == "Speed" then setSpeed(states[key]) end
        if key == "InfJump" then setInfJump(states[key]) end
    end)
end

makeToggle("Aimbot (so inimigos)", "Aimbot",  Color3.fromRGB(255,50,50),   50)
makeToggle("ESP Inimigo/Aliado",   "ESP",      Color3.fromRGB(0,255,80),    104)
makeToggle("Speed Hack x3",        "Speed",    Color3.fromRGB(0,220,100),   158)
makeToggle("Infinite Jump",        "InfJump",  Color3.fromRGB(0,150,255),   212)

local cred = Instance.new("TextLabel")
cred.Size = UDim2.new(1, 0, 0, 14)
cred.Position = UDim2.new(0, 0, 0, 244)
cred.BackgroundTransparency = 1
cred.Text = "by Lucas | Delta Mobile"
cred.TextColor3 = Color3.fromRGB(60, 40, 40)
cred.Font = Enum.Font.Gotham
cred.TextSize = 10
cred.Parent = main

LP.CharacterAdded:Connect(function()
    task.wait(1)
    if states.Speed then setSpeed(true) end
    if states.InfJump then setInfJump(true) end
    if states.ESP then setESP(true) end
    if [states.Ai](https://states.Ai)mbot then setAimbot(true) end
end)

print("DUELOS CARREGADO | by Lucas")
