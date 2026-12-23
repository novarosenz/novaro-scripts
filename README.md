local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local RS = game:GetService("ReplicatedStorage")
local plr = Players.LocalPlayer
local mouse = plr:GetMouse()

-- ==================== PENGATURAN ====================
-- Semua nilai di bawah ini datang dari kamu (build game yang kamu pakai), kecuali yang ditandai "uncalibrated".
local HOME_POS = Vector3.new(0, 0, 0)
local CHEST_POS = Vector3.new(-7, 19, 1081)
local VOID_POS = Vector3.new(99999, 1e9, 99999)
local JAIL_POS = Vector3.new(65, 4, 48)
local SLAP_RETURN_DELAY = 1
local SHOES_RETURN_DELAY = 1
local VOID_RETURN_DELAY = 2
local JAIL_RETURN_DELAY = 2
local JAIL_MARGIN = 0
local STEP_DELAY = 0.4

-- uncalibrated: belum ditest di build kamu
local GRAB_WAIT_TIMEOUT = 5          -- detik maksimal nunggu HoldingPlayer sebelum Send To Jail menyerah
local AURA_TICK = 0.25               -- detik antar pemeriksaan aura
local AURA_TARGET_COOLDOWN = 8       -- detik sebelum target yang sama boleh jadi sasaran aura lagi
local COUNTER_RESPAWN_DELAY = 1      -- jeda setelah respawn sebelum counter grab mulai (lebih lama dari delay Anti Grab 0.4 + 0.1)
local COUNTER_GRAB_TIMEOUT = 15      -- detik maksimal counter grab mencoba
local COUNTER_EXPIRY = 30            -- target counter dibuang kalau respawn lebih lama dari ini
local COUNTER_FALLBACK_NEAREST = true  -- kalau nilai GrabbedBy tidak bisa dikenali, pakai player terdekat
local COUNTER_NEAREST_RADIUS = 25    -- studs, untuk fallback di atas

-- ==================== STATE ====================
local antiGrabOn = false
local antiJailOn = false
local highlightOn = false
local voidBusy = false
local jailBusy = false
local savedCFrame = nil
local checkpointCFrame = nil
local resetting = false
local adornments = {}
local jailParts = {}
local jailCanTouch = {}
local jailLoop = nil
local jailAddedConn = nil
local jailDebounce = false
local walkSpeed = 16
local jumpPower = 50
local grabLoop = nil
local currentSearch = ""

local counterGrabOn = false
local counterTarget = nil
local counterTargetTime = 0

local clickToolOn = false
local clickTool = nil
local clickMode = "Send To Void"
local CLICK_TOOL_NAME = "Click Send"

local auraState = { hug = false, jail = false, void = false }
local auraRange = 15 -- studs, uncalibrated; slider di tab Combat
local auraCooldown = setmetatable({}, { __mode = "k" })

local GrabRemote = RS:WaitForChild("Events"):WaitForChild("GrabPlayer")
local ThrowRemote = RS:WaitForChild("Events"):WaitForChild("ThrowPlayer")

-- ==================== RAYFIELD ====================
local Rayfield = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()

-- Tanpa popup Rayfield (menutupi tombol lompat di HP). Semua pesan hanya dicetak ke console.
local function notify(title, content)
  print("[novaro hub] " .. tostring(title) .. ": " .. tostring(content))
end

-- ==================== HELPER ====================
local function teleportTo(pos)
  local char = plr.Character
  local root = char and char:FindFirstChild("HumanoidRootPart")
  if not root then return false end
  root.CFrame = CFrame.new(pos)
  root.AssemblyLinearVelocity = Vector3.zero
  root.AssemblyAngularVelocity = Vector3.zero
  return true
end

local function teleportToCFrame(cf)
  local char = plr.Character
  local root = char and char:FindFirstChild("HumanoidRootPart")
  if not root then return false end
  root.CFrame = cf
  root.AssemblyLinearVelocity = Vector3.zero
  root.AssemblyAngularVelocity = Vector3.zero
  return true
end

-- ==================== HIGHLIGHT ====================
local WARNA = {
  [0] = Color3.fromRGB(0, 255, 0),
  [5] = Color3.fromRGB(0, 120, 255),
}

