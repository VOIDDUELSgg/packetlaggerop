--[[
	VOID PACKET LAGGER
	Premium Black & White UI
	+ esquerdo = abrir configs | + / - direito = escala da GUI
]]

local Players      = game:GetService("Players")
local UIS          = game:GetService("UserInputService")
local TS           = game:GetService("TweenService")
local RS           = game:GetService("ReplicatedStorage")
local HttpService  = game:GetService("HttpService")

local LP = Players.LocalPlayer

-- ===== STATE =====
local state = {
	active = false,
	power = 10000,
	key = Enum.KeyCode.M,
	expanded = false,
	binding = false,
	bindingCFrame = false,
	locked = false,
	scale = 0.85,
	cframeEnabled = false,
	cframeStud = 8,
	cframeTime = 0.15,
	cframeKey = Enum.KeyCode.C,
}

local PacketLaggerUI = {
	state = state,
	onToggle = function(active) end,
	onPower = function(value) end,
}


-- ===== SAVE / LOAD CONFIG =====
local CONFIG_FILE = "VoidPacketLagger_config.json"
local canFile = (typeof(writefile) == "function") and (typeof(readfile) == "function") and (typeof(isfile) == "function")
local savedPos -- {xs, xo, ys, yo}

local function keyFromName(name, default)
	local ok, key = pcall(function() return Enum.KeyCode[name] end)
	if ok and key then return key end
	return default
end

local function loadConfig()
	if not canFile then return end
	local ok, data = pcall(function()
		if isfile(CONFIG_FILE) then
			return HttpService:JSONDecode(readfile(CONFIG_FILE))
		end
	end)
	if not ok or type(data) ~= "table" then return end
	if tonumber(data.power) then state.power = math.clamp(math.floor(data.power), 1, 100000) end
	if tonumber(data.scale) then state.scale = math.clamp(data.scale, 0.55, 1.35) end
	if type(data.cframeEnabled) == "boolean" then state.cframeEnabled = data.cframeEnabled end
	if tonumber(data.cframeStud) then state.cframeStud = math.clamp(data.cframeStud, 0.1, 500) end
	if tonumber(data.cframeTime) then state.cframeTime = math.clamp(data.cframeTime, 0.01, 60) end
	if type(data.locked) == "boolean" then state.locked = data.locked end
	if type(data.expanded) == "boolean" then state.expanded = data.expanded end
	if type(data.key) == "string" then state.key = keyFromName(data.key, state.key) end
	if type(data.cframeKey) == "string" then state.cframeKey = keyFromName(data.cframeKey, state.cframeKey) end
	if type(data.pos) == "table" and #data.pos == 4 then savedPos = data.pos end
end

local saveQueued = false
local saveNow
local function saveConfig()
	if not canFile or saveQueued then return end
	saveQueued = true
	task.delay(0.4, function()
		saveQueued = false
		saveNow()
	end)
end

loadConfig()

-- ===== COLORS (Premium B&W) =====
local BLACK       = Color3.fromRGB(8, 8, 10)
local DARK        = Color3.fromRGB(16, 16, 20)
local CARD        = Color3.fromRGB(24, 24, 28)
local SURFACE     = Color3.fromRGB(32, 32, 38)
local BORDER      = Color3.fromRGB(55, 55, 62)
local WHITE       = Color3.fromRGB(245, 245, 250)
local SOFT        = Color3.fromRGB(180, 180, 190)
local DIM         = Color3.fromRGB(120, 120, 130)
local ACCENT      = Color3.fromRGB(255, 255, 255)
local ACTIVE_COL  = Color3.fromRGB(230, 230, 240)
local GREEN       = Color3.fromRGB(80, 200, 120)

-- ===== HELPERS =====
local function corner(obj, r)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, r)
	c.Parent = obj
	return c
end

local function stroke(obj, color, thick, transp)
	local s = Instance.new("UIStroke")
	s.Color = color or BORDER
	s.Thickness = thick or 1
	s.Transparency = transp or 0.25
	s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	s.Parent = obj
	return s
