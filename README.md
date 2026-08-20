-- ============================================================
-- FUNÇÕES CORRIGIDAS: Botões e Painel Mobile Arrastáveis
-- Substitua as funções antigas no seu script por estas
-- ============================================================

local function createMobilePanel()
	local panel = Instance.new("ScreenGui")
	panel.Name = "BloodHoundsMobilePanel"
	panel.ResetOnSpawn = false
	panel.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	pcall(function()
		if syn and syn.protect_gui then syn.protect_gui(panel) end
	end)
	if not pcall(function() panel.Parent = game:GetService("CoreGui") end) then
		panel.Parent = LP:WaitForChild("PlayerGui")
	end

	local BTN_W, BTN_H = 60, 60
	local GAP = 8
	local COLUMNS = 2
	local ROWS = 4
	local PANEL_W = BTN_W * COLUMNS + GAP * (COLUMNS - 1)
	local PANEL_H = BTN_H * ROWS + (GAP + 10) * (ROWS - 1)

	local container = Instance.new("Frame", panel)
	container.Name = "FloatingPanel"
	container.Size = UDim2.new(0, PANEL_W, 0, PANEL_H)
	container.Position = UDim2.new(0, 10, 0, 0)
	container.BackgroundTransparency = 1
	container.BorderSizePixel = 0
	container.Active = true
	container.Selectable = true
	container.ClipsDescendants = false

	local btnContainer = Instance.new("Frame", container)
	btnContainer.Name = "ButtonsContainer"
	btnContainer.Size = UDim2.new(1, 0, 1, 0)
	btnContainer.BackgroundTransparency = 1
	btnContainer.ClipsDescendants = false

	local SILVER = Color3.fromRGB(180, 180, 190)
	local WHITE = Color3.fromRGB(255, 255, 255)
	local INACTIVE_BG = Color3.fromRGB(10,10,10)
	local INACTIVE_TEXT = Color3.fromRGB(225,225,225)
	local STROKE_COLOR = Color3.fromRGB(70,70,70)
	local ACTIVE_BG = SILVER
	local ACTIVE_TEXT = WHITE

	local buttons = {}
	local buttonNames = {"DropBR", "AutoLeft", "AutoBat", "AutoRight", "TpDown", "Carry", "Lagger1", "Lagger2"}
	local buttonTexts = {"DROP\nBR", "AUTO\nLEFT", "BAT\nAIMBOT", "AUTO\nRIGHT", "TP\nDOWN", "CARRY\nSPD", "LAGGER\n1", "LAGGER\n2"}

	local function createButton(name, text, order, isToggle, callback)
		local btn = Instance.new("TextButton", btnContainer)
		btn.Name = name
		btn.Size = UDim2.new(0, BTN_W, 0, BTN_H)
		btn.BackgroundColor3 = INACTIVE_BG
		btn.BorderSizePixel = 0
		btn.Text = ""
		btn.AutoButtonColor = false
		btn.ZIndex = 10
		btn.Active = true

		local savedPos = savedButtonPositions[name]
		if savedPos then
			btn.Position = UDim2.new(0, savedPos.X or 0, 0, savedPos.Y or 0)
		else
			local defX, defY = getDefaultButtonPosition(name)
			btn.Position = UDim2.new(0, defX, 0, defY)
		end

		Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 18)

		local stroke = Instance.new("UIStroke", btn)
		stroke.Color = STROKE_COLOR
		stroke.Thickness = 1.2
		stroke.Transparency = 0.4
		stroke.Name = "NormalStroke"

		local label = Instance.new("TextLabel", btn)
		label.Size = UDim2.new(1, 0, 1, 0)
		label.BackgroundTransparency = 1
		label.Text = text
		label.TextColor3 = INACTIVE_TEXT
		label.Font = Enum.Font.GothamBold
		label.TextSize = 10
		label.TextWrapped = true
		label.ZIndex = 11
		label.Active = false

		local active = false
		local function setActive(state)
			active = state
			if active then
				btn.BackgroundColor3 = ACTIVE_BG
				label.TextColor3 = ACTIVE_TEXT
				stroke.Color = SILVER
				stroke.Transparency = 0
			else
				btn.BackgroundColor3 = INACTIVE_BG
				label.TextColor3 = INACTIVE_TEXT
				stroke.Color = STROKE_COLOR
				stroke.Transparency = 0.4
			end
		end

		-- Sistema de drag robusto com rastreamento de input específico
		local dragInput = nil
		local dragStart = nil
		local startPos = nil
		local hasMoved = false
		local movedDistance = 0

		btn.InputBegan:Connect(function(inp)
			if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
				dragInput = inp
				dragStart = inp.Position
				startPos = btn.Position
				hasMoved = false
				movedDistance = 0
				_isDraggingButton = true
			end
		end)

		btn.InputChanged:Connect(function(inp)
			if dragInput and inp == dragInput then
				if inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch then
					local delta = inp.Position - dragStart
					movedDistance = delta.Magnitude
					if editModeEnabled and not uiLocked and movedDistance > 3 then
						hasMoved = true
						btn.Position = UDim2.new(0, startPos.X.Offset + delta.X, 0, startPos.Y.Offset + delta.Y)
					end
				end
			end
		end)

		btn.InputEnded:Connect(function(inp)
			if dragInput and inp == dragInput then
				if not hasMoved and movedDistance < 3 then
					-- Foi um clique/toque, não um drag
					if isToggle then
						if editModeEnabled and not uiLocked then
							if callback then callback(function() end) end
						else
							if callback then callback(setActive) end
						end
					else
						if callback then callback(setActive, active) end
					end
				elseif editModeEnabled and not uiLocked and hasMoved then
					-- Salvou nova posição
					savedButtonPositions[name] = { X = btn.Position.X.Offset, Y = btn.Position.Y.Offset }
				end
				dragInput = nil
				dragStart = nil
				startPos = nil
				hasMoved = false
				movedDistance = 0
				_isDraggingButton = false
			end
		end)

		buttons[name] = {btn = btn, setActive = setActive, label = label}
		return setActive
	end

	for i, name in ipairs(buttonNames) do
		local text = buttonTexts[i]
		local callback
		if name == "DropBR" then
			callback = function(setActive)
				if autoBatEnabled then return end
				setActive(true)
				executeDropWithToggle(function(v)
					if dropBrainrotSetVisual then dropBrainrotSetVisual(v) end
				end)
				task.delay(0.3, function() setActive(false) end)
			end
		elseif name == "AutoLeft" then
			callback = function(setActive)
				autoLeftEnabled = not autoLeftEnabled
				setActive(autoLeftEnabled)
				if autoLeftEnabled then startAutoLeft() else stopAutoLeft() end
				if autoLeftSetVisual then autoLeftSetVisual(autoLeftEnabled) end
			end
		elseif name == "AutoBat" then
			callback = function(setActive)
				if not autoBatEnabled then enableAutoBat() else disableAutoBat() end
				setActive(autoBatEnabled)
			end
		elseif name == "AutoRight" then
			callback = function(setActive)
				autoRightEnabled = not autoRightEnabled
				setActive(autoRightEnabled)
				if autoRightEnabled then startAutoRight() else stopAutoRight() end
				if autoRightSetVisual then autoRightSetVisual(autoRightEnabled) end
			end
		elseif name == "TpDown" then
			callback = function(setActive)
				doTpDown()
				setActive(true)
				task.delay(0.2, function() setActive(false) end)
			end
		elseif name == "Carry" then
			callback = function(setActive)
				if not speedMode then
					speedMode = true; laggerToggled = false; laggerLevel = 1; setActive(true)
					if buttons.Lagger1 and buttons.Lagger1.setActive then buttons.Lagger1.setActive(false) end
					if buttons.Lagger2 and buttons.Lagger2.setActive then buttons.Lagger2.setActive(false) end
				else
					speedMode = false; setActive(false)
				end
				refreshSpeedModeLabel()
			end
		elseif name == "Lagger1" then
			callback = function(setActive)
				if speedMode then speedMode = false; if mobSetCarry then mobSetCarry(false) end end
				if not laggerToggled or laggerLevel ~= 1 then
					laggerToggled = true; laggerLevel = 1; setActive(true)
					if buttons.Lagger2 and buttons.Lagger2.setActive then buttons.Lagger2.setActive(false) end
				else
					laggerToggled = false; laggerLevel = 1; setActive(false)
				end
				refreshSpeedModeLabel()
			end
		elseif name == "Lagger2" then
			callback = function(setActive)
				if speedMode then speedMode = false; if mobSetCarry then mobSetCarry(false) end end
				if not laggerToggled or laggerLevel ~= 2 then
					laggerToggled = true; laggerLevel = 2; setActive(true)
					if buttons.Lagger1 and buttons.Lagger1.setActive then buttons.Lagger1.setActive(false) end
				else
					laggerToggled = false; laggerLevel = 1; setActive(false)
				end
				refreshSpeedModeLabel()
			end
		end

		local setActive = createButton(name, text, i-1, true, callback)
		if name == "AutoBat" then mobSetAutoBat = setActive end
		if name == "AutoLeft" then mobSetAutoLeft = setActive end
		if name == "AutoRight" then mobSetAutoRight = setActive end
		if name == "DropBR" then mobSetDropBR = setActive end
		if name == "TpDown" then mobSetTpDown = setActive end
		if name == "Carry" then mobSetCarry = setActive end
		if name == "Lagger1" then mobSetLagger1 = setActive end
		if name == "Lagger2" then mobSetLagger2 = setActive end
	end

	if buttons.AutoBat and buttons.AutoBat.setActive then buttons.AutoBat.setActive(autoBatEnabled) end
	if buttons.AutoLeft and buttons.AutoLeft.setActive then buttons.AutoLeft.setActive(autoLeftEnabled) end
	if buttons.AutoRight and buttons.AutoRight.setActive then buttons.AutoRight.setActive(autoRightEnabled) end
	if buttons.Carry and buttons.Carry.setActive then buttons.Carry.setActive(speedMode) end
	if buttons.Lagger1 and buttons.Lagger1.setActive then buttons.Lagger1.setActive(laggerToggled and laggerLevel == 1) end
	if buttons.Lagger2 and buttons.Lagger2.setActive then buttons.Lagger2.setActive(laggerToggled and laggerLevel == 2) end

	if savedMobilePanelPos then
		container.Position = UDim2.new(
			savedMobilePanelPos.XScale or 0, savedMobilePanelPos.XOffset or 10,
			savedMobilePanelPos.YScale or 0, savedMobilePanelPos.YOffset or 0
		)
	end

	-- Drag do painel com rastreamento de input específico
	local panelDragInput = nil
	local panelDragStart = nil
	local panelStartPos = nil

	local function startDragPanel(input)
		if uiLocked or _isDraggingButton then return end
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			panelDragInput = input
			panelDragStart = input.Position
			panelStartPos = container.Position
		end
	end

	local function onDragPanel(input)
		if not panelDragInput or input ~= panelDragInput then return end
		if uiLocked then return end
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			if panelStartPos then
				local delta = input.Position - panelDragStart
				local newX = panelStartPos.X.Offset + delta.X
				local newY = panelStartPos.Y.Offset + delta.Y
				container.Position = UDim2.new(panelStartPos.X.Scale, newX, panelStartPos.Y.Scale, newY)
			end
		end
	end

	local function endDragPanel(input)
		if panelDragInput and input == panelDragInput then
			panelDragInput = nil
			panelDragStart = nil
			panelStartPos = nil
			savedMobilePanelPos = {
				XScale = container.Position.X.Scale, XOffset = container.Position.X.Offset,
				YScale = container.Position.Y.Scale, YOffset = container.Position.Y.Offset
			}
		end
	end

	container.InputBegan:Connect(startDragPanel)
	UIS.InputChanged:Connect(onDragPanel)
	UIS.InputEnded:Connect(endDragPanel)

	return panel
