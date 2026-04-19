local gs = game
local p = gs:GetService("Players")
local rs = gs:GetService("RunService")
local cam = workspace.CurrentCamera
local lp = p.LocalPlayer

cam.FieldOfView = 120

local Orion = loadstring(gs:HttpGet('https://raw.githubusercontent.com/jensonhirst/Orion/main/source'))()

-- 設定
local firstPerson = false
local tracersEnabled = false
local autoAimEnabled = false
local silentAimEnabled = false
local infiniteJump = false
local antiKickEnabled = false
local walkSpeed = 16
local tracerColor = Color3.fromRGB(255, 60, 60)
local tracerThickness = 2
local expanderSize = 12

local tracerLines = {}

-- Sound
local sound = Instance.new("Sound")
sound.SoundId = "rbxassetid://9043887091"
sound.Volume = 0.9
sound.Parent = workspace
sound:Play()
sound.Ended:Connect(function() sound:Destroy() end)

-- UI
local Window = Orion:MakeWindow({
	Name = "tonuHUB β - モバイル版",
	HidePremium = false,
	SaveConfig = true,
	ConfigFolder = "tonuHUB_Mobile",
	IntroEnabled = true,
	IntroText = "tonuHUB β"
})

local Main = Window:MakeTab({Name = "メイン", Icon = "rbxassetid://4483345998", PremiumOnly = false})

Main:AddButton({Name = "三人称 ↔ 一人称 切り替え", Callback = function()
	firstPerson = not firstPerson
	if firstPerson then
		lp.CameraMode = Enum.CameraMode.LockFirstPerson
	else
		lp.CameraMode = Enum.CameraMode.Classic
		lp.CameraMinZoomDistance = 0.5
		lp.CameraMaxZoomDistance = 400
	end
end})

Main:AddToggle({Name = "線ESP (Tracers)", Default = false, Callback = function(v) tracersEnabled = v end})
Main:AddToggle({Name = "強化オートエイム", Default = false, Callback = function(v) autoAimEnabled = v end})
Main:AddToggle({Name = "Silent Aim", Default = false, Callback = function(v) silentAimEnabled = v end})
Main:AddToggle({Name = "無限ジャンプ", Default = false, Callback = function(v) infiniteJump = v end})

Main:AddSlider({Name = "WalkSpeed", Min = 16, Max = 100, Default = 16, Increment = 1, Callback = function(v) walkSpeed = v end})
Main:AddTextbox({Name = "WalkSpeed 手動入力", Default = "16", TextDisappear = false, Callback = function(v)
	local num = tonumber(v) if num then walkSpeed = num end
end})

local Esp = Window:MakeTab({Name = "ESP設定", Icon = "rbxassetid://6031094678", PremiumOnly = false})

Esp:AddDropdown({Name = "線ESPの色を選ぶ", Default = "赤", Options = {"赤","青","緑","黄色","紫","白","ピンク"}, Callback = function(val)
	if val == "赤" then tracerColor = Color3.fromRGB(255,60,60)
	elseif val == "青" then tracerColor = Color3.fromRGB(0,170,255)
	elseif val == "緑" then tracerColor = Color3.fromRGB(0,255,100)
	elseif val == "黄色" then tracerColor = Color3.fromRGB(255,255,0)
	elseif val == "紫" then tracerColor = Color3.fromRGB(180,0,255)
	elseif val == "白" then tracerColor = Color3.fromRGB(255,255,255)
	elseif val == "ピンク" then tracerColor = Color3.fromRGB(255,100,200) end
end})

-- 線の太さ（ここを改善）
Esp:AddTextbox({
	Name = "線の太さ (1〜10)",
	Default = "2",
	TextDisappear = false,
	Callback = function(v)
		local num = tonumber(v)
		if num then
			tracerThickness = math.clamp(num, 1, 10)
			Orion:MakeNotification({Name = "太さ変更", Content = "線の太さを " .. tracerThickness .. " にしました", Time = 3})
		end
	end
})