end

local function label(parent, text, size, pos, sz, font, color, align)
	local l = Instance.new("TextLabel")
	l.BackgroundTransparency = 1
	l.Text = text
	l.TextSize = size
	l.Position = pos
	l.Size = sz
	l.Font = font or Enum.Font.GothamBold
	l.TextColor3 = color or WHITE
	l.TextXAlignment = align or Enum.TextXAlignment.Left
	l.Parent = parent
	return l
end

local function makeBtn(parent, text, size, pos, sz)
	local b = Instance.new("TextButton")
	b.AutoButtonColor = false
	b.BorderSizePixel = 0
	b.Text = text
	b.TextSize = size
	b.Font = Enum.Font.GothamBold
	b.TextColor3 = WHITE
	b.Position = pos
	b.Size = sz
	b.BackgroundColor3 = SURFACE
	corner(b, 10)
	stroke(b, BORDER, 1, 0.3)
	b.Parent = parent
	return b
end

-- ===== PACKET LOGIC =====
local lagging = false
local lagThread = nil
local intensity = state.power
local Event

do
	local ok, net = pcall(function()
		local pkgs = RS:WaitForChild("Packages", 5)
		return pkgs and pkgs:WaitForChild("Net", 5)
	end)
	if ok and net then
		Event = net:GetChildren()[6]
	end
	if not Event then
		warn("[Void] RemoteEvent não encontrado (Packages.Net kids[6])")
	end
end

local function startLagging()
	if lagging then return end
	if not Event then
		warn("[Void] Event nil — não foi possível iniciar")
		return
	end
	lagging = true
	local payload = table.create(intensity, function() end)
	lagThread = task.spawn(function()
		while lagging do
			for _ = 1, 3 do
				pcall(function() Event:FireServer(payload) end)
			end
			task.wait(0.01)
		end
	end)
end

local function stopLagging()
	if not lagging then return end
	lagging = false
	if lagThread then
		pcall(task.cancel, lagThread)
		lagThread = nil
	end
end

-- ===== CFRAME LOOP =====
task.spawn(function()
	while true do
		if state.cframeEnabled and lagging then
			local char = LP.Character
			local hrp = char and char:FindFirstChild("HumanoidRootPart")
			local hum = char and char:FindFirstChildOfClass("Humanoid")
			if hrp and hum and hum.Health > 0 and hum.MoveDirection.Magnitude > 0.05 then
				hrp.CFrame = hrp.CFrame + (hum.MoveDirection.Unit * state.cframeStud)
			end
			task.wait(state.cframeTime)
		else
			task.wait(0.05)
		end
	end
end)

-- ===== SCREEN GUI =====
local gui = Instance.new("ScreenGui")
gui.Name = "VoidPacketLagger"
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.IgnoreGuiInset = true
local okParent = pcall(function()
	gui.Parent = (gethui and gethui()) or game:GetService("CoreGui")
end)
if not okParent or not gui.Parent then
	gui.Parent = LP:WaitForChild("PlayerGui")
end

-- ===== DIMENSIONS =====
local W, H_COLLAPSED, H_EXPANDED = 340, 130, 360

local root = Instance.new("Frame")
root.Name = "Panel"
root.Size = UDim2.fromOffset(W, state.expanded and H_EXPANDED or H_COLLAPSED)
root.Position = UDim2.new(0.5, -W / 2, 0.5, -H_COLLAPSED / 2)
if savedPos then
	local ok = pcall(function()
		root.Position = UDim2.new(savedPos[1], savedPos[2], savedPos[3], savedPos[4])
	end)
	if not ok then root.Position = UDim2.new(0.5, -W / 2, 0.5, -H_COLLAPSED / 2) end
end
root.BackgroundColor3 = BLACK
root.BorderSizePixel = 0
root.ClipsDescendants = true
root.Active = true
root.Parent = gui
corner(root, 18)
stroke(root, Color3.fromRGB(70, 70, 80), 1.4, 0.15)