local function warnai(part)
  local warna = WARNA[part.CollisionGroupId]
  if not warna then return end
  local box = Instance.new("BoxHandleAdornment")
  box.Name = "PrimHighlight"
  box.Adornee = part
  box.Size = part.Size
  box.Color3 = warna
  box.Transparency = 0.5
  box.AlwaysOnTop = true
  box.ZIndex = 1
  box.Parent = part
  table.insert(adornments, box)
end

local function enableHighlight()
  local tiles = workspace:FindFirstChild("Tiles")
  if not tiles then return false end
  for _, obj in ipairs(tiles:GetDescendants()) do
    if obj.Name == "Prim" then
      if obj:IsA("BasePart") then
        warnai(obj)
      else
        for _, child in ipairs(obj:GetDescendants()) do
          if child:IsA("BasePart") then warnai(child) end
        end
      end
    end
  end
  return true
end

local function disableHighlight()
  for _, box in ipairs(adornments) do box:Destroy() end
  table.clear(adornments)
end

-- ==================== COUNTER GRAB: IDENTIFIKASI GRABBER ====================
-- Tipe nilai atribut "GrabbedBy" belum diketahui (nama, UserId, Player, atau Model).
-- Fungsi ini mencoba semuanya; kalau gagal, kembalikan nil.
local function resolveGrabber(value)
  local kind = typeof(value)
  local found = nil

  if kind == "Instance" then
    if value:IsA("Player") then
      found = value
    else
      found = Players:GetPlayerFromCharacter(value)
    end
  elseif kind == "number" then
    found = Players:GetPlayerByUserId(value)
  elseif kind == "string" then
    local asId = tonumber(value)
    if asId then found = Players:GetPlayerByUserId(asId) end
    if not found then
      local lower = value:lower()
      for _, p in ipairs(Players:GetPlayers()) do
        if p.Name:lower() == lower or p.DisplayName:lower() == lower then
          found = p
          break
        end
      end
    end
  end

  if found == plr then return nil end
  return found
end

local function nearestPlayer(position, radius)
  local best, bestDist = nil, radius
  for _, p in ipairs(Players:GetPlayers()) do
    if p ~= plr then
      local root = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
      if root then
        local d = (root.Position - position).Magnitude
        if d <= bestDist then
          best, bestDist = p, d
        end
      end
    end
  end
  return best
end

local function captureGrabber(char)
  if not counterGrabOn then return end
  local value = char:GetAttribute("GrabbedBy")
  if not value then return end

  local grabber = resolveGrabber(value)
  if not grabber and COUNTER_FALLBACK_NEAREST then
    local root = char:FindFirstChild("HumanoidRootPart")
    if root then grabber = nearestPlayer(root.Position, COUNTER_NEAREST_RADIUS) end
  end

  if grabber then
    counterTarget = grabber
    counterTargetTime = os.clock()
    notify("Counter Grab", "Target dicatat: " .. grabber.Name)
  else
    notify("Counter Grab", "Grabber tidak dikenali (GrabbedBy = " .. tostring(value) .. " / " .. typeof(value) .. ")")
  end
end

-- ==================== ANTI GRAB ====================
local function forceReset()
  if not antiGrabOn then return end
  local char = plr.Character
  if not char or resetting then return end
  local hum = char:FindFirstChildOfClass("Humanoid")
  if not hum then return end

  resetting = true
  local root = char:FindFirstChild("HumanoidRootPart")
  if root then
    local look = root.CFrame.LookVector
    local flat = Vector3.new(look.X, 0, look.Z)
    if flat.Magnitude > 0.01 then
      savedCFrame = CFrame.lookAt(root.Position, root.Position + flat)
    else
      savedCFrame = CFrame.new(root.Position)
    end
  end

  pcall(function() hum.Health = 0 end)
end

local function watch(char)
  char:GetAttributeChangedSignal("GrabbedBy"):Connect(function()
    if char:GetAttribute("GrabbedBy") then
      captureGrabber(char) -- harus sebelum forceReset, supaya target tercatat sebelum mati
      forceReset()
    end
  end)
  if char:GetAttribute("GrabbedBy") then
    captureGrabber(char)
    forceReset()
  end
