local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local root = character:WaitForChild("HumanoidRootPart")

-- ========= CONFIG =========
local BALL_NAME = "Ball"

local hitboxSize = Vector3.new(8,8,4)
local offset = CFrame.new(0,0,-3)

local assistRange = 35
local predictionTime = 0.15

-- MERGULHO
local diveDistance = 8
local diveCooldown = 0.9
local diveThresholdX = 3
local diveThresholdY = 5

-- 🔴 TROQUE OS IDS DAS ANIMAÇÕES
local LEFT_ANIM  = "rbxassetid://1111111111"
local RIGHT_ANIM = "rbxassetid://2222222222"
local UP_ANIM    = "rbxassetid://3333333333"

-- ========= ESTADOS =========
local goalieOn = false
local assistOn = false
local autoDiveOn = false
local canDive = true

-- ========= ANIMAÇÕES =========
local animator = humanoid:FindFirstChildOfClass("Animator") or Instance.new("Animator", humanoid)

local function loadAnim(id)
	local a = Instance.new("Animation")
	a.AnimationId = id
	local t = animator:LoadAnimation(a)
	t.Priority = Enum.AnimationPriority.Action
	return t
end

local animLeft  = loadAnim(LEFT_ANIM)
local animRight = loadAnim(RIGHT_ANIM)
local animUp    = loadAnim(UP_ANIM)

-- ========= GUI (PAINEL) =========
local gui = Instance.new("ScreenGui", player.PlayerGui)
gui.IgnoreGuiInset = true

-- Botão flutuante
local openBtn =