end

function createInstaResetFloatingButton()
	local SILVER = Color3.fromRGB(180, 180, 190)
	local panel = Instance.new("ScreenGui")
	panel.Name = "InstaResetButton"
	panel.ResetOnSpawn = false
	panel.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	panel.DisplayOrder = 20
	pcall(function()
		if syn and syn.protect_gui then syn.protect_gui(panel) end
	end)
	if not pcall(function() panel.Parent = game:GetService("CoreGui") end) then
		panel.Parent = LP:WaitForChild("PlayerGui")
	end

	local btnFrame = Instance.new("Frame", panel)
	btnFrame.Size = UDim2.new(0, 60, 0, 60)
	btnFrame.Name = "Frame"
	btnFrame.Active = true
	if instaResetFloatingPos then
		btnFrame.Position = UDim2.new(instaResetFloatingPos.XScale or 0.5, instaResetFloatingPos.XOffset or -120, instaResetFloatingPos.YScale or 0, instaResetFloatingPos.YOffset or 10)
	else
		btnFrame.Position = UDim2.new(0.5, -120, 0, 10)
	end
	btnFrame.BackgroundColor3 = Color3.fromRGB(0,0,0)
	btnFrame.BackgroundTransparency = 0
	btnFrame.BorderSizePixel = 0
	btnFrame.ZIndex = 20
	Instance.new("UICorner", btnFrame).CornerRadius = UDim.new(0, 18)

	local label = Instance.new("TextLabel", btnFrame)
	label.Size = UDim2.new(1, 0, 1, 0)
	label.BackgroundTransparency = 1
	label.Text = "RESET"
	label.TextColor3 = SILVER
	label.Font = Enum.Font.GothamBold
	label.TextSize = 12
	label.TextWrapped = true
	label.ZIndex = 21
	label.Active = false

	local function setActive(state)
		if state then
			btnFrame.BackgroundColor3 = SILVER
			label.TextColor3 = Color3.fromRGB(0,0,0)
		else
			btnFrame.BackgroundColor3 = Color3.fromRGB(0,0,0)
			label.TextColor3 = SILVER
		end
	end

	local dragInput = nil
	local dragStart = nil
	local startPos = nil
	local hasMoved = false

	btnFrame.InputBegan:Connect(function(inp)
		if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
			dragInput = inp
			dragStart = inp.Position
			startPos = btnFrame.Position
			hasMoved = false
		end
	end)

	btnFrame.InputChanged:Connect(function(inp)
		if dragInput and inp == dragInput then
			if inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch then
				local delta = inp.Position - dragStart
				if delta.Magnitude > 5 then hasMoved = true end
				if hasMoved and not uiLocked then
					btnFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
				end
			end
		end
	end)

	btnFrame.InputEnded:Connect(function(inp)
		if dragInput and inp == dragInput then
			if not hasMoved then
				setActive(true)
				instaReset()
				if setInstaResetVisual then setInstaResetVisual(true) end
				task.delay(0.3, function()
					if setInstaResetVisual then setInstaResetVisual(false) end
					setActive(false)
				end)
			elseif not uiLocked and hasMoved then
				instaResetFloatingPos = {
					XScale = btnFrame.Position.X.Scale, XOffset = btnFrame.Position.X.Offset,
					YScale = btnFrame.Position.Y.Scale, YOffset = btnFrame.Position.Y.Offset
				}
			end
			dragInput = nil
			dragStart = nil
			startPos = nil
			hasMoved = false
		end
	end)

	return panel