end

if plr.Character then watch(plr.Character) end

plr.CharacterAdded:Connect(function(char)
  task.wait(0.4)
  resetting = false
  if savedCFrame then
    local root = char:WaitForChild("HumanoidRootPart", 5)
    local hum = char:WaitForChild("Humanoid", 5)
    if root and hum then
      root.CFrame = savedCFrame + Vector3.new(0, 3, 0)
      root.AssemblyLinearVelocity = Vector3.zero
      root.AssemblyAngularVelocity = Vector3.zero
      task.wait(0.1)
      pcall(function() hum.PlatformStand = false end)
    end
    savedCFrame = nil
  end
  watch(char)
end)

-- ==================== ANTI JAIL ====================
local function addJailPart(part)
  if jailCanTouch[part] ~= nil then return end
  jailCanTouch[part] = part.CanTouch
  table.insert(jailParts, part)
  pcall(function() part.CanTouch = false end)
end

local function collectJailParts(target)
  if target:IsA("BasePart") then addJailPart(target) end
  for _, d in ipairs(target:GetDescendants()) do
    if d:IsA("BasePart") then addJailPart(d) end
  end
end

local function getJailTargets()
  local targets = {}
  local gameFolder = workspace:FindFirstChild("Game")
  local stuff = gameFolder and gameFolder:FindFirstChild("stuff")
  if stuff then
    local children = stuff:GetChildren()
    for _, index in ipairs({78, 68}) do
      local obj = children[index]
      if obj then table.insert(targets, obj) end
    end
  end
  for _, d in ipairs(workspace:GetDescendants()) do
    if d.Name:lower() == "injail" then table.insert(targets, d) end
  end
  return targets
end

local function enableAntiJail()
  table.clear(jailParts)
  table.clear(jailCanTouch)
  local targets = getJailTargets()
  for _, target in ipairs(targets) do collectJailParts(target) end
  if #jailParts == 0 then return false end

  jailAddedConn = workspace.DescendantAdded:Connect(function(d)
    if d.Name:lower() == "injail" then
      task.wait()
      collectJailParts(d)
    end
  end)

  jailLoop = RunService.Heartbeat:Connect(function()
    if jailDebounce or voidBusy or jailBusy then return end
    local char = plr.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    for _, part in ipairs(jailParts) do
      if part.Parent then
        local rel = part.CFrame:PointToObjectSpace(root.Position)
        local half = part.Size / 2 + Vector3.new(JAIL_MARGIN, JAIL_MARGIN, JAIL_MARGIN)
        if math.abs(rel.X) <= half.X and math.abs(rel.Y) <= half.Y and math.abs(rel.Z) <= half.Z then
          jailDebounce = true
          teleportTo(HOME_POS)
          task.delay(0.5, function() jailDebounce = false end)
          break
        end
      end
    end
  end)
  return true
end

local function disableAntiJail()
  if jailLoop then jailLoop:Disconnect() jailLoop = nil end
  if jailAddedConn then jailAddedConn:Disconnect() jailAddedConn = nil end
  for part, original in pairs(jailCanTouch) do
    if part.Parent then pcall(function() part.CanTouch = original end) end
  end
  table.clear(jailCanTouch)
  table.clear(jailParts)
end

-- ==================== GET VOID SLAP / SPEEDY SHOES ====================
local function getVoidSlap()
  local ok, target = pcall(function()
    return workspace.Game.AfterSpeedyShoeUnlock["Void Slap"]:GetChildren()[5]
  end)
  if not ok or not target then return false end
  local pos = target:GetPivot().Position
  if not teleportTo(pos + Vector3.new(0, 3, 0)) then return false end
  task.delay(SLAP_RETURN_DELAY, function() teleportTo(HOME_POS) end)
  return true
end

local function getSpeedyShoes()
  local ok, target = pcall(function()
    return workspace.Game.SquidSlapGiver.Holder.BillboardPart
  end)
  if not ok or not target then return false end
  local pos = target:GetPivot().Position
  if not teleportTo(pos + Vector3.new(0, 3, 0)) then return false end
  task.delay(SHOES_RETURN_DELAY, function() teleportTo(HOME_POS) end)
  return true
