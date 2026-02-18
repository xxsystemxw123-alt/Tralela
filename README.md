local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local VirtualUser = game:GetService("VirtualUser")
local StarterGui = game:GetService("StarterGui")
local TextChatService = game:GetService("TextChatService")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera

-- Función para enviar mensaje por chat
local function sendChatMessage(message)
    pcall(function()
        if TextChatService and TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
            -- Nuevo sistema de chat
            local channels = TextChatService:WaitForChild("TextChannels")
            if channels then
                local generalChannel = channels:FindFirstChild("RBXGeneral")
                if generalChannel then
                    generalChannel:SendAsync(message)
                end
            end
        else
            -- Sistema de chat antiguo
            local chat = game:GetService("Chat")
            if chat and LocalPlayer.Character then
                chat:Chat(LocalPlayer.Character.Head, message, Enum.ChatColor.Blue)
            end
        end
    end)
end

-- Mensaje de carga (notificación y chat)
StarterGui:SetCore("SendNotification", {
    Title = "XS HUB",
    Text = "[ XS HUB ] Loaded! creator: Admin_Zzz",
    Duration = 5
})
print("[ XS HUB ] Loaded! creator: Admin_Zzz")
sendChatMessage("[ XS hub ] Loaded! creator: Admin_Zzz")

-- --- VARIABLES GLOBALES ---
_G.selectedPart = nil
_G.selectedHighlight = nil
_G.floatSpeed = 10 
_G.flySpeed = 1.5   
_G.isFlying = false
_G.hiddenfling = false 
_G.antiFling = false
_G.followCamera = false
_G.followDistance = 15
_G.initialRotation = CFrame.new()
_G.initialPosition = Vector3.new()
_G.moveDirection = Vector3.new(0, 0, 0)
_G.targetDirection = Vector3.new(0, 0, 0)
_G.currentDirection = ""
_G.wasFlyingBeforeObject = false
_G.flingThread = nil

-- Variables para troll
_G.bangActive = false
_G.faceBangActive = false
_G.sitActive = false
_G.suckActive = false
_G.bangTarget = nil
_G.faceBangTarget = nil
_G.sitTarget = nil
_G.suckTarget = nil
_G.bangConnection = nil
_G.faceBangConnection = nil
_G.sitConnection = nil
_G.suckConnection = nil
_G.trollSpeed = 20

-- Variables para Fly Car
_G.flyCarActive = false
_G.flyCarSpeed = 50
_G.flyCarBV = nil
_G.flyCarBG = nil
_G.flyCarMoving = false
_G.flyCarDirection = 0 -- 1 para adelante, -1 para atrás, 0 para parado
_G.flyCarMoveConnection = nil

-- --- SIMULACIÓN ---
local function setupSimulationRadius()
    pcall(function()
        RunService.Heartbeat:Connect(function()
            sethiddenproperty(LocalPlayer, "SimulationRadius", math.huge)
            sethiddenproperty(LocalPlayer, "MaxSimulationRadius", math.huge)
        end)
    end)
end
setupSimulationRadius()

-- --- UTILIDADES ---
local function round(obj, radius)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, radius or 6)
    corner.Parent = obj
end

local function addStroke(obj, thickness, color)
    local stroke = Instance.new("UIStroke")
    stroke.Thickness = thickness or 1
    stroke.Color = color or Color3.fromRGB(60, 60, 70)
    stroke.Parent = obj
end

local function clearPrevious()
    if _G.selectedPart and _G.selectedPart.Parent then
        for _, v in ipairs(_G.selectedPart:GetChildren()) do
            if v.Name == "ControlVelocity" or v.Name == "ControlGyro" or v.Name == "FollowBP" or v.Name == "FollowBG" or v.Name == "AntiGravity" then 
                v:Destroy() 
            end
        end
    end
    if _G.selectedHighlight and _G.selectedHighlight.Parent then 
        _G.selectedHighlight:Destroy() 
    end
    _G.selectedPart = nil
    _G.selectedHighlight = nil
end

-- --- FUNCIÓN DE ARRASTRE ---
local function makeDraggable(frame)
    local dragging, dragInput, dragStart, startPos
    frame.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = frame.Position
        end
    end)
    frame.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

-- --- CONTROL DE OBJETOS ---
local function ProcessPart(part)
    if not part then return end
    
    for _, child in ipairs(part:GetChildren()) do
        if child:IsA("BodyVelocity") or child:IsA("BodyAngularVelocity") or child:IsA("BodyGyro") or child.Name == "ControlVelocity" or child.Name == "ControlGyro" then
            child:Destroy()
        end
    end
    
    local bv = Instance.new("BodyVelocity")
    bv.Name = "ControlVelocity"
    bv.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
    bv.Velocity = _G.moveDirection * _G.floatSpeed
    bv.P = 1250
    bv.Parent = part
    
    local bg = Instance.new("BodyGyro")
    bg.Name = "ControlGyro"
    bg.P = 9e4
    bg.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
    bg.CFrame = part.CFrame
    bg.Parent = part
end

local function UpdateVelocity(part)
    if not part or not part.Parent then return end
    
    local bv = part:FindFirstChild("ControlVelocity")
    if bv and bv:IsA("BodyVelocity") then
        bv.Velocity = _G.moveDirection * _G.floatSpeed
    end
end

local function getCameraRelativeDirection(direction)
    if direction.Y ~= 0 then return direction end
    local look = Camera.CFrame.LookVector
    local right = Camera.CFrame.RightVector
    local lookFlat = Vector3.new(look.X, 0, look.Z).Unit
    local rightFlat = Vector3.new(right.X, 0, right.Z).Unit
    if direction.Z > 0 then
        return lookFlat
    elseif direction.Z < 0 then
        return -lookFlat
    elseif direction.X > 0 then
        return rightFlat
    elseif direction.X < 0 then
        return -rightFlat
    end
    return direction
end

local function resetArrowColors(buttons)
    for _, btn in pairs(buttons) do
        btn.BackgroundColor3 = Color3.fromRGB(45, 45, 50)
    end
end

local function ClearForces(part)
    if not part or not part.Parent then return end
    
    for _, child in ipairs(part:GetChildren()) do
        if child:IsA("BodyVelocity") or child:IsA("BodyPosition") or child:IsA("BodyGyro") or 
           child.Name == "ControlVelocity" or child.Name == "ControlGyro" then
            child:Destroy()
        end
    end
end

local function ResetPreviousObject()
    if _G.selectedPart and _G.selectedPart.Parent then
        ClearForces(_G.selectedPart)
    end
    
    if _G.selectedHighlight and _G.selectedHighlight.Parent then
        _G.selectedHighlight:Destroy()
    end
end

-- --- FLING FUNCTION ---
local function fling()
    local lp = Players.LocalPlayer
    local c, hrp, vel, movel = nil, nil, nil, 0.1
    
    while _G.hiddenfling do
        RunService.Heartbeat:Wait()
        c = lp.Character
        hrp = c and c:FindFirstChild("HumanoidRootPart")
        
        if hrp then
            vel = hrp.Velocity
            hrp.Velocity = vel * 10000 + Vector3.new(0, 10000, 0)
            RunService.RenderStepped:Wait()
            hrp.Velocity = vel
            RunService.Stepped:Wait()
            hrp.Velocity = vel + Vector3.new(0, movel, 0)
            movel = -movel
        end
    end
end

