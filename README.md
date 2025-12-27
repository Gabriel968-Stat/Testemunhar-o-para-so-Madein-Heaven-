# Testemunhar-o-para-so-Madein-Heaven-
Reset Do universo

-- ═══════════════════════════════════════════════════════════
-- MADE IN HEAVEN - VERSÃO COMPLETA COM DIÁLOGOS DO PUCCI
-- Todos os monólogos e falas sobre o paraíso e destino
-- 100% Fiel ao espírito do anime Stone Ocean
-- ═══════════════════════════════════════════════════════════

local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

-- ═══════════════════════════════════════════════════════════
-- BACKUP
-- ═══════════════════════════════════════════════════════════
local originalClockTime = Lighting.ClockTime
local originalBrightness = Lighting.Brightness
local originalAmbient = Lighting.Ambient
local originalOutdoorAmbient = Lighting.OutdoorAmbient

-- ═══════════════════════════════════════════════════════════
-- DIÁLOGOS COMPLETOS DO PUCCI (Reescritos mantendo significado)
-- ═══════════════════════════════════════════════════════════
local DIALOGUES = {
    -- Introdução sobre o destino
    {
        text = "Você compreende o destino? Todos estamos presos a ele.",
        duration = 4
    },
    {
        text = "A humanidade sofre por não conhecer seu futuro.",
        duration = 3.5
    },
    {
        text = "E se pudéssemos conhecer nosso destino completamente?",
        duration = 3.5
    },
    
    -- Sobre DIO e o paraíso
    {
        text = "DIO me mostrou o caminho. A verdade sobre o mundo.",
        duration = 3.5
    },
    {
        text = "O paraíso não é um lugar. É um estado de espírito.",
        duration = 4
    },
    {
        text = "Quando conhecermos nosso destino, não haverá medo.",
        duration = 4
    },
    
    -- Sobre Made in Heaven
    {
        text = "Made in Heaven... o Stand que transcende tempo e espaço.",
        duration = 3.5
    },
    {
        text = "Posso acelerar o tempo até o universo completar seu ciclo.",
        duration = 4
    },
    {
        text = "E quando reiniciar, todos terão memórias do futuro.",
        duration = 4
    },
    {
        text = "Saberão cada alegria, cada dor. Tudo conhecido!",
        duration = 3.5
    },
    {
        text = "Essa é a verdadeira felicidade! Sem incerteza!",
        duration = 3.5
    },
    
    -- Preparação para ativação
    {
        text = "A lua nova se aproxima... momento perfeito.",
        duration = 3
    },
    {
        text = "Todos testemunharão a ascensão ao paraíso!",
        duration = 3
    },
    {
        text = "Sintam a gravidade! Ela nos guia ao destino!",
        duration = 3.5
    },
    
    -- Ativação
    {
        text = "O momento chegou! O tempo da evolução!",
        duration = 3
    },
    {
        text = "MADE IN HEAVEN!",
        duration = 2,
        shout = true
    },
    
    -- Durante a aceleração
    {
        text = "O tempo acelera! Dia e noite indistinguíveis!",
        duration = 2.5,
        duringAccel = true,
        showAt = 50
    },
    {
        text = "O mundo gira cada vez mais rápido!",
        duration = 2.5,
        duringAccel = true,
        showAt = 100
    },
    {
        text = "Ninguém escapa do fluxo do tempo!",
        duration = 2.5,
        duringAccel = true,
        showAt = 200
    },
    {
        text = "O universo se aproxima do ponto de singularidade!",
        duration = 2.5,
        duringAccel = true,
        showAt = 350
    },
    {
        text = "O momento do renascimento chegou!",
        duration = 2.5,
        duringAccel = true,
        showAt = 450
    }
}

-- ═══════════════════════════════════════════════════════════
-- GUI LIMPA
-- ═══════════════════════════════════════════════════════════
local gui = Instance.new("ScreenGui")
gui.Name = "MadeInHeavenComplete"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.Parent = player.PlayerGui

-- Relógio
local clock = Instance.new("TextLabel")
clock.Size = UDim2.new(0, 180, 0, 70)
clock.Position = UDim2.new(1, -200, 0, 20)
clock.BackgroundTransparency = 1
clock.Text = "12:00"
clock.TextColor3 = Color3.fromRGB(255, 255, 255)
clock.TextSize = 46
clock.Font = Enum.Font.Code
clock.TextStrokeTransparency = 0.4
clock.TextXAlignment = Enum.TextXAlignment.Right
clock.TextTransparency = 1
clock.ZIndex = 10
clock.Parent = gui