Esp:AddTextbox({
	Name = "Silent Aim サイズ (5〜100)",
	Default = "12",
	TextDisappear = false,
	Callback = function(v)
		local num = tonumber(v)
		if num then
			expanderSize = math.clamp(num, 5, 100)
			Orion:MakeNotification({Name = "サイズ変更", Content = "Silent Aimサイズを " .. expanderSize .. " にしました", Time = 3})
		end
	end
})

local Grab = Window:MakeTab({Name = "グラブ", Icon = "rbxassetid://6031094678", PremiumOnly = false})

Grab:AddToggle({
	Name = "アンチキック (Anti Kick)",
	Default = false,
	Callback = function(v)
		antiKickEnabled = v
		if v then
			lp.Kick = function() end
			hookmetamethod(game, "__namecall", function(self, ...)
				local method = getnamecallmethod()
				if method == "Kick" or method == "kick" then return end
				return self[method](self, ...)
			end)
			Orion:MakeNotification({Name = "アンチキック", Content = "有効になりました", Time = 4})
		end
	end
})

-- ==================== 機能 ====================

gs:GetService("UserInputService").JumpRequest:Connect(function()
	if infiniteJump and lp.Character and lp.Character:FindFirstChild("Humanoid") then
		lp.Character.Humanoid:ChangeState("Jumping")
	end
end)

rs.RenderStepped:Connect(function()
	if lp.Character and lp.Character:FindFirstChild("Humanoid") then
		lp.Character.Humanoid.WalkSpeed = walkSpeed
	end
end)

-- Tracers（太さがちゃんと反映されるように修正）
local function createTracer()
	local line = Drawing.new("Line")
	line.Thickness = tracerThickness
	line.Color = tracerColor
	line.Transparency = 0.85
	line.Visible = false
	return line
end

rs.RenderStepped:Connect(function()
	if not tracersEnabled then
		for _, line in pairs(tracerLines) do
			if line then line.Visible = false end
		end
		return
	end

	for _, plr in ipairs(p:GetPlayers()) do
		if plr ~= lp and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
			local root = plr.Character.HumanoidRootPart
			local pos, onScreen = cam:WorldToViewportPoint(root.Position + Vector3.new(0, 2, 0))
			
			if not tracerLines[plr] then
				tracerLines[plr] = createTracer()
			end
			
			local line = tracerLines[plr]
			
			-- ここで毎フレーム太さと色を更新（これが重要！）
			line.Thickness = tracerThickness
			line.Color = tracerColor
			
			if onScreen and pos.Z > 0 then
				line.From = Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
				line.To = Vector2.new(pos.X, pos.Y)
				line.Visible = true
			else
				line.Visible = false
			end
		end
	end
end)

-- Silent Aim（検知されにくく調整済み）
local lastUpdate = 0
rs.RenderStepped:Connect(function()
	if not silentAimEnabled then return end
	if tick() - lastUpdate < 0.1 then return end
	lastUpdate = tick()

	for _, plr in ipairs(p:GetPlayers()) do
		if plr ~= lp and plr.Character then
			local root = plr.Character:FindFirstChild("HumanoidRootPart")
			if root then
				local distance = (root.Position - (lp.Character and lp.Character.HumanoidRootPart.Position or Vector3.new())).Magnitude
				if distance > 80 then continue end

				local randomSize = expanderSize + math.random(-3, 3)
				randomSize = math.clamp(randomSize, 5, 100)

				root.Size = Vector3.new(randomSize, randomSize, randomSize)
				root.Transparency = 0.85
				root.CanCollide = false
				root.Material = (math.random(1,3) == 1) and Enum.Material.Plastic or Enum.Material.Neon
				root.Color = Color3.fromRGB(255, 50, 50)
			end
		end
	end
end)

Orion:MakeNotification({
	Name = "tonuHUB β",
	Content = "線の太さが反映されるように修正しました！\n太さを変えて確認してね",
	Time = 6
})

print("tonuHUB β - Tracer Thickness Fixed")