-- --- FUNCIONES TROLL ---
local function getTargetPlayer(username)
    if username and username ~= "" then
        for _, player in ipairs(Players:GetPlayers()) do
            if player.Name:lower():sub(1, #username) == username:lower() or 
               player.DisplayName:lower():sub(1, #username) == username:lower() then
                return player
            end
        end
    end
    return nil
end

local function deactivateAllTroll()
    if _G.bangActive then
        if _G.bangConnection then
            _G.bangConnection:Disconnect()
            _G.bangConnection = nil
        end
        _G.bangActive = false
        _G.bangTarget = nil
    end
    
    if _G.faceBangActive then
        if _G.faceBangConnection then
            _G.faceBangConnection:Disconnect()
            _G.faceBangConnection = nil
        end
        _G.faceBangActive = false
        _G.faceBangTarget = nil
    end
    
    if _G.sitActive then
        if _G.sitConnection then
            _G.sitConnection:Disconnect()
            _G.sitConnection = nil
        end
        _G.sitActive = false
        _G.sitTarget = nil
    end
    
    if _G.suckActive then
        if _G.suckConnection then
            _G.suckConnection:Disconnect()
            _G.suckConnection = nil
        end
        _G.suckActive = false
        _G.suckTarget = nil
    end
    
    local hrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    if hrp then
        for _, child in ipairs(hrp:GetChildren()) do
            if child:IsA("BodyVelocity") or child:IsA("BodyPosition") or child:IsA("BodyGyro") then
                child:Destroy()
            end
        end
    end
    
    local char = LocalPlayer.Character
    if char then
        local animate = char:FindFirstChild("Animate")
        if animate then
            animate.Disabled = false
        end
        local humanoid = char:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.Sit = false
        end
    end
end

-- BANG: Mi torso choca contra su espalda, mirando hacia el
local function toggleBang(targetPlayer)
    if _G.bangActive then
        if _G.bangConnection then
            _G.bangConnection:Disconnect()
            _G.bangConnection = nil
        end
        _G.bangActive = false
        _G.bangTarget = nil
        
        if _G.isFlying then
            StartFly()
        else
            local hrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            if hrp then
                for _, child in ipairs(hrp:GetChildren()) do
                    if child:IsA("BodyVelocity") or child:IsA("BodyPosition") or child:IsA("BodyGyro") then
                        child:Destroy()
                    end
                end
            end
        end
        return
    end
    
    if not targetPlayer or not targetPlayer.Character then return end
    
    deactivateAllTroll()
    
    _G.bangTarget = targetPlayer
    _G.bangActive = true
    
    local lastTime = tick()
    local direction = 1
    
    local function bangLoop()
        local targetChar = _G.bangTarget.Character
        local myChar = LocalPlayer.Character
        
        if not targetChar or not myChar then
            if _G.bangConnection then
                _G.bangConnection:Disconnect()
                _G.bangConnection = nil
            end
            _G.bangActive = false
            return
        end
        
        local targetRoot = targetChar:FindFirstChild("HumanoidRootPart") or targetChar:FindFirstChild("Torso")
        local myHrp = myChar:FindFirstChild("HumanoidRootPart")
        
        if not targetRoot or not myHrp then return end
        
        if tick() - lastTime > 0.3 then
            direction = direction * -1
            lastTime = tick()
        end
        
        local behindPos = targetRoot.Position - targetRoot.CFrame.LookVector * 1.2
        behindPos = Vector3.new(behindPos.X, targetRoot.Position.Y, behindPos.Z)
        
        local offset = targetRoot.CFrame.LookVector * direction * 1.0
        local targetPos = behindPos + offset
        
        local bp = myHrp:FindFirstChild("BangBP") or Instance.new("BodyPosition")
        bp.Name = "BangBP"
        bp.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
        bp.P = 10000
        bp.D = 500
        bp.Position = targetPos
        bp.Parent = myHrp
        
        local bg = myHrp:FindFirstChild("BangBG") or Instance.new("BodyGyro")
        bg.Name = "BangBG"
        bg.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
        bg.CFrame = CFrame.new(myHrp.Position, targetRoot.Position)
        bg.Parent = myHrp
    end
    
    bangLoop()
    _G.bangConnection = RunService.Heartbeat:Connect(bangLoop)
end

-- FACE BANG: el jugador se sienta mientras su cara choca
local function toggleFaceBang(targetPlayer)
    if _G.faceBangActive then
        if _G.faceBangConnection then
            _G.faceBangConnection:Disconnect()
            _G.faceBangConnection = nil
        end
        _G.faceBangActive = false
        _G.faceBangTarget = nil
        
        if _G.isFlying then
            StartFly()
        else
            local hrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            if hrp then
                for _, child in ipairs(hrp:GetChildren()) do
                    if child:IsA("BodyVelocity") or child:IsA("BodyPosition") or child:IsA("BodyGyro") then
                        child:Destroy()
                    end
                end
            end
        end
        
        local char = LocalPlayer.Character
        if char then
            local humanoid = char:FindFirstChildOfClass("Humanoid")
            if humanoid then
                humanoid.Sit = false
            end
        end
        return
    end
    
    if not targetPlayer or not targetPlayer.Character then return end
    
    deactivateAllTroll()
    
    _G.faceBangTarget = targetPlayer
    _G.faceBangActive = true
    
    local char = LocalPlayer.Character
    if char then
        local humanoid = char:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.Sit = true
        end
    end
    
    local lastTime = tick()
    local direction = 1
    
    local function faceBangLoop()
        local targetChar = _G.faceBangTarget.Character
        local myChar = LocalPlayer.Character
        
        if not targetChar or not myChar then
            if _G.faceBangConnection then
                _G.faceBangConnection:Disconnect()
                _G.faceBangConnection = nil
            end
            _G.faceBangActive = false
            return
        end
        
        local targetHead = targetChar:FindFirstChild("Head")
        local myHrp = myChar:FindFirstChild("HumanoidRootPart")
        local myHead = myChar:FindFirstChild("Head")
        
        if not targetHead or not myHrp or not myHead then return end
        
        if tick() - lastTime > 0.2 then
            direction = direction * -1
            lastTime = tick()
        end
        
        local basePos = targetHead.Position + targetHead.CFrame.LookVector * 1.0
        local targetHeight = targetHead.Position.Y
        local myHeightOffset = (myHead.Size.Y / 2)
        
        basePos = Vector3.new(basePos.X, targetHeight - myHeightOffset + 0.5, basePos.Z)
        
        local offset = targetHead.CFrame.LookVector * direction * 0.8
        local targetPos = basePos + offset
        
        local bp = myHrp:FindFirstChild("FaceBangBP") or Instance.new("BodyPosition")
        bp.Name = "FaceBangBP"
        bp.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
        bp.P = 10000
        bp.D = 500
        bp.Position = targetPos
        bp.Parent = myHrp
        
        local bg = myHrp:FindFirstChild("FaceBangBG") or Instance.new("BodyGyro")
        bg.Name = "FaceBangBG"
        bg.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
        bg.CFrame = CFrame.new(myHrp.Position, targetHead.Position)
        bg.Parent = myHrp
    end
    
    faceBangLoop()
    _G.faceBangConnection = RunService.Heartbeat:Connect(faceBangLoop)
end

-- SIT: pegado a la cabeza, mirando hacia donde él mira
local function toggleSit(targetPlayer)
    if _G.sitActive then
        if _G.sitConnection then
            _G.sitConnection:Disconnect()
            _G.sitConnection = nil
        end
        _G.sitActive = false
        _G.sitTarget = nil
        
        if _G.isFlying then
            StartFly()
        else
            local hrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            if hrp then
                for _, child in ipairs(hrp:GetChildren()) do
                    if child:IsA("BodyVelocity") or child:IsA("BodyPosition") or child:IsA("BodyGyro") then
                        child:Destroy()
                    end
                end
            end
        end
        
        local char = LocalPlayer.Character
        if char then
            local humanoid = char:FindFirstChildOfClass("Humanoid")
            if humanoid then
                humanoid.Sit = false
            end
        end
        return
    end
    
    if not targetPlayer or not targetPlayer.Character then return end
    
    deactivateAllTroll()
    
    _G.sitTarget = targetPlayer
    _G.sitActive = true
    
    local char = LocalPlayer.Character
    if char then
        local humanoid = char:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.Sit = true
        end
    end
    
    local function sitLoop()
        local targetChar = _G.sitTarget.Character
        local myChar = LocalPlayer.Character
        
        if not targetChar or not myChar then
            if _G.sitConnection then
                _G.sitConnection:Disconnect()
                _G.sitConnection = nil
            end
            _G.sitActive = false
            return
        end
        
        local targetHead = targetChar:FindFirstChild("Head")
        local myHrp = myChar:FindFirstChild("HumanoidRootPart")
        
        if not targetHead or not myHrp then return end
        
        local sitPos = targetHead.Position + Vector3.new(0, 0.8, 0)
        
        local bp = myHrp:FindFirstChild("SitBP") or Instance.new("BodyPosition")
        bp.Name = "SitBP"
        bp.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
        bp.P = 10000
        bp.D = 500
        bp.Position = sitPos
        bp.Parent = myHrp
        
        local bg = myHrp:FindFirstChild("SitBG") or Instance.new("BodyGyro")
        bg.Name = "SitBG"
        bg.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
        bg.CFrame = targetHead.CFrame
        bg.Parent = myHrp
    end
    
    sitLoop()
    _G.sitConnection = RunService.Heartbeat:Connect(sitLoop)
end

-- SUCK: mi cara contra su entrepierna, mirando de frente (recto como parado)
local function toggleSuck(targetPlayer)
    if _G.suckActive then
        if _G.suckConnection then
            _G.suckConnection:Disconnect()
            _G.suckConnection = nil
        end
        _G.suckActive = false
        _G.suckTarget = nil
        
        if _G.isFlying then
            StartFly()
        else
            local hrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            if hrp then
                for _, child in ipairs(hrp:GetChildren()) do
                    if child:IsA("BodyVelocity") or child:IsA("BodyPosition") or child:IsA("BodyGyro") then
                        child:Destroy()
                    end
                end
            end
        end
        
        local char = LocalPlayer.Character
        if char then
            local humanoid = char:FindFirstChildOfClass("Humanoid")
            if humanoid then
                humanoid.Sit = false
            end
        end
        return
    end
    
    if not targetPlayer or not targetPlayer.Character then return end
    
    deactivateAllTroll()
    
    _G.suckTarget = targetPlayer
    _G.suckActive = true
    
    local lastTime = tick()
    local direction = 1
    
    local function suckLoop()
        local targetChar = _G.suckTarget.Character
        local myChar = LocalPlayer.Character
        
        if not targetChar or not myChar then
            if _G.suckConnection then
                _G.suckConnection:Disconnect()
                _G.suckConnection = nil
            end
            _G.suckActive = false
            return
        end
        
        local targetRoot = targetChar:FindFirstChild("HumanoidRootPart") or targetChar:FindFirstChild("Torso")
        local myHrp = myChar:FindFirstChild("HumanoidRootPart")
        local myHead = myChar:FindFirstChild("Head")
        
        if not targetRoot or not myHrp or not myHead then return end
        
        if tick() - lastTime > 0.25 then
            direction = direction * -1
            lastTime = tick()
        end
        
        -- Posición de la entrepierna (más abajo que el torso)
        local groinPos = targetRoot.Position + Vector3.new(0, -2.0, 0)
        
        -- Altura para que mi cara (estando recto) choque con su entrepierna
        local targetHeight = groinPos.Y
        local myHeightOffset = (myHead.Size.Y / 2)
        
        -- Posición frente a la entrepierna (para que mire de frente)
        local frontPos = groinPos + targetRoot.CFrame.LookVector * 1.2
        local basePos = Vector3.new(frontPos.X, targetHeight - myHeightOffset + 0.3, frontPos.Z)
        
        local offset = targetRoot.CFrame.LookVector * direction * 1.0
        local targetPos = basePos + offset
        
        local bp = myHrp:FindFirstChild("SuckBP") or Instance.new("BodyPosition")
        bp.Name = "SuckBP"
        bp.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
        bp.P = 10000
        bp.D = 500
        bp.Position = targetPos
        bp.Parent = myHrp
        
        -- MIRAR DE FRENTE AL JUGADOR (recto, no acostado)
        local bg = myHrp:FindFirstChild("SuckBG") or Instance.new("BodyGyro")
        bg.Name = "SuckBG"
        bg.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
        bg.CFrame = CFrame.new(myHrp.Position, targetRoot.Position) -- Mirar al torso del jugador
        bg.Parent = myHrp
    end
    
    suckLoop()
    _G.suckConnection = RunService.Heartbeat:Connect(suckLoop)
end

-- --- FUNCIONES FLY CAR (MEJORADAS) ---
local function toggleFlyCar()
    if _G.flyCarActive then
        -- Desactivar Fly Car
        local hrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        if hrp then
            if _G.flyCarBV and _G.flyCarBV.Parent then
                _G.flyCarBV:Destroy()
            end
            if _G.flyCarBG and _G.flyCarBG.Parent then
                _G.flyCarBG:Destroy()
            end
        end
        _G.flyCarBV = nil
        _G.flyCarBG = nil
        _G.flyCarActive = false
        _G.flyCarMoving = false
        _G.flyCarDirection = 0
        if flyCarBtn then
            flyCarBtn.Text = "OFF"
            flyCarBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 50) -- Gris cuando está OFF
        end
        if flyCarMoveConnection then
            flyCarMoveConnection:Disconnect()
            flyCarMoveConnection = nil
        end
    else
        -- Activar Fly Car
        local hrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        if not hrp then return end
        
        _G.flyCarBV = Instance.new("BodyVelocity", hrp)
        _G.flyCarBG = Instance.new("BodyGyro", hrp)
        _G.flyCarBV.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
        
        -- Conectar al RenderStepped para mantener el BodyGyro
        game:GetService('RunService').RenderStepped:Connect(function()
            if _G.flyCarBG and _G.flyCarBG.Parent then
                _G.flyCarBG.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
                _G.flyCarBG.D = 5000
                _G.flyCarBG.P = 100000
                _G.flyCarBG.CFrame = Camera.CFrame
            end
        end)
        
        _G.flyCarActive = true
        if flyCarBtn then
            flyCarBtn.Text = "ON"
            flyCarBtn.BackgroundColor3 = Color3.fromRGB(65, 105, 65) -- Verde cuando está ON
        end
    end
end

-- Función para mover hacia adelante (toggle)
local function flyCarToggleForward()
    if not _G.flyCarActive or not _G.flyCarBV then 
        return 
    end
    
    if _G.flyCarDirection == 1 then
        -- Si ya está yendo adelante, parar
        _G.flyCarDirection = 0
        _G.flyCarMoving = false
        if flyCarMoveConnection then
            flyCarMoveConnection:Disconnect()
            flyCarMoveConnection = nil
        end
        _G.flyCarBV.Velocity = Vector3.new(0,0,0)
    else
        -- Si está parado o yendo atrás, empezar a ir adelante
        _G.flyCarDirection = 1
        _G.flyCarMoving = true
        
        -- Conectar al Heartbeat para movimiento continuo
        if flyCarMoveConnection then
            flyCarMoveConnection:Disconnect()
        end
        
        flyCarMoveConnection = RunService.Heartbeat:Connect(function()
            if _G.flyCarActive and _G.flyCarBV and _G.flyCarDirection == 1 then
                _G.flyCarBV.Velocity = Camera.CFrame.LookVector * _G.flyCarSpeed
            end
        end)
    end
end

-- Función para mover hacia atrás (toggle)
local function flyCarToggleBackward()
    if not _G.flyCarActive or not _G.flyCarBV then 
        return 
    end
    
    if _G.flyCarDirection == -1 then
        -- Si ya está yendo atrás, parar
        _G.flyCarDirection = 0
        _G.flyCarMoving = false
        if flyCarMoveConnection then
            flyCarMoveConnection:Disconnect()
            flyCarMoveConnection = nil
        end
        _G.flyCarBV.Velocity = Vector3.new(0,0,0)
    else
        -- Si está parado o yendo adelante, empezar a ir atrás
        _G.flyCarDirection = -1
        _G.flyCarMoving = true
        
        -- Conectar al Heartbeat para movimiento continuo
        if flyCarMoveConnection then
            flyCarMoveConnection:Disconnect()
        end
        
        flyCarMoveConnection = RunService.Heartbeat:Connect(function()
            if _G.flyCarActive and _G.flyCarBV and _G.flyCarDirection == -1 then
                _G.flyCarBV.Velocity = Camera.CFrame.LookVector * -_G.flyCarSpeed
            end
        end)
    end
end

-- --- DETECCIONES ---
local function isPlayerOnSelectedPart()
    if not _G.selectedPart or not _G.selectedPart.Parent then return false end
    if not LocalPlayer.Character or not LocalPlayer.Character.Parent then return false end
    
    local rootPart = LocalPlayer.Character:FindFirstChild("HumanoidRootPart") or LocalPlayer.Character:FindFirstChild("Torso")
    if not rootPart then return false end
    
    local distance = (rootPart.Position - _G.selectedPart.Position).Magnitude
    return distance < 8
end

local function setupDeathDetection()
    LocalPlayer.CharacterAdded:Connect(function(character)
        if _G.isFlying then
            _G.isFlying = false
            task.wait(1)
            if flyB then
                flyB.Text = "FLY"
                flyB.BackgroundColor3 = Color3.fromRGB(45, 45, 50)
            end
        end
        
        -- Desactivar Fly Car al morir
        if _G.flyCarActive then
            _G.flyCarActive = false
            _G.flyCarBV = nil
            _G.flyCarBG = nil
            _G.flyCarMoving = false
            _G.flyCarDirection = 0
            if flyCarMoveConnection then
                flyCarMoveConnection:Disconnect()
                flyCarMoveConnection = nil
            end
        end
        
        deactivateAllTroll()
    end)
end

-- --- VUELO NORMAL ---
local function StartFly()
    local char = LocalPlayer.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local root = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso")
    
    if not hum or not root then return end
    
    if _G.isFlying then
        for _, state in ipairs(Enum.HumanoidStateType:GetEnumItems()) do
            hum:SetStateEnabled(state, false)
        end
        hum:ChangeState(Enum.HumanoidStateType.Swimming)
        
        local animate = char:FindFirstChild("Animate")
        if animate then
            animate.Disabled = true
        end
        
        spawn(function()
            local bg = Instance.new("BodyGyro", root)
            bg.maxTorque = Vector3.new(9e9, 9e9, 9e9)
            local bv = Instance.new("BodyVelocity", root)
            bv.maxForce = Vector3.new(9e9, 9e9, 9e9)
            
            while _G.isFlying and RunService.RenderStepped:Wait() do
                if not char.Parent or not hum or not hum.Parent then break end
                
                bg.cframe = Camera.CoordinateFrame
                if hum.MoveDirection.Magnitude > 0 then
                    bv.velocity = hum.MoveDirection * (45 * _G.flySpeed)
                else
                    bv.velocity = Vector3.new(0, 0.1, 0)
                end
            end
            
            if bg and bg.Parent then bg:Destroy() end
            if bv and bv.Parent then bv:Destroy() end
            
            if hum and hum.Parent then
                for _, state in ipairs(Enum.HumanoidStateType:GetEnumItems()) do
                    hum:SetStateEnabled(state, true)
                end
                hum:ChangeState(Enum.HumanoidStateType.RunningNoPhysics)
            end
            
            if animate and animate.Parent then
                animate.Disabled = false
            end
        end)
    else
        if hum and hum.Parent then
            for _, state in ipairs(Enum.HumanoidStateType:GetEnumItems()) do
                hum:SetStateEnabled(state, true)
            end
            hum:ChangeState(Enum.HumanoidStateType.RunningNoPhysics)
        end
        
        local animate = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Animate")
        if animate then
            animate.Disabled = false
        end
    end
end

local function setupObjectDetection()
    spawn(function()
        while true do
            task.wait(0.5)
            
            if _G.selectedPart and _G.selectedPart.Parent and isPlayerOnSelectedPart() then
                if not _G.wasFlyingBeforeObject and _G.isFlying then
                    _G.wasFlyingBeforeObject = true
                end
            end
            
            if _G.selectedPart and not _G.selectedPart.Parent then
                if isPlayerOnSelectedPart() or _G.wasFlyingBeforeObject then
                    if not _G.isFlying then
                        _G.isFlying = true
                        StartFly()
                        
                        if flyB then
                            flyB.Text = "FLY"
                            flyB.BackgroundColor3 = Color3.fromRGB(65, 105, 65)
                        end
                    end
                end
                
                _G.selectedPart = nil
                _G.wasFlyingBeforeObject = false
                
                if _G.selectedHighlight and _G.selectedHighlight.Parent then
                    _G.selectedHighlight:Destroy()
                    _G.selectedHighlight = nil
                end
            end
        end
    end)
end

local function updateSliderUI(dist, sliderBg, sliderCircle, distLabel)
    local clampedDist = math.clamp(dist, 5, 150)
    local relPos = (clampedDist - 5) / 145
    sliderCircle.Position = UDim2.new(relPos, -6, 0.5, -6)
    distLabel.Text = "🎯 " .. math.floor(clampedDist) .. "m"
    _G.followDistance = clampedDist
end

-- Bucle Principal
RunService.Heartbeat:Connect(function()
    pcall(function()
        sethiddenproperty(LocalPlayer, "SimulationRadius", math.huge)
        sethiddenproperty(LocalPlayer, "MaxSimulationRadius", math.huge)
    end)
    
    if _G.selectedPart and _G.selectedPart.Parent and not _G.followCamera then
        UpdateVelocity(_G.selectedPart)
    end
    
    if _G.followCamera and _G.selectedPart and _G.selectedPart.Parent and LocalPlayer.Character then
        ClearForces(_G.selectedPart)
        
        local character = LocalPlayer.Character
        local rootPart = character:FindFirstChild("HumanoidRootPart") or character:FindFirstChild("Torso")
        
        if rootPart then
            local targetPos = rootPart.Position + (Camera.CFrame.LookVector * _G.followDistance)
            
            local bp = Instance.new("BodyPosition")
            bp.Name = "FollowBP"
            bp.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
            bp.P = 20000
            bp.D = 800
            bp.Position = targetPos
            bp.Parent = _G.selectedPart
            
            local bg = Instance.new("BodyGyro")
            bg.Name = "FollowBG"
            bg.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
            bg.CFrame = _G.initialRotation
            bg.Parent = _G.selectedPart
        end
    end
end)

-- --- ANTIFLING ---
spawn(function()
    while true do
        RunService.Heartbeat:Wait()
        pcall(function()
            sethiddenproperty(LocalPlayer, "SimulationRadius", math.huge)
            sethiddenproperty(LocalPlayer, "MaxSimulationRadius", math.huge)
        end)
        if _G.antiFling and LocalPlayer.Character then
            local root = LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            if root then root.RotVelocity = Vector3.new(0,0,0) end
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= LocalPlayer and p.Character then
                    for _, v in pairs(p.Character:GetChildren()) do
                        if v:IsA("BasePart") then v.CanCollide = false end
                    end
                end
            end
        end
    end
end)

-- --- INICIAR DETECCIONES ---
setupDeathDetection()
setupObjectDetection()

-- --- CREAR DETECCIÓN PARA FLING ---
if not ReplicatedStorage:FindFirstChild("juisdfj0i32i0eidsuf0iok") then
    local detection = Instance.new("Decal")
    detection.Name = "juisdfj0i32i0eidsuf0iok"
    detection.Parent = ReplicatedStorage
end

-- --- INTERFAZ PRINCIPAL ---
local function CreateGUI()
    local sg = Instance.new("ScreenGui", LocalPlayer.PlayerGui)
    sg.Name = "XS hub (beta)"
    sg.ResetOnSpawn = false
    sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    
    -- CURSOR
    local cursor = Instance.new("Frame", sg)
    cursor.Name = "Cursor"
    cursor.Size = UDim2.new(0, 4, 0, 4)
    cursor.Position = UDim2.new(0.5, -2, 0.5, -2)
    cursor.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    cursor.BorderSizePixel = 0
    cursor.Visible = false
    round(cursor, 2)
    addStroke(cursor, 1, Color3.fromRGB(100, 100, 100))
    
    local cursorV = Instance.new("Frame", sg)
    cursorV.Name = "CursorV"
    cursorV.Size = UDim2.new(0, 1, 0, 8)
    cursorV.Position = UDim2.new(0.5, -0.5, 0.5, -4)
    cursorV.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    cursorV.BorderSizePixel = 0
    cursorV.Visible = false
    
    local cursorH = Instance.new("Frame", sg)
    cursorH.Name = "CursorH"
    cursorH.Size = UDim2.new(0, 8, 0, 1)
    cursorH.Position = UDim2.new(0.5, -4, 0.5, -0.5)
    cursorH.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    cursorH.BorderSizePixel = 0
    cursorH.Visible = false

    -- MAIN PANEL
    local main = Instance.new("Frame", sg)
    main.Name = "MainPanel"
    main.Size = UDim2.new(0, 350, 0, 620)
    main.Position = UDim2.new(0.6, 0, 0.1, 0)
    main.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
    main.BorderSizePixel = 0
    round(main, 10)
    addStroke(main, 1, Color3.fromRGB(60, 60, 70))
    makeDraggable(main)
    
    local uiScale = Instance.new("UIScale", main)
    uiScale.Scale = 1
    
    -- HEADER
    local header = Instance.new("Frame", main)
    header.Size = UDim2.new(1, 0, 0, 35)
    header.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
    header.BorderSizePixel = 0
    round(header, 10)
    
    local title = Instance.new("TextLabel", header)
    title.Size = UDim2.new(1, -50, 1, 0)
    title.Position = UDim2.new(0, 10, 0, 0)
    title.Text = "XS hub (beta)"
    title.TextColor3 = Color3.fromRGB(200, 200, 220)
    title.BackgroundTransparency = 1
    title.Font = Enum.Font.GothamBold
    title.TextSize = 14
    title.TextXAlignment = Enum.TextXAlignment.Left
    
    local scaleDown = Instance.new("TextButton", header)
    scaleDown.Size = UDim2.new(0, 20, 0, 20)
    scaleDown.Position = UDim2.new(1, -45, 0.5, -10)
    scaleDown.Text = "−"
    scaleDown.TextColor3 = Color3.fromRGB(220, 220, 220)
    scaleDown.BackgroundColor3 = Color3.fromRGB(35, 35, 40)
    scaleDown.Font = Enum.Font.GothamBold
    scaleDown.TextSize = 16
    round(scaleDown, 4)
    scaleDown.MouseButton1Click:Connect(function() 
        uiScale.Scale = math.max(0.5, uiScale.Scale - 0.1) 
    end)
    
    local scaleUp = Instance.new("TextButton", header)
    scaleUp.Size = UDim2.new(0, 20, 0, 20)
    scaleUp.Position = UDim2.new(1, -20, 0.5, -10)
    scaleUp.Text = "+"
    scaleUp.TextColor3 = Color3.fromRGB(220, 220, 220)
    scaleUp.BackgroundColor3 = Color3.fromRGB(35, 35, 40)
    scaleUp.Font = Enum.Font.GothamBold
    scaleUp.TextSize = 16
    round(scaleUp, 4)
    scaleUp.MouseButton1Click:Connect(function() 
        uiScale.Scale = math.min(1.5, uiScale.Scale + 0.1) 
    end)

    -- CONTENEDOR PRINCIPAL
    local container = Instance.new("Frame", main)
    container.Size = UDim2.new(0.95, 0, 0.85, 0)
    container.Position = UDim2.new(0.025, 0, 0.1, 0)
    container.BackgroundTransparency = 1
    
    -- COLUMNA IZQUIERDA (VOLAR + EXTRAS)
    local leftCol = Instance.new("Frame", container)
    leftCol.Size = UDim2.new(0.48, 0, 1, 0)
    leftCol.Position = UDim2.new(0, 0, 0, 0)
    leftCol.BackgroundTransparency = 1
    
    -- SECCIÓN VOLAR
    local flySection = Instance.new("Frame", leftCol)
    flySection.Size = UDim2.new(1, 0, 0.18, 0)
    flySection.Position = UDim2.new(0, 0, 0, 0)
    flySection.BackgroundColor3 = Color3.fromRGB(22, 22, 26)
    flySection.BorderSizePixel = 0
    round(flySection, 8)
    
    local flyTitle = Instance.new("TextLabel", flySection)
    flyTitle.Size = UDim2.new(1, 0, 0, 22)
    flyTitle.Text = "VOLAR"
    flyTitle.TextColor3 = Color3.fromRGB(150, 200, 255)
    flyTitle.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    flyTitle.Font = Enum.Font.GothamBold
    flyTitle.TextSize = 11
    round(flyTitle, 8)
    
    local flySpeedLabel = Instance.new("TextLabel", flySection)
    flySpeedLabel.Size = UDim2.new(1, -10, 0, 16)
    flySpeedLabel.Position = UDim2.new(0, 5, 0, 24)
    flySpeedLabel.Text = "Vel: ".._G.flySpeed
    flySpeedLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    flySpeedLabel.BackgroundTransparency = 1
    flySpeedLabel.Font = Enum.Font.Gotham
    flySpeedLabel.TextSize = 9
    flySpeedLabel.TextXAlignment = Enum.TextXAlignment.Left
    
    local flyMinus = Instance.new("TextButton", flySection)
    flyMinus.Size = UDim2.new(0, 20, 0, 18)
    flyMinus.Position = UDim2.new(0, 45, 0, 42)
    flyMinus.Text = "−"
    flyMinus.TextColor3 = Color3.fromRGB(220, 220, 220)
    flyMinus.BackgroundColor3 = Color3.fromRGB(45, 45, 50)
    flyMinus.Font = Enum.Font.GothamBold
    flyMinus.TextSize = 12
    round(flyMinus, 4)
    flyMinus.MouseButton1Click:Connect(function() 
        _G.flySpeed = math.max(0.1, _G.flySpeed - 0.5) 
        flySpeedLabel.Text = "Vel: "..string.format("%.1f", _G.flySpeed)
    end)
    
    local flyPlus = Instance.new("TextButton", flySection)
    flyPlus.Size = UDim2.new(0, 20, 0, 18)
    flyPlus.Position = UDim2.new(0, 70, 0, 42)
    flyPlus.Text = "+"
    flyPlus.TextColor3 = Color3.fromRGB(220, 220, 220)
    flyPlus.BackgroundColor3 = Color3.fromRGB(45, 45, 50)
    flyPlus.Font = Enum.Font.GothamBold
    flyPlus.TextSize = 12
    round(flyPlus, 4)
    flyPlus.MouseButton1Click:Connect(function() 
        _G.flySpeed = _G.flySpeed + 0.5 
        flySpeedLabel.Text = "Vel: "..string.format("%.1f", _G.flySpeed)
    end)
    
    flyB = Instance.new("TextButton", flySection)
    flyB.Size = UDim2.new(0.6, 0, 0, 20)
    flyB.Position = UDim2.new(0.2, 0, 0, 64)
    flyB.Text = "FLY"
    flyB.TextColor3 = Color3.fromRGB(220, 220, 220)
    flyB.BackgroundColor3 = Color3.fromRGB(45, 45, 50)
    flyB.Font = Enum.Font.Gotham
    flyB.TextSize = 10
    round(flyB, 4)
    flyB.MouseButton1Click:Connect(function() 
        _G.isFlying = not _G.isFlying 
        flyB.Text = _G.isFlying and "FLY" or "FLY"
        flyB.BackgroundColor3 = _G.isFlying and Color3.fromRGB(65, 105, 65) or Color3.fromRGB(45, 45, 50)
        StartFly() 
    end)
    
    -- SECCIÓN EXTRAS
    local extraSection = Instance.new("Frame", leftCol)
    extraSection.Size = UDim2.new(1, 0, 0.52, 0)
    extraSection.Position = UDim2.new(0, 0, 0.2, 5)
    extraSection.BackgroundColor3 = Color3.fromRGB(22, 22, 26)
    extraSection.BorderSizePixel = 0
    round(extraSection, 8)
    
    local extraTitle = Instance.new("TextLabel", extraSection)
    extraTitle.Size = UDim2.new(1, 0, 0, 22)
    extraTitle.Text = "EXTRAS"
    extraTitle.TextColor3 = Color3.fromRGB(255, 200, 150)
    extraTitle.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    extraTitle.Font = Enum.Font.GothamBold
    extraTitle.TextSize = 11
    round(extraTitle, 8)
    
    -- FLING BUTTON
    local flingBtn = Instance.new("TextButton", extraSection)
    flingBtn.Size = UDim2.new(0.8, 0, 0, 18)
    flingBtn.Position = UDim2.new(0.1, 0, 0, 26)
    flingBtn.Text = "FLING: OFF"
    flingBtn.TextColor3 = Color3.fromRGB(0, 0, 0)
    flingBtn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    flingBtn.Font = Enum.Font.SourceSansItalic
    flingBtn.TextSize = 11
    round(flingBtn, 4)
    
    flingBtn.MouseButton1Click:Connect(function()
        _G.hiddenfling = not _G.hiddenfling
        flingBtn.Text = _G.hiddenfling and "FLING: ON" or "FLING: OFF"
        
        if _G.hiddenfling then
            _G.flingThread = coroutine.create(fling)
            coroutine.resume(_G.flingThread)
        else
            _G.hiddenfling = false
        end
    end)
    
    -- ANTIFLING BUTTON
    local antiBtn = Instance.new("TextButton", extraSection)
    antiBtn.Size = UDim2.new(0.8, 0, 0, 16)
    antiBtn.Position = UDim2.new(0.1, 0, 0, 48)
    antiBtn.Text = "ANTIFLING: OFF"
    antiBtn.TextColor3 = Color3.fromRGB(220, 220, 220)
    antiBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 50)
    antiBtn.Font = Enum.Font.Gotham
    antiBtn.TextSize = 8
    round(antiBtn, 4)
    antiBtn.MouseButton1Click:Connect(function() 
        _G.antiFling = not _G.antiFling 
        antiBtn.Text = _G.antiFling and "ANTIFLING: ON" or "ANTIFLING: OFF"
        antiBtn.BackgroundColor3 = _G.antiFling and Color3.fromRGB(65, 85, 65) or Color3.fromRGB(45, 45, 50)
    end)
    
    -- RING PARTS BUTTON
    local ringBtn = Instance.new("TextButton", extraSection)
    ringBtn.Size = UDim2.new(0.8, 0, 0, 16)
    ringBtn.Position = UDim2.new(0.1, 0, 0, 68)
    ringBtn.Text = "💍 RING PARTS"
    ringBtn.TextColor3 = Color3.fromRGB(255, 215, 0)
    ringBtn.BackgroundColor3 = Color3.fromRGB(50, 35, 70)
    ringBtn.Font = Enum.Font.GothamBold
    ringBtn.TextSize = 8
    round(ringBtn, 4)
    addStroke(ringBtn, 1, Color3.fromRGB(150, 100, 200))
    
    ringBtn.MouseButton1Click:Connect(function()
        ringBtn.Text = "CARGANDO..."
        ringBtn.BackgroundColor3 = Color3.fromRGB(70, 50, 90)
        task.wait(0.5)
        pcall(function()
            loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-Super-ring-parts-v4-natural-disaster-30899"))()
        end)
        ringBtn.Text = "💍 RING PARTS"
        ringBtn.BackgroundColor3 = Color3.fromRGB(50, 35, 70)
    end)
    
    -- F3X BUTTON
    local f3xBtn = Instance.new("TextButton", extraSection)
    f3xBtn.Size = UDim2.new(0.8, 0, 0, 16)
    f3xBtn.Position = UDim2.new(0.1, 0, 0, 88)
    f3xBtn.Text = "🎨 F3X"
    f3xBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    f3xBtn.BackgroundColor3 = Color3.fromRGB(70, 70, 130)
    f3xBtn.Font = Enum.Font.GothamBold
    f3xBtn.TextSize = 8
    round(f3xBtn, 4)
    addStroke(f3xBtn, 1, Color3.fromRGB(100, 100, 200))
    
    f3xBtn.MouseButton1Click:Connect(function()
        f3xBtn.Text = "CARGANDO..."
        f3xBtn.BackgroundColor3 = Color3.fromRGB(90, 90, 150)
        task.wait(0.5)
        pcall(function()
            loadstring(game:GetObjects("rbxassetid://6695644299")[1].Source)()
        end)
        f3xBtn.Text = "🎨 F3X"
        f3xBtn.BackgroundColor3 = Color3.fromRGB(70, 70, 130)
    end)
    
    -- INFINITE YIELD BUTTON
    local iyBtn = Instance.new("TextButton", extraSection)
    iyBtn.Size = UDim2.new(0.8, 0, 0, 16)
    iyBtn.Position = UDim2.new(0.1, 0, 0, 108)
    iyBtn.Text = "⚡ INFINITE YIELD"
    iyBtn.TextColor3 = Color3.fromRGB(255, 255, 0)
    iyBtn.BackgroundColor3 = Color3.fromRGB(80, 45, 45)
    iyBtn.Font = Enum.Font.GothamBold
    iyBtn.TextSize = 7
    round(iyBtn, 4)
    addStroke(iyBtn, 1, Color3.fromRGB(200, 100, 100))
    
    iyBtn.MouseButton1Click:Connect(function()
        iyBtn.Text = "CARGANDO..."
        iyBtn.BackgroundColor3 = Color3.fromRGB(100, 65, 65)
        task.wait(0.5)
        pcall(function()
            loadstring(game:HttpGet('https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source'))()
        end)
        iyBtn.Text = "⚡ INFINITE YIELD"
        iyBtn.BackgroundColor3 = Color3.fromRGB(80, 45, 45)
    end)
    
    -- TROLL BUTTON
    local trollBtn = Instance.new("TextButton", extraSection)
    trollBtn.Size = UDim2.new(0.8, 0, 0, 18)
    trollBtn.Position = UDim2.new(0.1, 0, 0, 130)
    trollBtn.Text = "👹 TROLL"
    trollBtn.TextColor3 = Color3.fromRGB(255, 200, 200)
    trollBtn.BackgroundColor3 = Color3.fromRGB(100, 50, 50)
    trollBtn.Font = Enum.Font.GothamBold
    trollBtn.TextSize = 9
    round(trollBtn, 4)
    addStroke(trollBtn, 1, Color3.fromRGB(200, 100, 100))
    
    -- NUEVO BOTÓN EN EXTRAS (REJOIN)
    local rejoinBtn = Instance.new("TextButton", extraSection)
    rejoinBtn.Size = UDim2.new(0.8, 0, 0, 16)
    rejoinBtn.Position = UDim2.new(0.1, 0, 0, 153)
    rejoinBtn.Text = "🔄 REJOIN"
    rejoinBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    rejoinBtn.BackgroundColor3 = Color3.fromRGB(45, 85, 85)
    rejoinBtn.Font = Enum.Font.GothamBold
    rejoinBtn.TextSize = 8
    round(rejoinBtn, 4)
    addStroke(rejoinBtn, 1, Color3.fromRGB(100, 150, 150))
    
    rejoinBtn.MouseButton1Click:Connect(function()
        rejoinBtn.Text = "REJOINING..."
        rejoinBtn.BackgroundColor3 = Color3.fromRGB(65, 105, 105)
        task.wait(0.5)
        pcall(function()
            game:GetService("TeleportService"):Teleport(game.PlaceId, LocalPlayer)
        end)
    end)
    
    -- NUEVO BOTÓN EN EXTRAS (OTRO)
    local extra2Btn = Instance.new("TextButton", extraSection)
    extra2Btn.Size = UDim2.new(0.8, 0, 0, 16)
    extra2Btn.Position = UDim2.new(0.1, 0, 0, 173)
    extra2Btn.Text = "⚙️ EXTRA 2"
    extra2Btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    extra2Btn.BackgroundColor3 = Color3.fromRGB(85, 45, 85)
    extra2Btn.Font = Enum.Font.GothamBold
    extra2Btn.TextSize = 8
    round(extra2Btn, 4)
    addStroke(extra2Btn, 1, Color3.fromRGB(150, 100, 150))
    
    extra2Btn.MouseButton1Click:Connect(function()
        extra2Btn.Text = "CLICKED!"
        extra2Btn.BackgroundColor3 = Color3.fromRGB(105, 65, 105)
        task.wait(0.5)
        extra2Btn.Text = "⚙️ EXTRA 2"
        extra2Btn.BackgroundColor3 = Color3.fromRGB(85, 45, 85)
    end)
    
    -- PANEL TROLL
    local trollPanel = Instance.new("Frame", extraSection)
    trollPanel.Size = UDim2.new(0.9, 0, 0, 200)
    trollPanel.Position = UDim2.new(0.05, 0, 0, 193)
    trollPanel.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    trollPanel.BorderSizePixel = 0
    trollPanel.Visible = false
    round(trollPanel, 6)
    addStroke(trollPanel, 1, Color3.fromRGB(150, 100, 100))
    
    -- Minimizar
    local minimizeTroll = Instance.new("TextButton", trollPanel)
    minimizeTroll.Size = UDim2.new(0, 16, 0, 16)
    minimizeTroll.Position = UDim2.new(1, -20, 0, 3)
    minimizeTroll.Text = "−"
    minimizeTroll.TextColor3 = Color3.fromRGB(255, 255, 255)
    minimizeTroll.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
    minimizeTroll.Font = Enum.Font.GothamBold
    minimizeTroll.TextSize = 12
    round(minimizeTroll, 4)
    
    minimizeTroll.MouseButton1Click:Connect(function()
        trollPanel.Visible = false
    end)
    
    -- Título
    local trollPanelTitle = Instance.new("TextLabel", trollPanel)
    trollPanelTitle.Size = UDim2.new(1, -30, 0, 20)
    trollPanelTitle.Position = UDim2.new(0, 5, 0, 0)
    trollPanelTitle.Text = "👹 TROLL MENU"
    trollPanelTitle.TextColor3 = Color3.fromRGB(255, 200, 200)
    trollPanelTitle.BackgroundTransparency = 1
    trollPanelTitle.Font = Enum.Font.GothamBold
    trollPanelTitle.TextSize = 11
    trollPanelTitle.TextXAlignment = Enum.TextXAlignment.Left
    
    -- Campo de texto para username
    local usernameBox = Instance.new("TextBox", trollPanel)
    usernameBox.Size = UDim2.new(0.9, 0, 0, 20)
    usernameBox.Position = UDim2.new(0.05, 0, 0, 22)
    usernameBox.PlaceholderText = "Username..."
    usernameBox.Text = ""
    usernameBox.TextColor3 = Color3.fromRGB(255, 255, 255)
    usernameBox.PlaceholderColor3 = Color3.fromRGB(150, 150, 150)
    usernameBox.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
    usernameBox.Font = Enum.Font.Gotham
    usernameBox.TextSize = 9
    round(usernameBox, 4)
    
    -- Velocidad Troll
    local speedLabel = Instance.new("TextLabel", trollPanel)
    speedLabel.Size = UDim2.new(0.5, 0, 0, 16)
    speedLabel.Position = UDim2.new(0.05, 0, 0, 48)
    speedLabel.Text = "Vel Troll: ".._G.trollSpeed
    speedLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    speedLabel.BackgroundTransparency = 1
    speedLabel.Font = Enum.Font.Gotham
    speedLabel.TextSize = 8
    speedLabel.TextXAlignment = Enum.TextXAlignment.Left
    
    local speedMinus = Instance.new("TextButton", trollPanel)
    speedMinus.Size = UDim2.new(0, 16, 0, 16)
    speedMinus.Position = UDim2.new(0.6, 0, 0, 48)
    speedMinus.Text = "−"
    speedMinus.TextColor3 = Color3.fromRGB(255, 255, 255)
    speedMinus.BackgroundColor3 = Color3.fromRGB(55, 45, 45)
    speedMinus.Font = Enum.Font.GothamBold
    speedMinus.TextSize = 10
    round(speedMinus, 4)
    
    local speedPlus = Instance.new("TextButton", trollPanel)
    speedPlus.Size = UDim2.new(0, 16, 0, 16)
    speedPlus.Position = UDim2.new(0.7, 0, 0, 48)
    speedPlus.Text = "+"
    speedPlus.TextColor3 = Color3.fromRGB(255, 255, 255)
    speedPlus.BackgroundColor3 = Color3.fromRGB(45, 65, 45)
    speedPlus.Font = Enum.Font.GothamBold
    speedPlus.TextSize = 10
    round(speedPlus, 4)
    
    speedMinus.MouseButton1Click:Connect(function()
        _G.trollSpeed = math.max(5, _G.trollSpeed - 5)
        speedLabel.Text = "Vel Troll: ".._G.trollSpeed
    end)
    
    speedPlus.MouseButton1Click:Connect(function()
        _G.trollSpeed = _G.trollSpeed + 5
        speedLabel.Text = "Vel Troll: ".._G.trollSpeed
    end)
    
    -- Botón BANG
    local bangBtn = Instance.new("TextButton", trollPanel)
    bangBtn.Size = UDim2.new(0.28, 0, 0, 22)
    bangBtn.Position = UDim2.new(0.05, 0, 0, 70)
    bangBtn.Text = "💥 BANG"
    bangBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    bangBtn.BackgroundColor3 = Color3.fromRGB(150, 50, 50)
    bangBtn.Font = Enum.Font.GothamBold
    bangBtn.TextSize = 9
    round(bangBtn, 4)
    
    -- Botón FACE BANG
    local faceBangBtn = Instance.new("TextButton", trollPanel)
    faceBangBtn.Size = UDim2.new(0.28, 0, 0, 22)
    faceBangBtn.Position = UDim2.new(0.36, 0, 0, 70)
    faceBangBtn.Text = "😳 FACE"
    faceBangBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    faceBangBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 150)
    faceBangBtn.Font = Enum.Font.GothamBold
    faceBangBtn.TextSize = 9
    round(faceBangBtn, 4)
    
    -- Botón SIT
    local sitBtn = Instance.new("TextButton", trollPanel)
    sitBtn.Size = UDim2.new(0.28, 0, 0, 22)
    sitBtn.Position = UDim2.new(0.67, 0, 0, 70)
    sitBtn.Text = "🪑 SIT"
    sitBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    sitBtn.BackgroundColor3 = Color3.fromRGB(100, 150, 100)
    sitBtn.Font = Enum.Font.GothamBold
    sitBtn.TextSize = 9
    round(sitBtn, 4)
    
    -- Botón SUCK
    local suckBtn = Instance.new("TextButton", trollPanel)
    suckBtn.Size = UDim2.new(0.28, 0, 0, 22)
    suckBtn.Position = UDim2.new(0.36, 0, 0, 100)
    suckBtn.Text = "👅 SUCK"
    suckBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    suckBtn.BackgroundColor3 = Color3.fromRGB(150, 100, 150)
    suckBtn.Font = Enum.Font.GothamBold
    suckBtn.TextSize = 9
    round(suckBtn, 4)
    
    -- Botón DESACTIVAR TODO
    local deactivateBtn = Instance.new("TextButton", trollPanel)
    deactivateBtn.Size = UDim2.new(0.9, 0, 0, 18)
    deactivateBtn.Position = UDim2.new(0.05, 0, 0, 130)
    deactivateBtn.Text = "❌ DESACTIVAR TODO"
    deactivateBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    deactivateBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
    deactivateBtn.Font = Enum.Font.GothamBold
    deactivateBtn.TextSize = 8
    round(deactivateBtn, 4)
    
    trollBtn.MouseButton1Click:Connect(function()
        trollPanel.Visible = not trollPanel.Visible
    end)
    
    bangBtn.MouseButton1Click:Connect(function()
        local target = getTargetPlayer(usernameBox.Text)
        if target then
            toggleBang(target)
            bangBtn.BackgroundColor3 = _G.bangActive and Color3.fromRGB(200, 100, 100) or Color3.fromRGB(150, 50, 50)
        end
    end)
    
    faceBangBtn.MouseButton1Click:Connect(function()
        local target = getTargetPlayer(usernameBox.Text)
        if target then
            toggleFaceBang(target)
            faceBangBtn.BackgroundColor3 = _G.faceBangActive and Color3.fromRGB(120, 120, 200) or Color3.fromRGB(80, 80, 150)
        end
    end)
    
    sitBtn.MouseButton1Click:Connect(function()
        local target = getTargetPlayer(usernameBox.Text)
        if target then
            toggleSit(target)
            sitBtn.BackgroundColor3 = _G.sitActive and Color3.fromRGB(150, 200, 150) or Color3.fromRGB(100, 150, 100)
        end
    end)
    
    suckBtn.MouseButton1Click:Connect(function()
        local target = getTargetPlayer(usernameBox.Text)
        if target then
            toggleSuck(target)
            suckBtn.BackgroundColor3 = _G.suckActive and Color3.fromRGB(200, 150, 200) or Color3.fromRGB(150, 100, 150)
        end
    end)
    
    deactivateBtn.MouseButton1Click:Connect(function()
        deactivateAllTroll()
        bangBtn.BackgroundColor3 = Color3.fromRGB(150, 50, 50)
        faceBangBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 150)
        sitBtn.BackgroundColor3 = Color3.fromRGB(100, 150, 100)
        suckBtn.BackgroundColor3 = Color3.fromRGB(150, 100, 150)
    end)
    
    -- COLUMNA DERECHA (MOVE PARTS + FLY CAR + CÁMARA)
    local rightCol = Instance.new("Frame", container)
    rightCol.Size = UDim2.new(0.48, 0, 1, 0)
    rightCol.Position = UDim2.new(0.52, 0, 0, 0)
    rightCol.BackgroundTransparency = 1
    
    -- SECCIÓN MOVE PARTS
    local moveSection = Instance.new("Frame", rightCol)
    moveSection.Size = UDim2.new(1, 0, 0.4, 0)
    moveSection.Position = UDim2.new(0, 0, 0, 0)
    moveSection.BackgroundColor3 = Color3.fromRGB(22, 22, 26)
    moveSection.BorderSizePixel = 0
    round(moveSection, 8)
    
    local moveTitle = Instance.new("TextLabel", moveSection)
    moveTitle.Size = UDim2.new(1, 0, 0, 22)
    moveTitle.Text = "Move Parts 🔥"
    moveTitle.TextColor3 = Color3.fromRGB(255, 200, 100)
    moveTitle.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    moveTitle.Font = Enum.Font.GothamBold
    moveTitle.TextSize = 11
    round(moveTitle, 8)
    
    -- DPAD (más abajo)
    local dpadInner = Instance.new("Frame", moveSection)
    dpadInner.Size = UDim2.new(0.9, 0, 0.45, 0)
    dpadInner.Position = UDim2.new(0.05, 0, 0.1, 5)
    dpadInner.BackgroundTransparency = 1
    
    local arrowButtons = {}
    local btnSize = 34
    
    local function createArrow(btn, pos, txt, dir, dirName)
        btn.Size = UDim2.new(0, btnSize, 0, btnSize)
        btn.Position = pos
        btn.Text = txt
        btn.TextSize = 18
        btn.BackgroundColor3 = Color3.fromRGB(45, 45, 50)
        btn.TextColor3 = Color3.fromRGB(220, 220, 220)
        btn.Font = Enum.Font.GothamBold
        round(btn, 6)
        btn.Parent = dpadInner
        arrowButtons[dirName] = btn
        
        btn.MouseButton1Click:Connect(function() 
            if _G.selectedPart and _G.selectedPart.Parent then
                resetArrowColors(arrowButtons)
                btn.BackgroundColor3 = Color3.fromRGB(65, 150, 65)
                _G.moveDirection = getCameraRelativeDirection(dir)
                _G.currentDirection = dirName
                UpdateVelocity(_G.selectedPart)
            end
        end)
    end
    
    createArrow(Instance.new("TextButton"), UDim2.new(0.5, -btnSize/2, 0, 0), "▲", Vector3.new(0, 1, 0), "up")
    createArrow(Instance.new("TextButton"), UDim2.new(0.1, -btnSize/2, 0, 0), "+", Vector3.new(0,0,1), "forward")
    createArrow(Instance.new("TextButton"), UDim2.new(0.9, -btnSize/2, 0, 0), "-", Vector3.new(0,0,-1), "backward")
    createArrow(Instance.new("TextButton"), UDim2.new(0.1, -btnSize/2, 0, btnSize + 10), "◀", Vector3.new(-1, 0, 0), "left")
    createArrow(Instance.new("TextButton"), UDim2.new(0.5, -btnSize/2, 0, btnSize + 10), "▼", Vector3.new(0, -1, 0), "down")
    createArrow(Instance.new("TextButton"), UDim2.new(0.9, -btnSize/2, 0, btnSize + 10), "▶", Vector3.new(1, 0, 0), "right")
    
    -- Botón SELECCIONAR
    local selBtn = Instance.new("TextButton", moveSection)
    selBtn.Size = UDim2.new(0.4, 0, 0, 20)
    selBtn.Position = UDim2.new(0.05, 0, 0.62, 5)
    selBtn.Text = "SELECCIONAR"
    selBtn.TextColor3 = Color3.fromRGB(220, 220, 220)
    selBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 50)
    selBtn.Font = Enum.Font.Gotham
    selBtn.TextSize = 8
    round(selBtn, 4)
    
    local isSelecting = false
    selBtn.MouseButton1Click:Connect(function() 
        isSelecting = not isSelecting 
        selBtn.BackgroundColor3 = isSelecting and Color3.fromRGB(65, 105, 65) or Color3.fromRGB(45, 45, 50)
        selBtn.Text = isSelecting and "ACTIVO" or "SELECCIONAR"
    end)
    
    -- Botón DETENER
    local stopBtn = Instance.new("TextButton", moveSection)
    stopBtn.Size = UDim2.new(0.4, 0, 0, 20)
    stopBtn.Position = UDim2.new(0.55, 0, 0.62, 5)
    stopBtn.Text = "DETENER"
    stopBtn.TextColor3 = Color3.fromRGB(220, 220, 220)
    stopBtn.BackgroundColor3 = Color3.fromRGB(55, 45, 45)
    stopBtn.Font = Enum.Font.Gotham
    stopBtn.TextSize = 8
    round(stopBtn, 4)
    stopBtn.MouseButton1Click:Connect(function() 
        _G.moveDirection = Vector3.new(0,0,0)
        _G.currentDirection = ""
        if _G.selectedPart and _G.selectedPart.Parent then
            UpdateVelocity(_G.selectedPart)
        end
        resetArrowColors(arrowButtons)
    end)
    
    -- Velocidad Objeto (centrada)
    local objSpeedLabel = Instance.new("TextLabel", moveSection)
    objSpeedLabel.Size = UDim2.new(1, 0, 0, 16)
    objSpeedLabel.Position = UDim2.new(0, 0, 0.72, 8)
    objSpeedLabel.Text = "⚡ ".._G.floatSpeed
    objSpeedLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    objSpeedLabel.BackgroundTransparency = 1
    objSpeedLabel.Font = Enum.Font.GothamBold
    objSpeedLabel.TextSize = 14
    objSpeedLabel.TextXAlignment = Enum.TextXAlignment.Center
    
    -- Botones de velocidad más separados
    local objMinus = Instance.new("TextButton", moveSection)
    objMinus.Size = UDim2.new(0, 22, 0, 18)
    objMinus.Position = UDim2.new(0.3, 0, 0.77, 8)
    objMinus.Text = "−"
    objMinus.TextColor3 = Color3.fromRGB(220, 220, 220)
    objMinus.BackgroundColor3 = Color3.fromRGB(55, 45, 45)
    objMinus.Font = Enum.Font.GothamBold
    objMinus.TextSize = 14
    round(objMinus, 4)
    objMinus.MouseButton1Click:Connect(function() 
        _G.floatSpeed = math.max(5, _G.floatSpeed - 5) 
        objSpeedLabel.Text = "⚡ ".._G.floatSpeed
        if _G.selectedPart and _G.selectedPart.Parent then
            UpdateVelocity(_G.selectedPart)
        end
    end)
    
    local objPlus = Instance.new("TextButton", moveSection)
    objPlus.Size = UDim2.new(0, 22, 0, 18)
    objPlus.Position = UDim2.new(0.6, 0, 0.77, 8)
    objPlus.Text = "+"
    objPlus.TextColor3 = Color3.fromRGB(220, 220, 220)
    objPlus.BackgroundColor3 = Color3.fromRGB(45, 65, 45)
    objPlus.Font = Enum.Font.GothamBold
    objPlus.TextSize = 14
    round(objPlus, 4)
    objPlus.MouseButton1Click:Connect(function() 
        _G.floatSpeed = _G.floatSpeed + 5 
        objSpeedLabel.Text = "⚡ ".._G.floatSpeed
        if _G.selectedPart and _G.selectedPart.Parent then
            UpdateVelocity(_G.selectedPart)
        end
    end)
    
    -- SECCIÓN FLY CAR
    local flyCarSection = Instance.new("Frame", rightCol)
    flyCarSection.Size = UDim2.new(1, 0, 0.25, 0)
    flyCarSection.Position = UDim2.new(0, 0, 0.42, 5)
    flyCarSection.BackgroundColor3 = Color3.fromRGB(22, 22, 26)
    flyCarSection.BorderSizePixel = 0
    round(flyCarSection, 8)
    
    local flyCarTitle = Instance.new("TextLabel", flyCarSection)
    flyCarTitle.Size = UDim2.new(1, 0, 0, 22)
    flyCarTitle.Text = "FLY CAR"
    flyCarTitle.TextColor3 = Color3.fromRGB(0, 150, 191)
    flyCarTitle.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    flyCarTitle.Font = Enum.Font.GothamBold
    flyCarTitle.TextSize = 11
    round(flyCarTitle, 8)
    
    -- Botón Fly Car con ON/OFF (verde cuando ON, gris cuando OFF)
    local flyCarBtn = Instance.new("TextButton", flyCarSection)
    flyCarBtn.Size = UDim2.new(0.2, 0, 0, 22)
    flyCarBtn.Position = UDim2.new(0.05, 0, 0, 28)
    flyCarBtn.Text = "OFF"
    flyCarBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    flyCarBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 50) -- Gris cuando OFF
    flyCarBtn.Font = Enum.Font.GothamBold
    flyCarBtn.TextSize = 10
    round(flyCarBtn, 4)
    
    flyCarBtn.MouseButton1Click:Connect(function()
        toggleFlyCar()
    end)
    
    -- Control de velocidad Fly Car (más a la derecha)
    local flyCarSpeedLabel = Instance.new("TextLabel", flyCarSection)
    flyCarSpeedLabel.Size = UDim2.new(0, 40, 0, 16)
    flyCarSpeedLabel.Position = UDim2.new(0.35, 0, 0, 30)
    flyCarSpeedLabel.Text = "Speed:"
    flyCarSpeedLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    flyCarSpeedLabel.BackgroundTransparency = 1
    flyCarSpeedLabel.Font = Enum.Font.Gotham
    flyCarSpeedLabel.TextSize = 8
    flyCarSpeedLabel.TextXAlignment = Enum.TextXAlignment.Left
    
    local flyCarSpeedBox = Instance.new("TextBox", flyCarSection)
    flyCarSpeedBox.Size = UDim2.new(0, 40, 0, 16)
    flyCarSpeedBox.Position = UDim2.new(0.5, 0, 0, 30)
    flyCarSpeedBox.Text = tostring(_G.flyCarSpeed)
    flyCarSpeedBox.TextColor3 = Color3.fromRGB(255, 255, 255)
    flyCarSpeedBox.PlaceholderColor3 = Color3.fromRGB(150, 150, 150)
    flyCarSpeedBox.BackgroundColor3 = Color3.fromRGB(45, 45, 50)
    flyCarSpeedBox.Font = Enum.Font.Gotham
    flyCarSpeedBox.TextSize = 8
    round(flyCarSpeedBox, 4)
    
    flyCarSpeedBox.FocusLost:Connect(function()
        local newSpeed = tonumber(flyCarSpeedBox.Text)
        if newSpeed then
            _G.flyCarSpeed = newSpeed
        else
            flyCarSpeedBox.Text = tostring(_G.flyCarSpeed)
        end
    end)
    
    -- Flechas para subir/bajar velocidad Fly Car (MÁS GRANDES Y MÁS SEPARADAS)
    local flyCarSpeedMinus = Instance.new("TextButton", flyCarSection)
    flyCarSpeedMinus.Size = UDim2.new(0, 20, 0, 20) -- Más grande (antes 16)
    flyCarSpeedMinus.Position = UDim2.new(0.65, 0, 0, 29) -- Ajustado para centrar
    flyCarSpeedMinus.Text = "−"
    flyCarSpeedMinus.TextColor3 = Color3.fromRGB(255, 255, 255)
    flyCarSpeedMinus.BackgroundColor3 = Color3.fromRGB(55, 45, 45)
    flyCarSpeedMinus.Font = Enum.Font.GothamBold
    flyCarSpeedMinus.TextSize = 14 -- Texto más grande
    round(flyCarSpeedMinus, 4)
    
    local flyCarSpeedPlus = Instance.new("TextButton", flyCarSection)
    flyCarSpeedPlus.Size = UDim2.new(0, 20, 0, 20) -- Más grande (antes 16)
    flyCarSpeedPlus.Position = UDim2.new(0.75, 0, 0, 29) -- Más separado (antes 0.73)
    flyCarSpeedPlus.Text = "+"
    flyCarSpeedPlus.TextColor3 = Color3.fromRGB(255, 255, 255)
    flyCarSpeedPlus.BackgroundColor3 = Color3.fromRGB(45, 65, 45)
    flyCarSpeedPlus.Font = Enum.Font.GothamBold
    flyCarSpeedPlus.TextSize = 14 -- Texto más grande
    round(flyCarSpeedPlus, 4)
    
    flyCarSpeedMinus.MouseButton1Click:Connect(function()
        _G.flyCarSpeed = math.max(10, _G.flyCarSpeed - 5)
        flyCarSpeedBox.Text = tostring(_G.flyCarSpeed)
    end)
    
    flyCarSpeedPlus.MouseButton1Click:Connect(function()
        _G.flyCarSpeed = _G.flyCarSpeed + 5
        flyCarSpeedBox.Text = tostring(_G.flyCarSpeed)
    end)
    
    -- Botones de dirección Fly Car (con toggle)
    local flyCarUp = Instance.new("TextButton", flyCarSection)
    flyCarUp.Size = UDim2.new(0, 35, 0, 28)
    flyCarUp.Position = UDim2.new(0.2, 0, 0, 65)
    flyCarUp.Text = "^"
    flyCarUp.TextColor3 = Color3.fromRGB(255, 255, 255)
    flyCarUp.BackgroundColor3 = Color3.fromRGB(0, 150, 191)
    flyCarUp.Font = Enum.Font.GothamBold
    flyCarUp.TextSize = 14
    round(flyCarUp, 4)
    
    local flyCarDown = Instance.new("TextButton", flyCarSection)
    flyCarDown.Size = UDim2.new(0, 35, 0, 28)
    flyCarDown.Position = UDim2.new(0.6, 0, 0, 65)
    flyCarDown.Text = "v"
    flyCarDown.TextColor3 = Color3.fromRGB(255, 255, 255)
    flyCarDown.BackgroundColor3 = Color3.fromRGB(0, 150, 191)
    flyCarDown.Font = Enum.Font.GothamBold
    flyCarDown.TextSize = 14
    round(flyCarDown, 4)
    
    flyCarUp.MouseButton1Click:Connect(flyCarToggleForward)
    flyCarDown.MouseButton1Click:Connect(flyCarToggleBackward)
    
    -- Indicador de dirección activa
    local flyCarDirectionLabel = Instance.new("TextLabel", flyCarSection)
    flyCarDirectionLabel.Size = UDim2.new(1, 0, 0, 14)
    flyCarDirectionLabel.Position = UDim2.new(0, 0, 0, 95)
    flyCarDirectionLabel.Text = "Click ^ o v para iniciar/parar"
    flyCarDirectionLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
    flyCarDirectionLabel.BackgroundTransparency = 1
    flyCarDirectionLabel.Font = Enum.Font.Gotham
    flyCarDirectionLabel.TextSize = 7
    flyCarDirectionLabel.TextXAlignment = Enum.TextXAlignment.Center
    
    -- SECCIÓN CÁMARA (rectángulo largo abajo)
    local camSection = Instance.new("Frame", rightCol)
    camSection.Size = UDim2.new(1, 0, 0.15, 0)
    camSection.Position = UDim2.new(0, 0, 0.69, 8)
    camSection.BackgroundColor3 = Color3.fromRGB(22, 22, 26)
    camSection.BorderSizePixel = 0
    round(camSection, 8)
    
    local camTitle = Instance.new("TextLabel", camSection)
    camTitle.Size = UDim2.new(1, 0, 0, 22)
    camTitle.Text = "CÁMARA"
    camTitle.TextColor3 = Color3.fromRGB(255, 200, 200)
    camTitle.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    camTitle.Font = Enum.Font.GothamBold
    camTitle.TextSize = 11
    round(camTitle, 8)
    
    local camBtn = Instance.new("TextButton", camSection)
    camBtn.Size = UDim2.new(0.2, 0, 0, 18)
    camBtn.Position = UDim2.new(0.05, 0, 0, 30)
    camBtn.Text = "SEGUIR"
    camBtn.TextColor3 = Color3.fromRGB(220, 220, 220)
    camBtn.BackgroundColor3 = Color3.fromRGB(55, 45, 45)
    camBtn.Font = Enum.Font.Gotham
    camBtn.TextSize = 8
    round(camBtn, 4)
    
    -- SLIDER más largo
    local sliderBg = Instance.new("Frame", camSection)
    sliderBg.Size = UDim2.new(0.6, 0, 0, 3)
    sliderBg.Position = UDim2.new(0.3, 0, 0, 37)
    sliderBg.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
    sliderBg.BorderSizePixel = 0
    round(sliderBg, 2)
    
    local sliderCircle = Instance.new("TextButton", sliderBg)
    sliderCircle.Size = UDim2.new(0, 12, 0, 12)
    sliderCircle.Position = UDim2.new((_G.followDistance - 5) / 145, -6, 0.5, -6)
    sliderCircle.BackgroundColor3 = Color3.fromRGB(100, 150, 255)
    sliderCircle.Text = ""
    round(sliderCircle, 6)
    
    local distLabel = Instance.new("TextLabel", camSection)
    distLabel.Size = UDim2.new(0, 40, 0, 14)
    distLabel.Position = UDim2.new(0.48, 0, 0, 18)
    distLabel.Text = _G.followDistance.."m"
    distLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    distLabel.BackgroundTransparency = 1
    distLabel.Font = Enum.Font.Gotham
    distLabel.TextSize = 8
    
    camBtn.MouseButton1Click:Connect(function()
        _G.followCamera = not _G.followCamera
        camBtn.Text = _G.followCamera and "SEGUIR" or "SEGUIR"
        camBtn.BackgroundColor3 = _G.followCamera and Color3.fromRGB(65, 85, 65) or Color3.fromRGB(55, 45, 45)
        
        cursor.Visible = _G.followCamera
        cursorV.Visible = _G.followCamera
        cursorH.Visible = _G.followCamera
        
        if _G.followCamera and _G.selectedPart then
            _G.initialRotation = _G.selectedPart.CFrame
            _G.moveDirection = Vector3.new(0,0,0)
            _G.currentDirection = ""
            resetArrowColors(arrowButtons)
            ClearForces(_G.selectedPart)
        elseif not _G.followCamera and _G.selectedPart then
            ProcessPart(_G.selectedPart)
        end
    end)
    
    local dragging = false
    sliderCircle.MouseButton1Down:Connect(function() 
        dragging = true 
    end)
    
    UserInputService.InputEnded:Connect(function(input) 
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then 
            dragging = false 
        end 
    end)
    
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local mousePos = input.Position.X
            local relPos = math.clamp((mousePos - sliderBg.AbsolutePosition.X) / sliderBg.AbsoluteSize.X, 0, 1)
            local newDist = math.floor(relPos * 145) + 5
            updateSliderUI(newDist, sliderBg, sliderCircle, distLabel)
        end
    end)

    -- SELECCIÓN RAYCAST
    UserInputService.InputBegan:Connect(function(input)
        if isSelecting and (input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch) then
            local ray = Camera:ViewportPointToRay(input.Position.X, input.Position.Y)
            local part = Workspace:FindPartOnRay(Ray.new(ray.Origin, ray.Direction * 1000), LocalPlayer.Character)
            if part and not part.Anchored then
                ResetPreviousObject()
                _G.wasFlyingBeforeObject = false
                
                _G.selectedPart = part
                _G.initialRotation = part.CFrame
                _G.moveDirection = Vector3.new(0, 0, 0)
                _G.currentDirection = ""
                resetArrowColors(arrowButtons)
                
                local h = Instance.new("SelectionBox", part)
                h.Adornee = part
                h.Color3 = Color3.fromRGB(100, 150, 255)
                h.LineThickness = 0.1
                _G.selectedHighlight = h
                
                ProcessPart(part)
                
                isSelecting = false
                selBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 50)
                selBtn.Text = "SELECCIONAR"
            end
        end
    end)
end

CreateGUI()
