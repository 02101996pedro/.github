local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local remotesFolder = ReplicatedStorage:WaitForChild("Remotes")
local unlockRemote = remotesFolder:WaitForChild("StyleUnlockRemote")

local STYLE_NAME = "SanguineArt"

local REQUIREMENTS = {
	Fragments = 5000,
	DemonicWisp = 20,
	VampireFang = 20,
}

local function ensureLeaderstats(player: Player)
	local leaderstats = player:FindFirstChild("leaderstats")
	if not leaderstats then
		leaderstats = Instance.new("Folder")
		leaderstats.Name = "leaderstats"
		leaderstats.Parent = player
	end

	local function ensureIntValue(name: string, defaultValue: number)
		local val = leaderstats:FindFirstChild(name)
		if not val then
			val = Instance.new("IntValue")
			val.Name = name
			val.Value = defaultValue
			val.Parent = leaderstats
		end
		return val :: IntValue
	end

	local fragments = ensureIntValue("Fragments", 0)
	local wisp = ensureIntValue("DemonicWisp", 0)
	local fang = ensureIntValue("VampireFang", 0)

	local unlocked = player:FindFirstChild("HasSanguineArt")
	if not unlocked then
		unlocked = Instance.new("BoolValue")
		unlocked.Name = "HasSanguineArt"
		unlocked.Value = false
		unlocked.Parent = player
	end

	return fragments, wisp, fang, unlocked :: BoolValue
end

local function hasAllRequirements(player: Player): boolean
	local leaderstats = player:FindFirstChild("leaderstats")
	if not leaderstats then
		return false
	end

	for statName, requiredAmount in pairs(REQUIREMENTS) do
		local stat = leaderstats:FindFirstChild(statName) :: IntValue?
		if not stat or stat.Value < requiredAmount then
			return false
		end
	end

	return true
end

Players.PlayerAdded:Connect(function(player: Player)
	ensureLeaderstats(player)
end)

unlockRemote.OnServerEvent:Connect(function(player: Player)
	local fragments, wisp, fang, unlocked = ensureLeaderstats(player)

	if unlocked.Value then
		unlockRemote:FireClient(player, "already_unlocked", STYLE_NAME)
		return
	end

	if not hasAllRequirements(player) then
		unlockRemote:FireClient(player, "missing_requirements", STYLE_NAME)
		return
	end

	-- خصم الموارد على السيرفر
	fragments.Value -= REQUIREMENTS.Fragments
	wisp.Value -= REQUIREMENTS.DemonicWisp
	fang.Value -= REQUIREMENTS.VampireFang
	unlocked.Value = true

	unlockRemote:FireClient(player, "unlocked", STYLE_NAME)
end)