local uiScale = Instance.new("UIScale")
uiScale.Scale = state.scale
uiScale.Parent = root

-- subtle top highlight
local topLine = Instance.new("Frame")
topLine.Size = UDim2.new(1, -24, 0, 1)
topLine.Position = UDim2.fromOffset(12, 0)
topLine.BackgroundColor3 = Color3.fromRGB(90, 90, 100)
topLine.BackgroundTransparency = 0.6
topLine.BorderSizePixel = 0
topLine.Parent = root

-- ===== HEADER =====
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 44)
header.BackgroundTransparency = 1
header.Parent = root

local title = label(header, "VOID PACKET LAGGER", 16, UDim2.fromOffset(16, 12), UDim2.fromOffset(220, 22),
	Enum.Font.GothamBlack, WHITE)

local lockBtn = makeBtn(header, state.locked and "🔒" or "🔓", 14, UDim2.new(1, -48, 0, 9), UDim2.fromOffset(32, 26))
lockBtn.BackgroundColor3 = DARK
lockBtn.TextColor3 = state.locked and WHITE or SOFT

-- ===== MAIN ROW (Activate + side controls) =====
local mainRow = Instance.new("Frame")
mainRow.Position = UDim2.fromOffset(12, 52)
mainRow.Size = UDim2.new(1, -24, 0, 58)
mainRow.BackgroundTransparency = 1
mainRow.Parent = root

-- LEFT: + (open configs)
local expandBtn = makeBtn(mainRow, state.expanded and "−" or "+", 20, UDim2.fromOffset(0, 8), UDim2.fromOffset(42, 42))
expandBtn.BackgroundColor3 = SURFACE

-- CENTER: Activate button
local main = Instance.new("TextButton")
main.AutoButtonColor = false
main.BorderSizePixel = 0
main.Font = Enum.Font.GothamBlack
main.TextSize = 17
main.TextColor3 = WHITE
main.Text = "INACTIVE"
main.Position = UDim2.fromOffset(50, 4)
main.Size = UDim2.new(1, -150, 0, 50)
main.BackgroundColor3 = DARK
main.Parent = mainRow
corner(main, 12)
local mainStroke = stroke(main, BORDER, 1.5, 0.2)

-- RIGHT: Scale controls (+ and -)
local scaleCol = Instance.new("Frame")
scaleCol.Position = UDim2.new(1, -88, 0, 4)
scaleCol.Size = UDim2.fromOffset(88, 50)
scaleCol.BackgroundTransparency = 1
scaleCol.Parent = mainRow

local scalePlus = makeBtn(scaleCol, "+", 16, UDim2.fromOffset(0, 0), UDim2.fromOffset(40, 22))
local scaleMinus = makeBtn(scaleCol, "−", 16, UDim2.fromOffset(0, 28), UDim2.fromOffset(40, 22))
scalePlus.BackgroundColor3 = SURFACE
scaleMinus.BackgroundColor3 = SURFACE

local scaleLabel = label(scaleCol, "SIZE", 9, UDim2.fromOffset(44, 16), UDim2.fromOffset(42, 18),
	Enum.Font.GothamMedium, DIM, Enum.TextXAlignment.Center)

-- ===== EXPANDED CONTENT =====
local content = Instance.new("Frame")
content.Position = UDim2.fromOffset(12, 120)
content.Size = UDim2.new(1, -24, 0, 220)
content.BackgroundTransparency = 1
content.Visible = state.expanded
content.Parent = root

-- divider
local divider = Instance.new("Frame")
divider.Size = UDim2.new(1, 0, 0, 1)
divider.Position = UDim2.fromOffset(0, 0)
divider.BackgroundColor3 = BORDER
divider.BackgroundTransparency = 0.4
divider.BorderSizePixel = 0
divider.Parent = content