end

-- ==================== SPEED & JUMP ====================
local function applyMovement()
  local char = plr.Character
  local hum = char and char:FindFirstChildOfClass("Humanoid")
  if not hum then return end
  hum.WalkSpeed = walkSpeed
  hum.UseJumpPower = true
  hum.JumpPower = jumpPower
end

plr.CharacterAdded:Connect(function(char)
  char:WaitForChild("Humanoid", 5)
  task.wait(0.5)
  applyMovement()
end)

local function resetNow()
  local char = plr.Character
  local hum = char and char:FindFirstChildOfClass("Humanoid")
  if hum and hum.Health > 0 then
    hum.Health = 0
    return true
  end
  return false
end

-- ==================== GRAB ====================
local function canGrab(targetChar)
  if not targetChar then return false, "No Char" end
  if targetChar:FindFirstChildOfClass("ForceField") then return false, "ForceField" end
  -- GrabbedBy dihapus sesuai permintaan
  if targetChar:GetAttribute("GrabLocked") then return false, "GrabLocked" end
  if targetChar:GetAttribute("HoldingPlayer") then return false, "Holding" end
  local hum = targetChar:FindFirstChildOfClass("Humanoid")
  if not hum or hum.Health <= 0 then return false, "Dead" end
  return true
end

local function stopGrabLoop()
  if grabLoop then
    grabLoop:Disconnect()
    grabLoop = nil
  end
end

-- timeout (detik) opsional: nil = loop jalan sampai berhasil, seperti sebelumnya.
local function doGrab(targetPlayer, timeout)
  stopGrabLoop()

  local targetChar = targetPlayer.Character
  local ok, reason = canGrab(targetChar)
  if not ok then
    notify("Grab", targetPlayer.Name .. " → " .. reason)
    return false
  end

  local myChar = plr.Character
  local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
  if not myRoot then
    notify("Grab", "No Root")
    return false
  end

  checkpointCFrame = myRoot.CFrame

  notify("Grab", "Sedang grab → " .. targetPlayer.Name .. " (@" .. targetPlayer.DisplayName .. ")")

  local deadline = timeout and (os.clock() + timeout) or nil

  grabLoop = RunService.Heartbeat:Connect(function()
    local char = plr.Character
    if not char then return end

    if char:GetAttribute("HoldingPlayer") then
      stopGrabLoop()
      notify("Grab", "Berhasil grab " .. targetPlayer.Name .. " (@" .. targetPlayer.DisplayName .. ")")
      return
    end

    if deadline and os.clock() > deadline then
      stopGrabLoop()
      notify("Grab", "Timeout grab " .. targetPlayer.Name)
      return
    end

    if not targetPlayer.Parent then
      stopGrabLoop()
      notify("Grab", targetPlayer.Name .. " sudah keluar")
      return
    end

    local tChar = targetPlayer.Character
    local tRoot = tChar and tChar:FindFirstChild("HumanoidRootPart")
    local root = char:FindFirstChild("HumanoidRootPart")
    if not tRoot or not root then return end

    local offset = tRoot.CFrame.LookVector * -2.5
    root.CFrame = CFrame.new(tRoot.Position + offset + Vector3.new(0, 1, 0))

    pcall(function()
      GrabRemote:FireServer(tChar)
    end)
  end)

  return true
end

-- Mulai grab lalu tunggu sampai HoldingPlayer benar-benar terisi (atau timeout). true = sudah memegang.
local function grabAndWait(targetPlayer, timeout)
  if not doGrab(targetPlayer, timeout) then return false end
  local deadline = os.clock() + timeout
  while os.clock() < deadline do
    local char = plr.Character
    if char and char:GetAttribute("HoldingPlayer") then return true end
    if not grabLoop then break end
    task.wait(0.05)
  end
  local char = plr.Character
  local holding = char and char:GetAttribute("HoldingPlayer")
  stopGrabLoop()
  return holding ~= nil and holding ~= false
end