end

function createTpBatFloatingButton()
	local SILVER = Color3.fromRGB(180, 180, 190)
	local panel = Instance.new("ScreenGui")
	panel.Name = "TpBatButton"
	panel.ResetOnSpawn = false
	panel.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	panel.DisplayOrder = 21
	pcall(function()
		if syn and syn.protect_gui then syn.protect_gui(panel) end
	end)
	if not pcall(function() panel.Parent = game:GetService("CoreGui") end) then
		panel.Parent = LP:WaitForChild("PlayerGui")
	end

	local btnFrame = Instance.new("Frame", panel)
	btnFrame.Size = UDim2.new(0, 60, 0, 60)
	btnFrame.Name = "Frame"
	btnFrame.Active = true
	if tpBatFloatingPos then
		btnFrame.Position = UDim2.new(tpBatFloatingPos.XScale or 0.5, tpBatFloatingPos.XOffset or 20, tpBatFloatingPos.YScale or 0, tpBatFloatingPos.YOffset or 10)
	else
		btnFrame.Position = UDim2.new(0.5, 20, 0, 10)
	end
	btnFrame.BackgroundColor3 = _G.AceAntiDesyncAimbotOn and SILVER or Color3.fromRGB(0,0,0)
	btnFrame.BackgroundTransparency = 0
	btnFrame.BorderSizePixel = 0
	btnFrame.ZIndex = 20
	Instance.new("UICorner", btnFrame).CornerRadius = UDim.new(0, 18)

	local label = Instance.new("TextLabel", btnFrame)
	label.Size = UDim2.new(1, 0, 1, 0)
	label.BackgroundTransparency = 1
	label.Text = "ANTI\nDESYNC"
	label.TextColor3 = _G.AceAntiDesyncAimbotOn and Color3.fromRGB(0,0,0) or SILVER
	label.Font = Enum.Font.GothamBold
	label.TextSize = 10
	label.TextWrapped = true
	label.ZIndex = 21
	label.Active = false

	local function setActive(state)
		if state then
			btnFrame.BackgroundColor3 = SILVER
			label.TextColor3 = Color3.fromRGB(0,0,0)
		else
			btnFrame.BackgroundColor3 = Color3.fromRGB(0,0,0)
			label.TextColor3 = SILVER
		end
	end

	local dragInput = nil
	local dragStart = nil
	local startPos = nil
	local hasMoved = false

	btnFrame.InputBegan:Connect(function(inp)
		if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
			dragInput = inp
			dragStart = inp.Position
			startPos = btnFrame.Position
			hasMoved = false
		end
	end)

	btnFrame.InputChanged:Connect(function(inp)
		if dragInput and inp == dragInput then
			if inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch then
				local delta = inp.Position - dragStart
				if delta.Magnitude > 5 then hasMoved = true end
				if hasMoved and not uiLocked then
					btnFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
				end
			end
		end
	end)

	btnFrame.InputEnded:Connect(function(inp)
		if dragInput and inp == dragInput then
			if not hasMoved then
				toggleAntiDesyncAimbot()
				setActive(_G.AceAntiDesyncAimbotOn)
			elseif not uiLocked and hasMoved then
				tpBatFloatingPos = {
					XScale = btnFrame.Position.X.Scale, XOffset = btnFrame.Position.X.Offset,
					YScale = btnFrame.Position.Y.Scale, YOffset = btnFrame.Position.Y.Offset
				}
			end
			dragInput = nil
			dragStart = nil
			startPos = nil
			hasMoved = false
		end
	end)

	tpBatFloatingButton = panel
	return panel