-- --- POWER ---
local pwrCard = Instance.new("Frame")
pwrCard.Position = UDim2.fromOffset(0, 14)
pwrCard.Size = UDim2.new(1, 0, 0, 48)
pwrCard.BackgroundColor3 = CARD
pwrCard.BorderSizePixel = 0
pwrCard.Parent = content
corner(pwrCard, 12)
stroke(pwrCard, BORDER, 1, 0.35)

label(pwrCard, "POWER", 12, UDim2.fromOffset(14, 14), UDim2.fromOffset(60, 20), Enum.Font.GothamBold, SOFT)

local minus = makeBtn(pwrCard, "−", 16, UDim2.fromOffset(90, 10), UDim2.fromOffset(32, 28))
local plus = makeBtn(pwrCard, "+", 16, UDim2.new(1, -46, 0, 10), UDim2.fromOffset(32, 28))

local valueBox = Instance.new("TextBox")
valueBox.Position = UDim2.fromOffset(128, 10)
valueBox.Size = UDim2.new(1, -180, 0, 28)
valueBox.BackgroundColor3 = SURFACE
valueBox.BorderSizePixel = 0
valueBox.ClearTextOnFocus = false
valueBox.Font = Enum.Font.GothamBold
valueBox.TextSize = 14
valueBox.TextColor3 = WHITE
valueBox.Text = tostring(state.power)
valueBox.TextXAlignment = Enum.TextXAlignment.Center
valueBox.Parent = pwrCard
corner(valueBox, 8)
stroke(valueBox, BORDER, 1, 0.35)

-- --- KEYBIND ---
local keyCard = Instance.new("Frame")
keyCard.Position = UDim2.fromOffset(0, 70)
keyCard.Size = UDim2.new(1, 0, 0, 42)
keyCard.BackgroundColor3 = CARD
keyCard.BorderSizePixel = 0
keyCard.Parent = content
corner(keyCard, 12)
stroke(keyCard, BORDER, 1, 0.35)

label(keyCard, "KEYBIND", 12, UDim2.fromOffset(14, 11), UDim2.fromOffset(80, 20), Enum.Font.GothamBold, SOFT)
local keyBtn = makeBtn(keyCard, "[" .. state.key.Name .. "]", 13, UDim2.new(1, -100, 0, 7), UDim2.fromOffset(86, 28))

-- --- CFRAME ---
local cfCard = Instance.new("Frame")
cfCard.Position = UDim2.fromOffset(0, 120)
cfCard.Size = UDim2.new(1, 0, 0, 96)
cfCard.BackgroundColor3 = CARD
cfCard.BorderSizePixel = 0
cfCard.Parent = content
corner(cfCard, 12)
stroke(cfCard, BORDER, 1, 0.35)

label(cfCard, "CFRAME TP", 12, UDim2.fromOffset(14, 8), UDim2.fromOffset(100, 18), Enum.Font.GothamBold, SOFT)

-- toggle
label(cfCard, "Active", 12, UDim2.fromOffset(14, 34), UDim2.fromOffset(50, 20), Enum.Font.GothamMedium, DIM)

local cfTrack = Instance.new("TextButton")
cfTrack.Size = UDim2.fromOffset(40, 22)
cfTrack.Position = UDim2.fromOffset(70, 33)
cfTrack.BackgroundColor3 = SURFACE
cfTrack.Text = ""
cfTrack.AutoButtonColor = false
cfTrack.Parent = cfCard
corner(cfTrack, 11)
stroke(cfTrack, BORDER, 1, 0.3)

local cfKnob = Instance.new("Frame")
cfKnob.Size = UDim2.fromOffset(16, 16)
cfKnob.Position = UDim2.fromOffset(3, 3)
cfKnob.BackgroundColor3 = WHITE
cfKnob.Parent = cfTrack
corner(cfKnob, 8)