-- ==================== COUNTER GRAB: EKSEKUSI SETELAH RESPAWN ====================
local function startCounterGrab(target)
  task.spawn(function()
    local deadline = os.clock() + COUNTER_GRAB_TIMEOUT
    while counterGrabOn and target.Parent and os.clock() < deadline do
      local grabbable = canGrab(target.Character)
      if grabbable then
        doGrab(target, math.max(deadline - os.clock(), 0.5))
        return
      end
      task.wait(0.25)
    end
    if counterGrabOn then
      notify("Counter Grab", "Gagal grab " .. target.Name .. " (timeout / target hilang)")
    end
  end)
end

plr.CharacterAdded:Connect(function(char)
  if not counterGrabOn or not counterTarget then return end
  local target = counterTarget
  local age = os.clock() - counterTargetTime
  counterTarget = nil
  if age > COUNTER_EXPIRY then return end

  char:WaitForChild("HumanoidRootPart", 5)
  task.wait(COUNTER_RESPAWN_DELAY)
  if not counterGrabOn or plr.Character ~= char or not target.Parent then return end

  notify("Counter Grab", "Balas grab → " .. target.Name)
  startCounterGrab(target)
end)

-- ==================== SEND TO VOID / JAIL ====================
local function sendToVoid(targetPlayer)
  if voidBusy then return false end
  if not targetPlayer then
    notify("Void", "Pilih player dulu")
    return false
  end

  local myChar = plr.Character
  local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
  if not myRoot then return false end

  voidBusy = true
  local originalCF = myRoot.CFrame

  task.spawn(function()
    local grabbed = doGrab(targetPlayer)
    if not grabbed then
      voidBusy = false
      return
    end
    task.wait(STEP_DELAY)

    teleportTo(VOID_POS)
    task.wait(STEP_DELAY)

    pcall(function()
      ThrowRemote:FireServer()
    end)
    task.wait(STEP_DELAY)

    teleportToCFrame(originalCF)
    voidBusy = false
    notify("Void", "Selesai kirim " .. targetPlayer.Name .. " ke Void")
  end)

  return true
end

local function sendToJail(targetPlayer)
  if jailBusy then return false end
  if not targetPlayer then
    notify("Jail", "Pilih player dulu")
    return false
  end

  local myChar = plr.Character
  local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
  if not myRoot then return false end

  jailBusy = true
  local originalCF = myRoot.CFrame

  task.spawn(function()
    local grabbed = doGrab(targetPlayer)
    if not grabbed then
      jailBusy = false
      return
    end
    task.wait(STEP_DELAY)

    teleportTo(JAIL_POS)
    task.wait(STEP_DELAY)

    pcall(function()
      ThrowRemote:FireServer()
    end)
    task.wait(STEP_DELAY)

    teleportToCFrame(originalCF)
    jailBusy = false
    notify("Jail", "Selesai kirim " .. targetPlayer.Name .. " ke Jail")
  end)

  return true
end

-- ==================== CLICK TOOL ====================
local MODE_ACTIONS = {
  ["Send To Void"] = sendToVoid,
  ["Send To Jail"] = sendToJail,
}
local CLICK_MODES = {"Send To Void", "Send To Jail"}

local function playerFromPart(part)
  local node = part
  while node and node ~= workspace do
    local p = Players:GetPlayerFromCharacter(node)
    if p then return p end
    node = node.Parent
  end
  return nil
end

local function buildClickTool()
  local tool = Instance.new("Tool")
  tool.Name = CLICK_TOOL_NAME
  tool.ToolTip = "Klik player untuk kirim"
  tool.RequiresHandle = false
  tool.CanBeDropped = false
  tool.Activated:Connect(function()
    local target = playerFromPart(mouse.Target)
    if not target or target == plr then
      notify("Click Tool", "Klik player lain")
      return
    end
    local action = MODE_ACTIONS[clickMode]
    if not action then
      notify("Click Tool", "Mode tidak dikenal: " .. tostring(clickMode))
      return
    end
    if not action(target) then
      notify("Click Tool", "Gagal atau sedang sibuk")
    end
  end)
  return tool
end

local function removeClickTool()
  if clickTool then
    clickTool:Destroy()
    clickTool = nil
  end
end