end

function createBatV2FloatingButton()
	local SILVER = Color3.fromRGB(180, 180, 190)
	local panel = Instance.new("ScreenGui")
	panel.Name = "BatV2Button"
	panel.ResetOnSpawn = false
	panel.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	panel.DisplayOrder = 22
	pcall(function()
		if syn and syn.protect_gui then syn.protect_gui(panel) end
	end)
	if not pcall(function() panel.Parent = game:GetService("CoreGui") end) then
		panel.Parent = LP:WaitForChild("PlayerGui")
	end

	local btnFrame = Instance.new("Frame", panel)
	btnFrame.Size = UDim2.new(0, 60, 0, 60)
	btnFrame.Name = "Frame"
	btnFrame.Active = true
	if batV2FloatingPos then
		btnFrame.Position = UDim2.new(batV2FloatingPos.XScale or 0.5, batV2FloatingPos.XOffset or -50, batV2FloatingPos.YScale or 0, batV2FloatingPos.YOffset or 10)
	else
		btnFrame.Position = UDim2.new(0.5, -50, 0, 10)
	end
	btnFrame.BackgroundColor3 = autoBatV2Enabled and SILVER or Color3.fromRGB(0,0,0)
	btnFrame.BackgroundTransparency = 0
	btnFrame.BorderSizePixel = 0
	btnFrame.ZIndex = 20
	Instance.new("UICorner", btnFrame).CornerRadius = UDim.new(0, 18)

	local label = Instance.new("TextLabel", btnFrame)
	label.Size = UDim2.new(1, 0, 1, 0)
	label.BackgroundTransparency = 1
	label.Text = "BAT\nV2"
	label.TextColor3 = autoBatV2Enabled and Color3.fromRGB(0,0,0) or SILVER
	label.Font = Enum.Font.GothamBold
	label.TextSize = 11
	label.TextWrapped = true
	label.ZIndex = 21
	label.Active = false

	local function setActive(state)
		if state then
			btnFrame.BackgroundColor3 = SILVER
			label.TextColor3 = Color3.fromRGB(0,0,0)
		else
			btnFrame.BackgroundColor3 = Color3.fromRGB(0,0,0)
			label.TextColor3 = SILVER
		end
	end

	local dragInput = nil
	local dragStart = nil
	local startPos = nil
	local hasMoved = false

	btnFrame.InputBegan:Connect(function(inp)
		if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
			dragInput = inp
			dragStart = inp.Position
			startPos = btnFrame.Position
			hasMoved = false
		end
	end)

	btnFrame.InputChanged:Connect(function(inp)
		if dragInput and inp == dragInput then
			if inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch then
				local delta = inp.Position - dragStart
				if delta.Magnitude > 5 then hasMoved = true end
				if hasMoved and not uiLocked then
					btnFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
				end
			end
		end
	end)

	btnFrame.InputEnded:Connect(function(inp)
		if dragInput and inp == dragInput then
			if not hasMoved then
				setActive(not autoBatV2Enabled)
				toggleBatV2()
			elseif not uiLocked and hasMoved then
				batV2FloatingPos = {
					XScale = btnFrame.Position.X.Scale, XOffset = btnFrame.Position.X.Offset,
					YScale = btnFrame.Position.Y.Scale, YOffset = btnFrame.Position.Y.Offset
				}
			end
			dragInput = nil
			dragStart = nil
			startPos = nil
			hasMoved = false
		end
	end)

	batV2FloatingButton = panel
	return panel
end