-- Velocidade
local speed = Instance.new("TextLabel")
speed.Size = UDim2.new(0, 140, 0, 50)
speed.Position = UDim2.new(0, 20, 0, 20)
speed.BackgroundTransparency = 1
speed.Text = "×1"
speed.TextColor3 = Color3.fromRGB(255, 215, 0)
speed.TextSize = 36
speed.Font = Enum.Font.GothamBold
speed.TextStrokeTransparency = 0.5
speed.TextXAlignment = Enum.TextXAlignment.Left
speed.TextTransparency = 1
speed.ZIndex = 10
speed.Parent = gui

-- Stand name
local standName = Instance.new("TextLabel")
standName.Size = UDim2.new(0, 600, 0, 70)
standName.Position = UDim2.new(0.5, -300, 0.9, 0)
standName.BackgroundTransparency = 1
standName.Text = "MADE IN HEAVEN"
standName.TextColor3 = Color3.fromRGB(255, 245, 230)
standName.TextSize = 32
standName.Font = Enum.Font.GothamBold
standName.TextStrokeTransparency = 0.3
standName.TextStrokeColor3 = Color3.fromRGB(100, 100, 100)
standName.TextTransparency = 1
standName.ZIndex = 10
standName.Parent = gui

-- Caixa de diálogo (otimizada para celular)
local dialogueBox = Instance.new("Frame")
dialogueBox.Size = UDim2.new(0.9, 0, 0, 140)
dialogueBox.Position = UDim2.new(0.05, 0, 0.75, 0)
dialogueBox.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
dialogueBox.BackgroundTransparency = 0.6
dialogueBox.BorderSizePixel = 0
dialogueBox.Visible = false
dialogueBox.ZIndex = 15
dialogueBox.Parent = gui

local dialogueCorner = Instance.new("UICorner")
dialogueCorner.CornerRadius = UDim.new(0, 10)
dialogueCorner.Parent = dialogueBox

local dialogueText = Instance.new("TextLabel")
dialogueText.Size = UDim2.new(1, -20, 1, -20)
dialogueText.Position = UDim2.new(0, 10, 0, 10)
dialogueText.BackgroundTransparency = 1
dialogueText.Text = ""
dialogueText.TextColor3 = Color3.fromRGB(255, 255, 255)
dialogueText.TextSize = 20
dialogueText.Font = Enum.Font.Gotham
dialogueText.TextWrapped = true
dialogueText.TextYAlignment = Enum.TextYAlignment.Top
dialogueText.TextXAlignment = Enum.TextXAlignment.Left
dialogueText.ZIndex = 16
dialogueText.Parent = dialogueBox

-- Flash branco
local flash = Instance.new("Frame")
flash.Size = UDim2.new(1, 0, 1, 0)
flash.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
flash.BackgroundTransparency = 1
flash.BorderSizePixel = 0
flash.ZIndex = 100
flash.Parent = gui

-- Mensagem final
local finalMsg = Instance.new("TextLabel")
finalMsg.Size = UDim2.new(0, 1000, 0, 200)
finalMsg.Position = UDim2.new(0.5, -500, 0.5, -100)
finalMsg.BackgroundTransparency = 1
finalMsg.Text = "UM NOVO UNIVERSO NASCEU"
finalMsg.TextColor3 = Color3.fromRGB(255, 255, 255)
finalMsg.TextSize = 64
finalMsg.Font = Enum.Font.GothamBold
finalMsg.TextStrokeTransparency = 0
finalMsg.TextStrokeColor3 = Color3.fromRGB(200, 180, 0)
finalMsg.TextTransparency = 1
finalMsg.TextWrapped = true
finalMsg.ZIndex = 101
finalMsg.Parent = gui

-- Botão
local btn = Instance.new("TextButton")
btn.Size = UDim2.new(0, 400, 0, 85)
btn.Position = UDim2.new(0.5, -200, 0.5, -42)
btn.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
btn.BackgroundTransparency = 0.2
btn.BorderSizePixel = 0
btn.Text = "TESTEMUNHAR O PARAÍSO"
btn.TextColor3 = Color3.fromRGB(255, 255, 255)
btn.TextSize = 26
btn.Font = Enum.Font.GothamBold
btn.ZIndex = 200
btn.Parent = gui

local btnCorner = Instance.new("UICorner")
btnCorner.CornerRadius = UDim.new(0, 12)
btnCorner.Parent = btn

local btnStroke = Instance.new("UIStroke")
btnStroke.Color = Color3.fromRGB(139, 0, 139)
btnStroke.Thickness = 3
btnStroke.Parent = btn