local function giveClickTool()
  local backpack = plr:WaitForChild("Backpack", 3)
  if not backpack then return false end
  removeClickTool()
  clickTool = buildClickTool()
  clickTool.Parent = backpack
  return true
end

plr.CharacterAdded:Connect(function()
  if not clickToolOn then return end
  task.wait(0.5)
  if not clickToolOn then return end
  if not giveClickTool() then notify("Click Tool", "Backpack tidak ketemu") end
end)

-- ==================== AURA (HUG / JAIL / VOID) ====================
-- Hug Aura : grab (remote langsung, tanpa teleport) pemain terdekat dalam jangkauan.
-- Jail Aura: jalankan Send To Jail untuk pemain terdekat dalam jangkauan.
-- Void Aura: jalankan Send To Void untuk pemain terdekat dalam jangkauan.
-- Hanya satu aura yang aktif sekaligus (menyalakan satu mematikan yang lain).
local function nearestAuraTarget(myRoot)
  local best, bestDist = nil, auraRange
  local now = os.clock()
  for _, p in ipairs(Players:GetPlayers()) do
    if p ~= plr and (auraCooldown[p] or 0) <= now then
      local char = p.Character
      local root = char and char:FindFirstChild("HumanoidRootPart")
      if root and canGrab(char) then
        local d = (root.Position - myRoot.Position).Magnitude
        if d <= bestDist then
          best, bestDist = p, d
        end
      end
    end
  end
  return best
end

task.spawn(function()
  while true do
    task.wait(AURA_TICK)
    if auraState.hug or auraState.jail or auraState.void then
      local char = plr.Character
      local hum = char and char:FindFirstChildOfClass("Humanoid")
      local myRoot = char and char:FindFirstChild("HumanoidRootPart")
      if myRoot and hum and hum.Health > 0 and not voidBusy and not jailBusy then
        local target = nearestAuraTarget(myRoot)
        if target then
          if auraState.jail then
            auraCooldown[target] = os.clock() + AURA_TARGET_COOLDOWN
            sendToJail(target)
          elseif auraState.void then
            auraCooldown[target] = os.clock() + AURA_TARGET_COOLDOWN
            sendToVoid(target)
          elseif auraState.hug then
            if not char:GetAttribute("HoldingPlayer") then
              pcall(function()
                GrabRemote:FireServer(target.Character)
              end)
            end
          end
        end
      end
    end
  end
end)

-- ==================== UI RAYFIELD ====================
local Window = Rayfield:CreateWindow({
  Name = "novaro hub",
  LoadingTitle = "novaro hub",
  LoadingSubtitle = "memuat...",
  ConfigurationSaving = { Enabled = false },
  KeySystem = false,
})

local MainTab = Window:CreateTab("Main", 4483362458)
local VisualTab = Window:CreateTab("Visual", 4483362458)
local PlayerTab = Window:CreateTab("Player", 4483362458)
local CombatTab = Window:CreateTab("Combat", 4483362458)
local TeleportTab = Window:CreateTab("Teleports", 4483362458)

-- ---------- MAIN ----------
MainTab:CreateSection("Proteksi")

MainTab:CreateToggle({
  Name = "Anti Grab",
  CurrentValue = false,
  Flag = "AntiGrab",
  Callback = function(value) antiGrabOn = value end,
})

local jailToggle
jailToggle = MainTab:CreateToggle({
  Name = "Anti Jail",
  CurrentValue = false,
  Flag = "AntiJail",
  Callback = function(value)
    if value then
      if antiJailOn then return end
      antiJailOn = enableAntiJail()
      if not antiJailOn then
        notify("Anti Jail", "Part penjara tidak ketemu.")
        jailToggle:Set(false)
      end
    else
      disableAntiJail()
      antiJailOn = false
    end
  end,
})

-- ---------- VISUAL ----------
VisualTab:CreateSection("Visual")

local highlightToggle
highlightToggle = VisualTab:CreateToggle({
  Name = "Highlight",
  CurrentValue = false,
  Flag = "Highlight",
  Callback = function(value)
    if value then
      if highlightOn then return end
      highlightOn = enableHighlight()
      if not highlightOn then
        notify("Highlight", "Folder Tiles tidak ketemu.")
        highlightToggle:Set(false)
      end
    else
      disableHighlight()
      highlightOn = false
    end
  end,
})