-- Stud
label(cfCard, "Stud", 11, UDim2.fromOffset(130, 34), UDim2.fromOffset(36, 18), Enum.Font.GothamMedium, DIM)
local studBox = Instance.new("TextBox")
studBox.Position = UDim2.fromOffset(168, 32)
studBox.Size = UDim2.fromOffset(48, 22)
studBox.BackgroundColor3 = SURFACE
studBox.BorderSizePixel = 0
studBox.ClearTextOnFocus = false
studBox.Font = Enum.Font.GothamBold
studBox.TextSize = 12
studBox.TextColor3 = WHITE
studBox.Text = tostring(state.cframeStud)
studBox.TextXAlignment = Enum.TextXAlignment.Center
studBox.Parent = cfCard
corner(studBox, 7)
stroke(studBox, BORDER, 1, 0.35)

-- Time
label(cfCard, "Time", 11, UDim2.fromOffset(230, 34), UDim2.fromOffset(36, 18), Enum.Font.GothamMedium, DIM)
local timeBox = Instance.new("TextBox")
timeBox.Position = UDim2.fromOffset(268, 32)
timeBox.Size = UDim2.fromOffset(48, 22)
timeBox.BackgroundColor3 = SURFACE
timeBox.BorderSizePixel = 0
timeBox.ClearTextOnFocus = false
timeBox.Font = Enum.Font.GothamBold
timeBox.TextSize = 12
timeBox.TextColor3 = WHITE
timeBox.Text = tostring(state.cframeTime)
timeBox.TextXAlignment = Enum.TextXAlignment.Center
timeBox.Parent = cfCard
corner(timeBox, 7)
stroke(timeBox, BORDER, 1, 0.35)

-- CFrame key
label(cfCard, "Key", 11, UDim2.fromOffset(14, 66), UDim2.fromOffset(36, 18), Enum.Font.GothamMedium, DIM)
local cfKeyBtn = makeBtn(cfCard, "[" .. state.cframeKey.Name .. "]", 12, UDim2.fromOffset(56, 62), UDim2.fromOffset(72, 26))

saveNow = function()
	local p = root.Position
	pcall(function()
		writefile(CONFIG_FILE, HttpService:JSONEncode({
			power = state.power,
			scale = state.scale,
			cframeEnabled = state.cframeEnabled,
			cframeStud = state.cframeStud,
			cframeTime = state.cframeTime,
			locked = state.locked,
			expanded = state.expanded,
			key = state.key.Name,
			cframeKey = state.cframeKey.Name,
			pos = { p.X.Scale, p.X.Offset, p.Y.Scale, p.Y.Offset },
		}))
	end)
end

-- ===== UI LOGIC =====
local function refreshMain()
	if state.active then
		main.Text = "ACTIVE"
		main.BackgroundColor3 = Color3.fromRGB(40, 40, 48)
		mainStroke.Color = WHITE
		mainStroke.Thickness = 1.8
		mainStroke.Transparency = 0.1
		main.TextColor3 = WHITE
	else
		main.Text = "INACTIVE"
		main.BackgroundColor3 = DARK
		mainStroke.Color = BORDER
		mainStroke.Thickness = 1.5
		mainStroke.Transparency = 0.2
		main.TextColor3 = SOFT
	end
end

local function paintCFrame()
	TS:Create(cfKnob, TweenInfo.new(0.15), {
		Position = state.cframeEnabled and UDim2.fromOffset(21, 3) or UDim2.fromOffset(3, 3)
	}):Play()
	cfTrack.BackgroundColor3 = state.cframeEnabled and GREEN or SURFACE
end

local function setActive(v)
	state.active = v
	refreshMain()
	if v then startLagging() else stopLagging() end
	pcall(PacketLaggerUI.onToggle, v)
end

local function setPower(v)
	v = math.clamp(math.floor(tonumber(v) or state.power), 1, 100000)
	state.power = v
	intensity = v
	valueBox.Text = tostring(v)
	saveConfig()
	pcall(PacketLaggerUI.onPower, v)
end