-- ═══════════════════════════════════════════════════════════
-- PUCCI E STAND NO CÉU
-- ═══════════════════════════════════════════════════════════
local skyModels = Instance.new("Folder")
skyModels.Name = "HeavenModels"
skyModels.Parent = Workspace

local pucciModel = Instance.new("Part")
pucciModel.Name = "Pucci"
pucciModel.Size = Vector3.new(4, 6, 2)
pucciModel.Position = humanoidRootPart.Position + Vector3.new(0, 120, -60)
pucciModel.Anchored = true
pucciModel.CanCollide = false
pucciModel.Transparency = 1
pucciModel.Parent = skyModels

local pucciAura = Instance.new("PointLight")
pucciAura.Brightness = 0
pucciAura.Range = 70
pucciAura.Color = Color3.fromRGB(139, 0, 139)
pucciAura.Parent = pucciModel

local pucciParticles = Instance.new("ParticleEmitter")
pucciParticles.Parent = pucciModel
pucciParticles.Enabled = false
pucciParticles.Texture = "rbxasset://textures/particles/sparkles_main.dds"
pucciParticles.Color = ColorSequence.new(Color3.fromRGB(200, 150, 255))
pucciParticles.Size = NumberSequence.new({
    NumberSequenceKeypoint.new(0, 1.2),
    NumberSequenceKeypoint.new(1, 0)
})
pucciParticles.Transparency = NumberSequence.new({
    NumberSequenceKeypoint.new(0, 0.2),
    NumberSequenceKeypoint.new(1, 1)
})
pucciParticles.Lifetime = NumberRange.new(2, 4)
pucciParticles.Rate = 120
pucciParticles.Speed = NumberRange.new(8, 15)
pucciParticles.SpreadAngle = Vector2.new(360, 360)
pucciParticles.Rotation = NumberRange.new(0, 360)

local standModel = Instance.new("Part")
standModel.Name = "MadeInHeaven"
standModel.Size = Vector3.new(6, 10, 3)
standModel.Position = pucciModel.Position + Vector3.new(10, 2, 0)
standModel.Anchored = true
standModel.CanCollide = false
standModel.Transparency = 1
standModel.Parent = skyModels

local standAura = Instance.new("PointLight")
standAura.Brightness = 0
standAura.Range = 90
standAura.Color = Color3.fromRGB(255, 255, 255)
standAura.Parent = standModel

local standParticles = Instance.new("ParticleEmitter")
standParticles.Parent = standModel
standParticles.Enabled = false
standParticles.Texture = "rbxasset://textures/particles/smoke_main.dds"
standParticles.Color = ColorSequence.new(Color3.fromRGB(255, 255, 255))
standParticles.Size = NumberSequence.new({
    NumberSequenceKeypoint.new(0, 2.5),
    NumberSequenceKeypoint.new(1, 5)
})
standParticles.Transparency = NumberSequence.new({
    NumberSequenceKeypoint.new(0, 0.4),
    NumberSequenceKeypoint.new(1, 1)
})
standParticles.Lifetime = NumberRange.new(1, 2.5)
standParticles.Rate = 180
standParticles.Speed = NumberRange.new(25, 45)
standParticles.SpreadAngle = Vector2.new(360, 360)

-- ═══════════════════════════════════════════════════════════
-- EFEITOS VISUAIS
-- ═══════════════════════════════════════════════════════════
local blur = Instance.new("BlurEffect")
blur.Size = 0
blur.Parent = Lighting

local colorCorrect = Instance.new("ColorCorrectionEffect")
colorCorrect.Brightness = 0
colorCorrect.Contrast = 0
colorCorrect.Saturation = 0
colorCorrect.Parent = Lighting

local bloom = Instance.new("BloomEffect")
bloom.Intensity = 0.4
bloom.Size = 24
bloom.Threshold = 0.9
bloom.Parent = Lighting

local sunRays = Instance.new("SunRaysEffect")
sunRays.Intensity = 0
sunRays.Spread = 0.1
sunRays.Parent = Lighting

local atmosphere = Instance.new("Atmosphere")
atmosphere.Density = 0.3
atmosphere.Offset = 0.5
atmosphere.Color = Color3.fromRGB(200, 180, 120)
atmosphere.Decay = Color3.fromRGB(100, 110, 120)
atmosphere.Glare = 0
atmosphere.Haze = 0
atmosphere.Parent = Lighting