-- ---------- PLAYER ----------
PlayerTab:CreateSection("Karakter")

PlayerTab:CreateSlider({
  Name = "Walk Speed",
  Range = {16, 200},
  Increment = 1,
  Suffix = "speed",
  CurrentValue = 16,
  Flag = "WalkSpeed",
  Callback = function(value)
    walkSpeed = value
    applyMovement()
  end,
})

PlayerTab:CreateSlider({
  Name = "Jump Power",
  Range = {50, 300},
  Increment = 1,
  Suffix = "power",
  CurrentValue = 50,
  Flag = "JumpPower",
  Callback = function(value)
    jumpPower = value
    applyMovement()
  end,
})

PlayerTab:CreateButton({
  Name = "Reset Now",
  Callback = function()
    if not resetNow() then notify("Reset", "Gagal.") end
  end,
})

-- ---------- TELEPORTS ----------
TeleportTab:CreateSection("Teleport")

TeleportTab:CreateButton({
  Name = "Teleport to Spawn",
  Callback = function()
    local spawn = workspace:FindFirstChild("Game") and workspace.Game:FindFirstChild("SpawnLocation")
    if spawn then
      local pos = spawn:GetPivot().Position
      if not teleportTo(pos + Vector3.new(0, 3, 0)) then
        notify("Spawn", "Gagal teleport")
      end
    else
      notify("Spawn", "SpawnLocation tidak ketemu")
    end
  end,
})

TeleportTab:CreateButton({
  Name = "Get Void Slap",
  Callback = function()
    if not getVoidSlap() then notify("Void Slap", "Gagal.") end
  end,
})

TeleportTab:CreateButton({
  Name = "Get Speedy Shoes",
  Callback = function()
    if not getSpeedyShoes() then notify("Speedy Shoes", "Gagal.") end
  end,
})

TeleportTab:CreateButton({
  Name = "Chest Teleport",
  Callback = function()
    if not teleportTo(CHEST_POS) then notify("Chest", "Gagal.") end
  end,
})

-- ---------- COMBAT (GRAB) ----------
CombatTab:CreateSection("Pilih Player")

CombatTab:CreateInput({
  Name = "Search Username",
  PlaceholderText = "Ketik username / display name...",
  RemoveTextAfterFocusLost = false,
  Callback = function(text)
    currentSearch = tostring(text or ""):lower()
  end,
})

local playerNames = {}
local playerMap = {} -- username → Player

local function updatePlayerList()
  table.clear(playerNames)
  table.clear(playerMap)

  local filter = (currentSearch or ""):lower()

  for _, p in ipairs(Players:GetPlayers()) do
    if p ~= plr then
      local uname = p.Name
      local dname = p.DisplayName
      local unameLower = uname:lower()
      local dnameLower = dname:lower()

      if filter == "" or unameLower:find(filter, 1, true) or dnameLower:find(filter, 1, true) then
        local displayText = uname .. " | " .. dname
        table.insert(playerNames, displayText)
        playerMap[displayText] = p
        playerMap[uname] = p -- backup
      end
    end
  end

  -- Urutkan biar rapi
  table.sort(playerNames)
end

updatePlayerList()

local grabDropdown
grabDropdown = CombatTab:CreateDropdown({
  Name = "Pilih Player",
  Options = playerNames,
  CurrentOption = {playerNames[1] or "Tidak ada player"},
  MultipleOptions = false,
  Flag = "GrabTarget",
  Callback = function(option) end,
})

