-- ============================================================
-- KILL AURA SERVER SCRIPT
-- Place in: ServerScriptService
-- ============================================================
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

local function getOrMake(name)
	local e = ReplicatedStorage:FindFirstChild(name)
	if not e then e = Instance.new("RemoteEvent"); e.Name = name; e.Parent = ReplicatedStorage end
	return e
end

local auraEvent = getOrMake("AuraToggle")
local AURA_RADIUS = 200
local AURA_DAMAGE = 25
local AURA_INTERVAL = 1
local auraData = {}

local function getHRP(char) return char and char:FindFirstChild("HumanoidRootPart") end

local function damageAndKill(hum)
	if not hum or hum.Health <= 0 then return end
	hum:TakeDamage(AURA_DAMAGE)
	task.delay(0.12, function()
		if hum and hum.Parent and hum.Health > 0 then hum.Health = 0 end
	end)
end

local function findTargets(originPos, excludeChar)
	local found = {}
	for _, obj in ipairs(workspace:GetDescendants()) do
		if obj:IsA("Humanoid") and obj.Health > 0 then
			local p = obj.Parent
			if p and p ~= excludeChar then
				local hrp = getHRP(p)
				if hrp and (hrp.Position - originPos).Magnitude <= AURA_RADIUS then
					table.insert(found, {hum=obj, char=p})
				end
			end
		end
	end
	return found
end

auraEvent.OnServerEvent:Connect(function(player, isActive)
	if not auraData[player] then auraData[player] = {active=false, cooldowns={}} end
	auraData[player].active = isActive
end)

Players.PlayerRemoving:Connect(function(p) auraData[p] = nil end)

local auraClock = 0
RunService.Heartbeat:Connect(function(dt)
	auraClock += dt
	if auraClock < 0.5 then return end
	auraClock = 0
	local now = tick()
	for player, data in pairs(auraData) do
		if not data.active then continue end
		local char = player.Character; if not char then continue end
		local hrp = getHRP(char); if not hrp then continue end
		for _, t in ipairs(findTargets(hrp.Position, char)) do
			local last = data.cooldowns[t.char]
			if not last or (now - last) >= AURA_INTERVAL then
				data.cooldowns[t.char] = now
				damageAndKill(t.hum)
			end
		end
		for c in pairs(data.cooldowns) do
			if not c.Parent then data.cooldowns[c] = nil end
		end
	end
end)

print("[KillAura] Server ready")