-- ═══════════════════════════════════════════════════════════
-- SONS
-- ═══════════════════════════════════════════════════════════
local function createSound(id, vol, pitch)
    local s = Instance.new("Sound")
    s.SoundId = "rbxassetid://" .. id
    s.Volume = vol or 0.5
    s.PlaybackSpeed = pitch or 1
    s.Parent = Workspace
    return s
end

local pucciVoice = createSound("6895220982", 0.85, 1)
local dramaticSound = createSound("9125453223", 0.75, 1)
local heavenShout = createSound("9120185938", 1, 1)

local accelLoop = createSound("1843463175", 0.4, 1)
accelLoop.Looped = true

local windLoop = createSound("5103894475", 0.3, 1)
windLoop.Looped = true

local tickSound = createSound("3398620867", 0.25, 1)
local finalSound = createSound("9120185938", 1, 0.7)

local playerLight = Instance.new("ParticleEmitter")
playerLight.Parent = humanoidRootPart
playerLight.Enabled = false
playerLight.Texture = "rbxasset://textures/particles/sparkles_main.dds"
playerLight.Color = ColorSequence.new(Color3.fromRGB(255, 255, 220))
playerLight.Size = NumberSequence.new({
    NumberSequenceKeypoint.new(0, 0.5),
    NumberSequenceKeypoint.new(1, 0)
})
playerLight.Transparency = NumberSequence.new({
    NumberSequenceKeypoint.new(0, 0.4),
    NumberSequenceKeypoint.new(1, 1)
})
playerLight.Lifetime = NumberRange.new(1, 2)
playerLight.Rate = 60
playerLight.Speed = NumberRange.new(5, 10)
playerLight.SpreadAngle = Vector2.new(360, 360)

-- ═══════════════════════════════════════════════════════════
-- VARIÁVEIS
-- ═══════════════════════════════════════════════════════════
local active = false
local timeSpeed = 1
local accel = 0
local mainLoop
local dialogueShown = {}

-- ═══════════════════════════════════════════════════════════
-- FUNÇÕES
-- ═══════════════════════════════════════════════════════════
local function updateClock()
    local h = math.floor(Lighting.ClockTime)
    local m = math.floor((Lighting.ClockTime % 1) * 60)
    clock.Text = string.format("%02d:%02d", h, m)
end

local function cameraShake(power, duration)
    local cam = Workspace.CurrentCamera
    local origin = cam.CFrame
    local start = tick()
    
    local conn
    conn = RunService.RenderStepped:Connect(function()
        if tick() - start >= duration then
            cam.CFrame = origin
            conn:Disconnect()
            return
        end
        
        local progress = (tick() - start) / duration
        local intensity = power * (1 - progress)
        
        cam.CFrame = origin * CFrame.new(
            math.random(-intensity, intensity) / 12,
            math.random(-intensity, intensity) / 12,
            math.random(-intensity, intensity) / 12
        ) * CFrame.Angles(
            math.rad(math.random(-intensity, intensity) / 2),
            math.rad(math.random(-intensity, intensity) / 2),
            math.rad(math.random(-intensity, intensity) / 2)
        )
    end)
end

local function showDialogue(text, duration, isShout)
    dialogueBox.Visible = true
    
    if isShout then
        dialogueText.Text = "Enrico Pucci: " .. text
        dialogueText.TextSize = 22
        dialogueText.TextColor3 = Color3.fromRGB(255, 215, 0)
        dialogueText.Font = Enum.Font.GothamBold
        dialogueBox.BackgroundColor3 = Color3.fromRGB(80, 0, 0)
    else
        dialogueText.Text = "Enrico Pucci: " .. text
        dialogueText.TextSize = 20
        dialogueText.TextColor3 = Color3.fromRGB(255, 255, 255)
        dialogueText.Font = Enum.Font.Gotham
        dialogueBox.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    end
    
    task.wait(duration)
    
    if not isShout then
        dialogueBox.Visible = false
    end
end

local function updateAtmosphere()
    local time = Lighting.ClockTime
    
    if time >= 6 and time < 18 then
        if time < 7 or time > 17 then
            atmosphere.Color = Color3.fromRGB(255, 170, 100)
            atmosphere.Decay = Color3.fromRGB(255, 120, 80)
            Lighting.OutdoorAmbient = Color3.fromRGB(200, 150, 100)
        else
            atmosphere.Color = Color3.fromRGB(200, 210, 230)
            atmosphere.Decay = Color3.fromRGB(100, 150, 200)
            Lighting.OutdoorAmbient = Color3.fromRGB(140, 140, 140)
        end
    else
        atmosphere.Color = Color3.fromRGB(40, 40, 70)
        atmosphere.Decay = Color3.fromRGB(20, 20, 40)
        Lighting.OutdoorAmbient = Color3.fromRGB(30, 30, 50)
    end