local function setExpanded(v)
	state.expanded = v
	expandBtn.Text = v and "−" or "+"
	content.Visible = v
	local h = v and H_EXPANDED or H_COLLAPSED
	TS:Create(root, TweenInfo.new(0.22, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
		Size = UDim2.fromOffset(W, h)
	}):Play()
	saveConfig()
end

local function setScale(delta)
	state.scale = math.clamp(state.scale + delta, 0.55, 1.35)
	TS:Create(uiScale, TweenInfo.new(0.15), {Scale = state.scale}):Play()
	saveConfig()
end

local function updateCFrameInputs()
	local s = tonumber(studBox.Text)
	if s and s > 0 then
		state.cframeStud = math.clamp(s, 0.1, 500)
	end
	studBox.Text = tostring(state.cframeStud)

	local t = tonumber(timeBox.Text)
	if t and t >= 0.01 then
		state.cframeTime = math.clamp(t, 0.01, 60)
	end
	timeBox.Text = tostring(state.cframeTime)
	saveConfig()
end

-- ===== CONNECTIONS =====
main.Activated:Connect(function()
	setActive(not state.active)
end)

expandBtn.Activated:Connect(function()
	setExpanded(not state.expanded)
end)

scalePlus.Activated:Connect(function() setScale(0.08) end)
scaleMinus.Activated:Connect(function() setScale(-0.08) end)

lockBtn.Activated:Connect(function()
	state.locked = not state.locked
	lockBtn.Text = state.locked and "🔒" or "🔓"
	lockBtn.TextColor3 = state.locked and WHITE or SOFT
	saveConfig()
end)

minus.Activated:Connect(function() setPower(state.power - 1000) end)
plus.Activated:Connect(function() setPower(state.power + 1000) end)
valueBox.FocusLost:Connect(function() setPower(valueBox.Text) end)

keyBtn.Activated:Connect(function()
	state.binding = true
	state.bindingCFrame = false
	keyBtn.Text = "..."
end)

cfKeyBtn.Activated:Connect(function()
	state.bindingCFrame = true
	state.binding = false
	cfKeyBtn.Text = "..."
end)

cfTrack.Activated:Connect(function()
	state.cframeEnabled = not state.cframeEnabled
	paintCFrame()
	saveConfig()
end)

studBox.FocusLost:Connect(updateCFrameInputs)
timeBox.FocusLost:Connect(updateCFrameInputs)

UIS.InputBegan:Connect(function(input, processed)
	if state.binding and input.UserInputType == Enum.UserInputType.Keyboard then
		if input.KeyCode ~= Enum.KeyCode.Escape then
			state.key = input.KeyCode
		end
		state.binding = false
		keyBtn.Text = "[" .. state.key.Name .. "]"
		saveConfig()
		return
	end

	if state.bindingCFrame and input.UserInputType == Enum.UserInputType.Keyboard then
		if input.KeyCode ~= Enum.KeyCode.Escape then
			state.cframeKey = input.KeyCode
		end
		state.bindingCFrame = false
		cfKeyBtn.Text = "[" .. state.cframeKey.Name .. "]"
		saveConfig()
		return
	end

	if not processed then
		if input.KeyCode == state.key then
			setActive(not state.active)
		elseif input.KeyCode == state.cframeKey then
			state.cframeEnabled = not state.cframeEnabled
			paintCFrame()
			saveConfig()
		end
	end
end)

-- Drag
do
	local dragging, dragStart, startPos
	header.InputBegan:Connect(function(i)
		if state.locked then return end
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = i.Position
			startPos = root.Position
			i.Changed:Connect(function()
				if i.UserInputState == Enum.UserInputState.End then
					dragging = false
					saveConfig()
				end
			end)
		end
	end)
	UIS.InputChanged:Connect(function(i)
		if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
			local d = i.Position - dragStart
			root.Position = UDim2.new(
				startPos.X.Scale, startPos.X.Offset + d.X,
				startPos.Y.Scale, startPos.Y.Offset + d.Y
			)
		end
	end)
end

-- Init
refreshMain()
paintCFrame()

return PacketLaggerUI