local function refreshDropdown()
  updatePlayerList()
  grabDropdown:Refresh(playerNames)

  if #playerNames > 0 then
    grabDropdown:Set({playerNames[1]})
    notify("Player List", #playerNames .. " player ditemukan")
  else
    notify("Player List", "Tidak ada player yang cocok")
  end
end

CombatTab:CreateButton({
  Name = "Refresh / Search Player List",
  Callback = function()
    refreshDropdown()
  end,
})

-- Auto refresh saat ada player join/leave
Players.PlayerAdded:Connect(function()
  task.wait(0.5)
  refreshDropdown()
end)
Players.PlayerRemoving:Connect(function()
  task.wait(0.3)
  refreshDropdown()
end)

local function getSelectedPlayer()
  local selected = grabDropdown.CurrentOption
  if type(selected) == "table" then
    selected = selected[1]
  end
  if not selected or selected == "" or selected == "Tidak ada player" then
    return nil
  end

  -- Coba langsung dari map
  local target = playerMap[selected]
  if target then return target end

  -- Fallback: ambil username sebelum " | "
  local username = selected:match("^(.-) |") or selected
  return Players:FindFirstChild(username)
end

CombatTab:CreateSection("Grab")

CombatTab:CreateButton({
  Name = "Grab Selected (Loop)",
  Callback = function()
    local target = getSelectedPlayer()
    if not target then
      notify("Grab", "Player tidak ketemu / belum dipilih")
      return
    end
    doGrab(target)
  end,
})

CombatTab:CreateButton({
  Name = "Stop Grab Loop",
  Callback = function()
    stopGrabLoop()
    notify("Grab", "Loop dihentikan")
  end,
})

CombatTab:CreateSection("Send Player")

CombatTab:CreateButton({
  Name = "Send To Void",
  Callback = function()
    local target = getSelectedPlayer()
    if not target then
      notify("Void", "Pilih player dulu")
      return
    end
    if not sendToVoid(target) then
      notify("Void", "Gagal atau sedang sibuk")
    end
  end,
})

CombatTab:CreateButton({
  Name = "Send To Jail",
  Callback = function()
    local target = getSelectedPlayer()
    if not target then
      notify("Jail", "Pilih player dulu")
      return
    end
    if not sendToJail(target) then
      notify("Jail", "Gagal atau sedang sibuk")
    end
  end,
})

CombatTab:CreateSection("Click Tool")

CombatTab:CreateDropdown({
  Name = "Click Tool Mode",
  Options = CLICK_MODES,
  CurrentOption = {clickMode},
  MultipleOptions = false,
  Flag = "ClickToolMode",
  Callback = function(option)
    local value = type(option) == "table" and option[1] or option
    if MODE_ACTIONS[value] then clickMode = value end
  end,
})

local clickToggle
clickToggle = CombatTab:CreateToggle({
  Name = "Click Tool",
  CurrentValue = false,
  Flag = "ClickTool",
  Callback = function(value)
    clickToolOn = value
    if value then
      if not giveClickTool() then
        clickToolOn = false
        notify("Click Tool", "Backpack tidak ketemu")
        clickToggle:Set(false)
      end
    else
      removeClickTool()
    end
  end,
})

CombatTab:CreateSection("Counter")

CombatTab:CreateToggle({
  Name = "Counter Grab (auto grab balik setelah respawn)",
  CurrentValue = false,
  Flag = "CounterGrab",
  Callback = function(value)
    counterGrabOn = value
    if not value then counterTarget = nil end
  end,
})

CombatTab:CreateSection("Aura")

CombatTab:CreateSlider({
  Name = "Aura Range",
  Range = {5, 60},
  Increment = 1,
  Suffix = "studs",
  CurrentValue = auraRange,
  Flag = "AuraRange",
  Callback = function(value)
    auraRange = value
  end,
})

local auraToggles = {}
local auraSwitching = false

local function makeAuraToggle(label, key, flag)
  auraToggles[key] = CombatTab:CreateToggle({
    Name = label,
    CurrentValue = false,
    Flag = flag,
    Callback = function(value)
      auraState[key] = value
      if value and not auraSwitching then
        auraSwitching = true
        for otherKey, toggle in pairs(auraToggles) do
          if otherKey ~= key and auraState[otherKey] then
            auraState[otherKey] = false
            toggle:Set(false)
          end
        end
        auraSwitching = false
      end
    end,
  })
end

makeAuraToggle("Hug Aura (auto grab di sekitar)", "hug", "HugAura")
makeAuraToggle("Jail Aura (auto jail di sekitar)", "jail", "JailAura")
makeAuraToggle("Void Aura (auto void di sekitar)", "void", "VoidAura")

print("novaro hub loaded | Click Tool + Counter Grab + Aura")