end

-- ═══════════════════════════════════════════════════════════
-- ACELERAÇÃO
-- ═══════════════════════════════════════════════════════════
local function accelerate()
    active = true
    
    TweenService:Create(clock, TweenInfo.new(1), {TextTransparency = 0}):Play()
    TweenService:Create(speed, TweenInfo.new(1), {TextTransparency = 0}):Play()
    TweenService:Create(standName, TweenInfo.new(1), {TextTransparency = 0}):Play()
    
    TweenService:Create(pucciAura, TweenInfo.new(2), {Brightness = 4}):Play()
    TweenService:Create(standAura, TweenInfo.new(2), {Brightness = 6}):Play()
    pucciParticles.Enabled = true
    standParticles.Enabled = true
    
    playerLight.Enabled = true
    
    accelLoop:Play()
    windLoop:Play()
    
    mainLoop = RunService.Heartbeat:Connect(function(dt)
        if not active then return end
        
        accel = accel + 0.011
        timeSpeed = math.pow(1.23, accel)
        
        if timeSpeed > 600 then
            timeSpeed = 600
        end
        
        Lighting.ClockTime = (Lighting.ClockTime + (timeSpeed * dt * 0.35)) % 24
        
        updateClock()
        speed.Text = string.format("×%.0f", timeSpeed)
        
        updateAtmosphere()
        
        -- Mostrar diálogos durante aceleração
        for _, dialogue in ipairs(DIALOGUES) do
            if dialogue.duringAccel and dialogue.showAt then
                if timeSpeed >= dialogue.showAt and not dialogueShown[dialogue.text] then
                    dialogueShown[dialogue.text] = true
                    task.spawn(function()
                        showDialogue(dialogue.text, dialogue.duration, dialogue.shout)
                    end)
                end
            end
        end
        
        if timeSpeed > 10 then
            blur.Size = math.min((timeSpeed - 10) / 25, 14)
        end
        
        if timeSpeed > 30 then
            sunRays.Intensity = math.min((timeSpeed - 30) / 400, 0.25)
        end
        
        if timeSpeed > 60 then
            colorCorrect.Saturation = math.min((timeSpeed - 60) / 120, 0.5)
            
            if math.random() < 0.06 then
                cameraShake(timeSpeed / 70, 0.2)
            end
        end
        
        if timeSpeed > 120 then
            colorCorrect.Brightness = math.min((timeSpeed - 120) / 500, 0.3)
            
            local pulse = 1 + math.sin(tick() * 14) * 0.18
            standName.TextSize = 32 * pulse
        end
        
        if timeSpeed > 200 then
            colorCorrect.Contrast = math.min((timeSpeed - 200) / 350, 0.5)
            
            if math.random() < 0.09 then
                tickSound.PlaybackSpeed = 1 + timeSpeed / 90
                tickSound:Play()
            end
        end
        
        if timeSpeed > 300 then
            if math.random() < 0.04 then
                flash.BackgroundTransparency = 0.85
                task.wait(0.04)
                flash.BackgroundTransparency = 1
            end
        end
        
        if timeSpeed > 400 then
            atmosphere.Glare = math.min((timeSpeed - 400) / 250, 1.5)
            atmosphere.Haze = math.min((timeSpeed - 400) / 350, 2)
            
            if math.random() < 0.07 then
                cameraShake(timeSpeed / 35, 0.3)
            end
        end
        
        accelLoop.PlaybackSpeed = 1 + (timeSpeed / 130)
        accelLoop.Volume = math.min(0.4 + timeSpeed / 900, 0.75)
        
        windLoop.PlaybackSpeed = 1 + (timeSpeed / 110)
        windLoop.Volume = math.min(0.3 + timeSpeed / 700, 0.65)
        
        if timeSpeed >= 500 then
            reachHeaven()
        end
    end)
end

-- ═══════════════════════════════════════════════════════════
-- PARAÍSO
-- ═══════════════════════════════════════════════════════════
function reachHeaven()
    active = false
    if mainLoop then mainLoop:Disconnect() end
    
    accelLoop:Stop()
    windLoop:Stop()
    
    playerLight.Enabled = false
    pucciParticles.Enabled = false
    standParticles.Enabled = false
    
    dialogueBox.Visible = false
    
    cameraShake(120, 2.5)
    
    finalSound:Play()
    
    flash.Backgrou
