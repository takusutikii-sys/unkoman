  
-- ts file was generated at discord.gg/25ms  
  
local _Players = game:GetService('Players')  
local _Workspace = game:GetService('Workspace')  
local _RunService = game:GetService('RunService')  
local _ReplicatedStorage = game:GetService('ReplicatedStorage')  
local _Debris = game:GetService('Debris')  
  
game:GetService('HttpService')  
game:GetService('UserInputService')  
  
local _ReplicatedStorage2 = game:GetService('ReplicatedStorage')  
local _LocalPlayer = _Players.LocalPlayer  
local u8 = _LocalPlayer.Character or _LocalPlayer.CharacterAdded:Wait()  
local v9 = u8  
local u10 = u8.WaitForChild(v9, 'HumanoidRootPart')  
local v11 = u8  
local u12 = u8.WaitForChild(v11, 'Humanoid')  
  
_LocalPlayer.CharacterAdded:Connect(function(p13)  
    u8 = p13  
    u10 = p13:WaitForChild('HumanoidRootPart')  
    u12 = p13:WaitForChild('Humanoid')  
end)  
  
local v14 = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()  
local u15 = {  
    ['Kill Grab'] = false,  
    ['Sky Grab'] = false,  
    ['Spin Grab'] = false,  
    ['Teleport Up'] = false,  
    ['Teleport Down'] = false,  
    ['Chaos Grab'] = false,  
    ['Supersonic Grab'] = false,  
    ['Freeze Grab'] = false,  
    ['Noclip Grab'] = false,  
}  
local u16 = false  
local u17 = false  
local u18 = false  
local u19 = {  
    jps = 16,  
    def = 100,  
}  
local u20 = false  
local u21 = 10  
local u22 = 15  
local u23 = false  
local u24 = false  
local u25 = {}  
local u26 = nil  
local u27 = 0  
local u28 = 'Heart'  
local u29 = 0.999  
local u30 = nil  
local u31 = 'PalletLightBrown'  
local u32 = false  
local u33 = {}  
local u34 = false  
local u35 = false  
local u36 = false  
local u37 = false  
local u38 = 0  
local u39 = 35  
local u40 = 0.5  
local u41 = nil  
local u42 = 'LadderLightBrown'  
local u43 = false  
local u44 = {}  
local u45 = 2  
local u46 = 15  
local u47 = nil  
local u48 = false  
local u49 = {  
    Head = nil,  
    Torso = nil,  
    LeftArm = nil,  
    RightArm = nil,  
    LeftLeg = nil,  
    RightLeg = nil,  
}  
local u50 = 5  
local u51 = 5  
local u52 = 10  
local u53 = nil  
local u54 = false  
local u55 = {  
    Body = {},  
    LeftFrontLeg = nil,  
    RightFrontLeg = nil,  
    LeftBackLeg = nil,  
    RightBackLeg = nil,  
}  
local u56 = 0  
local u57 = 10  
local u58 = 5  
local u59 = nil  
local u60 = false  
local u61 = false  
local u62 = false  
local u63 = false  
local u64 = 1  
local u65 = nil  
local u66 = false  
local u67 = 1000  
local u68 = nil  
local u69 = nil  
local u70 = nil  
local u71 = nil  
local u72 = nil  
local u73 = nil  
local u74 = nil  
local _ = u12.WalkSpeed  
local _ = u12.JumpPower  
local u75 = nil  
local u76 = false  
local u77 = nil  
local u78 = nil  
local u79 = ''  
local u80 = nil  
local u81 = false  
local u82 = nil  
local _LocalPlayer2 = game.Players.LocalPlayer  
local u84 = workspace:WaitForChild(_LocalPlayer2.Name .. 'SpawnedInToys')  
local u85 = _LocalPlayer2.Character or _LocalPlayer2.CharacterAdded:Wait()  
  
if not _LocalPlayer2.Character then  
    _LocalPlayer2.CharacterAdded:Wait()  
end  
  
local _Players2 = game:GetService('Players')  
  
game:GetService('HttpService')  
_ReplicatedStorage:WaitForChild('GrabEvents'):WaitForChild('SetNetworkOwner')  
  
local _DestroyToy = _ReplicatedStorage:WaitForChild('MenuToys'):WaitForChild('DestroyToy')  
  
_ReplicatedStorage:WaitForChild('GrabEvents')  
  
local _GrabEvents = _ReplicatedStorage:WaitForChild('GrabEvents', 9000000000)  
local _SetNetworkOwner = _GrabEvents:WaitForChild('SetNetworkOwner', 9000000000)  
local _CreateGrabLine = _GrabEvents:WaitForChild('CreateGrabLine', 9000000000)  
local _UpdateLineColorsEvent = _ReplicatedStorage:WaitForChild('DataEvents', 9000000000):WaitForChild('UpdateLineColorsEvent', 9000000000)  
  
local function u101(p92, p93)  
    local v94 = _Players2  
    local v95, v96, v97 = pairs(v94:GetPlayers())  
    local v98 = {}  
  
    while true do  
        local v99  
  
        v97, v99 = v95(v96, v97)  
  
        if v97 == nil then  
            break  
        end  
        if v99 ~= _LocalPlayer and v99.Character and v99.Character:FindFirstChild('HumanoidRootPart') then  
            local v100 = v99.Character:FindFirstChild('Torso') or v99.Character:FindFirstChild('HumanoidRootPart')  
  
            if v100 and (v100.Position - p92.Position).Magnitude <= p93 then  
                table.insert(v98, v99)  
            end  
        end  
    end  
  
    return v98  
end  
local function u104(p102)  
    local _GrabPart = p102:FindFirstChild('GrabPart')  
  
    if _GrabPart then  
        _GrabPart = p102.GrabPart:FindFirstChild('WeldConstraint').Part1  
    end  
    if _GrabPart then  
        _GrabPart.Parent:BreakJoints()  
    end  
end  
local function u108(p105)  
    local _GrabPart2 = p105:FindFirstChild('GrabPart')  
  
    if _GrabPart2 and _GrabPart2:FindFirstChild('WeldConstraint') then  
        local _BodyVelocity = Instance.new('BodyVelocity')  
  
        _BodyVelocity.Parent = _GrabPart2  
        _BodyVelocity.Velocity = Vector3.new(0, 100, 0)  
        _BodyVelocity.MaxForce = Vector3.new(0, math.huge, 0)  
    end  
end  
local function u116(p109)  
    local _GrabPart3 = p109:FindFirstChild('GrabPart')  
  
    if _GrabPart3 then  
        _GrabPart3 = p109.GrabPart:FindFirstChild('WeldConstraint').Part1  
    end  
    if _GrabPart3 then  
        local _BodyAngularVelocity = Instance.new('BodyAngularVelocity')  
  
        _BodyAngularVelocity.Parent = _GrabPart3  
        _BodyAngularVelocity.AngularVelocity = Vector3.new(0, 1000, 0)  
        _BodyAngularVelocity.MaxTorque = Vector3.new(0, math.huge, 0)  
  
        local v112, v113, v114 = ipairs(p109:GetChildren())  
  
        while true do  
            local v115  
  
            v114, v115 = v112(v113, v114)  
  
            if v114 == nil then  
                break  
            end  
  
            v115:Destroy()  
        end  
    end  
end  
local function u122(p117, p118)  
    local _GrabPart4 = p117:FindFirstChild('GrabPart')  
  
    if _GrabPart4 then  
        local _BodyPosition = Instance.new('BodyPosition')  
  
        _BodyPosition.Parent = _GrabPart4  
        _BodyPosition.MaxForce = Vector3.new(math.huge, math.huge, math.huge)  
  
        local _BodyGyro = Instance.new('BodyGyro')  
  
        _BodyGyro.Parent = _GrabPart4  
        _BodyGyro.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)  
  
        spawn(function()  
            while p118() do  
                _BodyPosition.Position = _GrabPart4.Position + Vector3.new(math.random(-50, 50), math.random(-50, 50), math.random(-50, 50))  
                _BodyGyro.CFrame = CFrame.Angles(math.rad(math.random(-180, 180)), math.rad(math.random(-180, 180)), math.rad(math.random(-180, 180)))  
  
                wait(0.1)  
            end  
  
            _BodyPosition:Destroy()  
            _BodyGyro:Destroy()  
        end)  
    end  
end  
local function u126(p123)  
    local _GrabPart5 = p123:FindFirstChild('GrabPart')  
  
    if _GrabPart5 then  
        local _BodyVelocity2 = Instance.new('BodyVelocity')  
  
        _BodyVelocity2.Parent = _GrabPart5  
        _BodyVelocity2.Velocity = Vector3.new(0, 350, 0)  
        _BodyVelocity2.MaxForce = Vector3.new(0, math.huge, 0)  
    end  
end  
local function u130(p127)  
    local _GrabPart6 = p127:FindFirstChild('GrabPart')  
  
    if _GrabPart6 then  
        local _BodyPosition2 = Instance.new('BodyPosition')  
  
        _BodyPosition2.Parent = _GrabPart6  
        _BodyPosition2.Position = _GrabPart6.Position  
        _BodyPosition2.MaxForce = Vector3.new(math.huge, math.huge, math.huge)  
    end  
end  
local function u137(p131)  
    local _GrabPart7 = p131:FindFirstChild('GrabPart')  
  
    if _GrabPart7 then  
        _GrabPart7.CanCollide = false  
  
        local v133, v134, v135 = pairs(p131:GetDescendants())  
  
        while true do  
            local v136  
  
            v135, v136 = v133(v134, v135)  
  
            if v135 == nil then  
                break  
            end  
            if v136:IsA('BasePart') then  
                v136.CanCollide = false  
            end  
        end  
    end  
end  
local function u141(p138, p139)  
    local _GrabPart8 = p138:FindFirstChild('GrabPart')  
  
    if _GrabPart8 then  
        if p139 == 'up' then  
            _GrabPart8.Position = _GrabPart8.Position + Vector3.new(0, 30, 0)  
        elseif p139 == 'down' then  
            _GrabPart8.Position = _GrabPart8.Position - Vector3.new(0, 30, 0)  
        end  
    end  
end  
local function u145(p142)  
    if u20 and not (p142:FindFirstChild('BodyVelocity') or u23) then  
        p142.CanCollide = false  
        p142.CanTouch = false  
  
        if p142.SetNetworkOwner then  
            pcall(function()  
                p142:SetNetworkOwner(_LocalPlayer)  
            end)  
        end  
  
        local _BodyVelocity3 = Instance.new('BodyVelocity')  
  
        _BodyVelocity3.Name = 'BodyVelocity'  
        _BodyVelocity3.MaxForce = Vector3.new(100000000, 100000000, 100000000)  
        _BodyVelocity3.P = 1000000  
        _BodyVelocity3.Velocity = Vector3.new()  
        _BodyVelocity3.Parent = p142  
  
        local _BodyGyro2 = Instance.new('BodyGyro')  
  
        _BodyGyro2.Name = 'BodyGyro'  
        _BodyGyro2.MaxTorque = Vector3.new(100000000, 100000000, 100000000)  
        _BodyGyro2.P = 1000000  
        _BodyGyro2.CFrame = p142.CFrame  
        _BodyGyro2.Parent = p142  
    end  
end  
local function u157()  
    u25 = {}  
  
    local v146 = _Workspace  
    local v147, v148, v149 = ipairs(v146:GetDescendants())  
    local v150 = {}  
  
    while true do  
        local v151  
  
        v149, v151 = v147(v148, v149)  
  
        if v149 == nil then  
            break  
        end  
        if v151:IsA('Model') and v151.Name == 'FireworkSparkler' then  
            table.insert(v150, v151)  
        end  
    end  
  
    local v152, v153, v154 = ipairs(v150)  
  
    while true do  
        local v155  
  
        v154, v155 = v152(v153, v154)  
  
        if v154 == nil then  
            break  
        end  
  
        local v156 = v155.PrimaryPart or v155:FindFirstChildWhichIsA('BasePart')  
  
        if v156 and (u20 and not u23) then  
            u145(v156)  
            table.insert(u25, v155)  
        end  
    end  
end  
local function v171()  
    if u20 and not (u23 or u24) then  
        if #u25 ~= 0 then  
            if not (u26 and u26.Character and u26.Character:FindFirstChild('HumanoidRootPart')) then  
                local _huge = math.huge  
                local v159 = _Players2  
                local v160, v161, v162 = ipairs(v159:GetPlayers())  
                local v163 = nil  
  
                while true do  
                    local v164  
  
                    v162, v164 = v160(v161, v162)  
  
                    if v162 == nil then  
                        break  
                    end  
                    if v164 ~= _LocalPlayer and v164.Character and v164.Character:FindFirstChild('HumanoidRootPart') then  
                        local _Magnitude = (u10.Position - v164.Character.HumanoidRootPart.Position).Magnitude  
  
                        if _Magnitude < _huge then  
                            v163 = v164  
                            _huge = _Magnitude  
                        end  
                    end  
                end  
  
                if not v163 then  
                    warn('No other players found to shoot.')  
  
                    return  
                end  
  
                u26 = v163  
            end  
  
            local v166, v167, v168 = ipairs(u25)  
  
            while true do  
                local v169  
  
                v168, v169 = v166(v167, v168)  
  
                if v168 == nil then  
                    break  
                end  
  
                local v170 = v169.PrimaryPart or v169:FindFirstChildWhichIsA('BasePart')  
  
                if v170 and v170:FindFirstChild('BodyVelocity') then  
                    v170:FindFirstChild('BodyVelocity'):Destroy()  
                end  
                if v170 and v170:FindFirstChild('BodyGyro') then  
                    v170:FindFirstChild('BodyGyro'):Destroy()  
                end  
            end  
  
            u23 = true  
            u24 = false  
        else  
            warn('No FireworkSparkler models found in the workspace.')  
        end  
    else  
        return  
    end  
end  
local function u179(p172, p173)  
    local v174 = game.Players:GetPlayers()  
  
    if #v174 ~= 0 and p172 then  
        for _ = 1, math.min(p173, 1000000)do  
            if u64 > #v174 then  
                u64 = 1  
            end  
  
            local v175 = v174[u64]  
  
            if v175 and v175.Character and v175.Character:FindFirstChild('Head') then  
                local _Position = v175.Character.Head.Position  
                local v177, v178 = pcall(function()  
                    _CreateGrabLine:FireServer(p172, Cframe.new(_Position))  
                end)  
  
                if not v177 then  
                    warn('FireServer failed: ' .. tostring(v178))  
                end  
            end  
  
            u64 = u64 + 1  
        end  
    end  
end  
  
function spItem(p180, p181)  
    task.spawn(function()  
        local v182 = Vector3.new(0, 0, 0)  
  
        _ReplicatedStorage2.MenuToys.SpawnToyRemoteFunction:InvokeServer(p180, p181, v182)  
    end)  
end  
  
local function u196()  
    while u81 do  
        local _, _ = pcall(function()  
            if u84:FindFirstChild('SprayCanWD') then  
                _DestroyToy(u84:FindFirstChild('SprayCanWD'))  
                wait(0.5)  
            end  
  
            spItem('SprayCanWD', u85.Head.CFrame)  
  
            local _SprayCanWD = u84:WaitForChild('SprayCanWD')  
            local v184, v185, v186 = pairs(_SprayCanWD:GetChildren())  
            local v187 = nil  
  
            while true do  
                local u188  
  
                v186, u188 = v184(v185, v186)  
  
                if v186 == nil then  
                    u188 = v187  
  
                    break  
                end  
                if u188.Name == 'StickyRemoverPart' then  
                    u188.Size = Vector3.new(10, 10, 10)  
  
                    break  
                end  
            end  
  
            local _Position2 = u85.Torso.Position  
  
            _SetNetworkOwner:FireServer(u188, u188.CFrame)  
            wait(0.001)  
            u85:MoveTo(_Position2)  
  
            local _BodyPosition3 = Instance.new('BodyPosition')  
  
            _BodyPosition3.P = 20000  
            _BodyPosition3.Position = Vector3.new(0, 600, 0)  
            _BodyPosition3.Parent = _SprayCanWD.Main  
  
            while u81 do  
                local v191 = _Players2  
                local v192, v193, v194 = pairs(v191:GetChildren())  
  
                while true do  
                    local u195  
  
                    v194, u195 = v192(v193, v194)  
  
                    if v194 == nil then  
                        break  
                    end  
  
                    pcall(function()  
                        _BodyPosition3.Position = Vector3.new(300, 600, 0)  
  
                        if u195.Character and (u195.Character.HumanoidRootPart and u195.Character ~= u85) then  
                            u188.Position = u195.Character.HumanoidRootPart.Position or u195.Character.Head.Position  
  
                            wait(0.001)  
                        end  
                    end)  
                end  
  
                wait(0.001)  
            end  
        end)  
  
        wait(0.001)  
    end  
end  
  
function bp()  
    local _PlotItems = _Workspace:FindFirstChild('PlotItems')  
  
    if _PlotItems then  
        for v198 = 1, 5 do  
            local v199 = _PlotItems:FindFirstChild('Plot' .. v198)  
  
            if v199 then  
                local _CreatureBlobman = v199:FindFirstChild('CreatureBlobman')  
  
                if _CreatureBlobman then  
                    if _CreatureBlobman:IsA('Folder') then  
                        local v201, v202, v203 = ipairs(_CreatureBlobman:GetChildren())  
  
                        while true do  
                            local v204  
  
                            v203, v204 = v201(v202, v203)  
  
                            if v203 == nil then  
                                break  
                            end  
                            if v204.Name == 'LeftDetector' or v204.Name == 'RightDetector' then  
                                v204:Destroy()  
                            end  
                        end  
                    end  
                end  
            end  
        end  
    end  
end  
function antib1()  
    local v205 = _Players2  
    local v206, v207, v208 = ipairs(v205:GetPlayers())  
  
    while true do  
        local v209  
  
        v208, v209 = v206(v207, v208)  
  
        if v208 == nil then  
            break  
        end  
        if v209 ~= _Players2.LocalPlayer then  
            local v210 = _Workspace:WaitForChild(v209.Name .. 'SpawnedInToys')  
  
            if v210 and v210:IsA('Folder') then  
                local v211, v212, v213 = ipairs(v210:GetChildren())  
  
                while true do  
                    local v214  
  
                    v213, v214 = v211(v212, v213)  
  
                    if v213 == nil then  
                        break  
                    end  
                    if v214.Name == 'CreatureBlobman' then  
                        local v215, v216, v217 = ipairs(v214:GetChildren())  
  
                        while true do  
                            local v218  
  
                            v217, v218 = v215(v216, v217)  
  
                            if v217 == nil then  
                                break  
                            end  
                            if v218.Name == 'LeftDetector' then  
                                v218:Destroy()  
                            end  
                        end  
  
                        local v219, v220, v221 = ipairs(v214:GetChildren())  
  
                        while true do  
                            local v222  
  
                            v221, v222 = v219(v220, v221)  
  
                            if v221 == nil then  
                                break  
                            end  
                            if v222.Name == 'RightDetector' then  
                                v222:Destroy()  
                            end  
                        end  
                    end  
                end  
            end  
        end  
    end  
end  
  
coroutine.wrap(function()  
    while true do  
        if u16 then  
            bp()  
            antib1()  
        end  
  
        task.wait(0.5)  
    end  
end)()  
  
local v223 = v14:CreateWindow({  
    Name = 'Poop HUB v0.3',  
    LoadingTitle = 'Loading...',  
    LoadingSubtitle = 'by Onanii Man',  
    ToggleUIKeybind = 'K',  
    ConfigurationSaving = {  
        Enabled = true,  
        FileName = 'Master Hub',  
    },  
    Discord = {  
        Enabled = false,  
        Invite = 'noinvitelink',  
        RememberJoins = true,  
    },  
    KeySystem = false,  
})  
local _Grab = v223:CreateTab('Grab', 4483345998)  
  
_Grab:CreateSection('Grab Mod')  
  
local v225, v226, u227 = pairs(u15)  
local u228 = _Players2  
local u229 = u12  
local u230 = _SetNetworkOwner  
local u231 = u10  
  
local function u232()  
    if u18 ~= true then  
        if u18 == false then  
            _LocalPlayer2.PlayerScripts.CharacterAndBeamMove.Enabled = true  
        end  
    else  
        _LocalPlayer2.PlayerScripts.CharacterAndBeamMove.Disabled = true  
    end  
end  
local function u241()  
    u44 = {}  
  
    local v233 = _Workspace  
    local v234, v235, v236 = ipairs(v233:GetDescendants())  
  
    while true do  
        local v237  
  
        v236, v237 = v234(v235, v236)  
  
        if v236 == nil then  
            break  
        end  
        if v237:IsA('Model') and v237.Name == u42 then  
            local u238 = v237.PrimaryPart or v237:FindFirstChildWhichIsA('BasePart')  
  
            if u238 and (u43 or (u48 or u54)) then  
                pcall(function()  
                    u238:SetNetworkOwner(nil)  
  
                    u238.CanCollide = false  
                end)  
  
                if not u238:FindFirstChild('BodyPosition') then  
                    local _BodyPosition4 = Instance.new('BodyPosition')  
  
                    _BodyPosition4.Name = 'BodyPosition'  
                    _BodyPosition4.MaxForce = Vector3.new(100000000, 100000000, 100000000)  
                    _BodyPosition4.P = 1000000  
                    _BodyPosition4.Parent = u238  
                end  
                if not u238:FindFirstChild('BodyGyro') then  
                    local _BodyGyro3 = Instance.new('BodyGyro')  
  
                    _BodyGyro3.Name = 'BodyGyro'  
                    _BodyGyro3.MaxTorque = Vector3.new(100000000, 100000000, 100000000)  
                    _BodyGyro3.P = 1000000  
                    _BodyGyro3.Parent = u238  
                end  
  
                table.insert(u44, v237)  
            end  
        end  
    end  
end  
local function u258()  
    u49 = {  
        Head = nil,  
        Torso = nil,  
        LeftArm = nil,  
        RightArm = nil,  
        LeftLeg = nil,  
        RightLeg = nil,  
    }  
  
    local v242, v243, v244 = ipairs(u33)  
    local v245 = {}  
  
    while true do  
        local v246  
  
        v244, v246 = v242(v243, v244)  
  
        if v244 == nil then  
            break  
        end  
  
        local v247 = v246.PrimaryPart or v246:FindFirstChildWhichIsA('BasePart')  
  
        if v247 then  
            table.insert(v245, v247)  
        end  
    end  
  
    local v248, v249, v250 = ipairs(u44)  
    local v251 = {}  
  
    while true do  
        local v252  
  
        v250, v252 = v248(v249, v250)  
  
        if v250 == nil then  
            break  
        end  
  
        local v253 = v252.PrimaryPart or v252:FindFirstChildWhichIsA('BasePart')  
  
        if v253 then  
            table.insert(v251, v253)  
        end  
    end  
  
    if #v245 >= 1 then  
        u49.Torso = v245[1]  
  
        if #v245 >= 2 then  
            u49.Head = v245[2]  
        end  
    end  
    if #v251 >= 1 then  
        u49.RightArm = v251[1]  
  
        if #v251 >= 2 then  
            u49.LeftArm = v251[2]  
        end  
        if #v251 >= 3 then  
            u49.RightLeg = v251[3]  
        end  
        if #v251 >= 4 then  
            u49.LeftLeg = v251[4]  
        end  
    end  
  
    print('Robot Parts Assigned:')  
  
    local v254, v255, v256 = pairs(u49)  
  
    while true do  
        local v257  
  
        v256, v257 = v254(v255, v256)  
  
        if v256 == nil then  
            break  
        end  
  
        print(v256 .. ': ' .. (v257 and v257.Name or 'None'))  
    end  
end  
local function u275()  
    u55.Body = {}  
  
    local v259, v260, v261 = ipairs(u33)  
    local v262 = {}  
  
    while true do  
        local v263  
  
        v261, v263 = v259(v260, v261)  
  
        if v261 == nil then  
            break  
        end  
  
        local v264 = v263.PrimaryPart or v263:FindFirstChildWhichIsA('BasePart')  
  
        if v264 then  
            table.insert(v262, v264)  
        end  
    end  
  
    local v265, v266, v267 = ipairs(u44)  
    local v268 = {}  
  
    while true do  
        local v269  
  
        v267, v269 = v265(v266, v267)  
  
        if v267 == nil then  
            break  
        end  
  
        local v270 = v269.PrimaryPart or v269:FindFirstChildWhichIsA('BasePart')  
  
        if v270 then  
            table.insert(v268, v270)  
        end  
    end  
  
    local v271, v272, v273 = ipairs(v262)  
  
    while true do  
        local v274  
  
        v273, v274 = v271(v272, v273)  
  
        if v273 == nil then  
            break  
        end  
  
        table.insert(u55.Body, v274)  
    end  
  
    if #v268 >= 1 then  
        u55.LeftFrontLeg = v268[1]  
    end  
    if #v268 >= 2 then  
        u55.RightFrontLeg = v268[2]  
    end  
    if #v268 >= 3 then  
        u55.LeftBackLeg = v268[3]  
    end  
    if #v268 >= 4 then  
        u55.RightBackLeg = v268[4]  
    end  
  
    print('Cloud Parts Assigned:')  
    print('Body parts assigned:', #u55.Body)  
    print('LeftFrontLeg:', u55.LeftFrontLeg and u55.LeftFrontLeg.Name or 'None')  
    print('RightFrontLeg:', u55.RightFrontLeg and u55.RightFrontLeg.Name or 'None')  
    print('LeftBackLeg:', u55.LeftBackLeg and u55.LeftBackLeg.Name or 'None')  
    print('RightBackLeg:', u55.RightBackLeg and u55.RightBackLeg.Name or 'None')  
end  
local function u284()  
    u33 = {}  
  
    local v276 = _Workspace  
    local v277, v278, v279 = ipairs(v276:GetDescendants())  
  
    while true do  
        local v280  
  
        v279, v280 = v277(v278, v279)  
  
        if v279 == nil then  
            break  
        end  
        if v280:IsA('Model') and v280.Name == u31 then  
            local u281 = v280.PrimaryPart or v280:FindFirstChildWhichIsA('BasePart')  
  
            if u281 and (u32 or (u48 or u54)) then  
                pcall(function()  
                    u281:SetNetworkOwner(nil)  
  
                    u281.CanCollide = false  
                end)  
  
                if not u281:FindFirstChild('BodyPosition') then  
                    local _BodyPosition5 = Instance.new('BodyPosition')  
  
                    _BodyPosition5.Name = 'BodyPosition'  
                    _BodyPosition5.MaxForce = Vector3.new(100000000, 100000000, 100000000)  
                    _BodyPosition5.P = 1000000  
                    _BodyPosition5.Parent = u281  
                end  
                if not u281:FindFirstChild('BodyGyro') then  
                    local _BodyGyro4 = Instance.new('BodyGyro')  
  
                    _BodyGyro4.Name = 'BodyGyro'  
                    _BodyGyro4.MaxTorque = Vector3.new(100000000, 100000000, 100000000)  
                    _BodyGyro4.P = 1000000  
                    _BodyGyro4.Parent = u281  
                end  
  
                table.insert(u33, v280)  
            end  
        end  
    end  
end  
  
while true do  
    local v285  
  
    u227, v285 = v225(v226, u227)  
  
    if u227 == nil then  
        break  
    end  
  
    _Grab:CreateToggle({  
        Name = u227,  
        CurrentValue = v285,  
        Flag = string.gsub(u227, ' ', ''),  
        Callback = function(p286)  
            u15[u227] = p286  
        end,  
    })  
end  
  
local _Anti = v223:CreateTab('Anti', 4483345998)  
local _RunService2 = game:GetService('RunService')  
  
_ReplicatedStorage:WaitForChild('GameCorrectionEvents'):WaitForChild('StopAllVelocity')  
  
local _Struggle = _ReplicatedStorage:WaitForChild('CharacterEvents'):WaitForChild('Struggle')  
  
_LocalPlayer2:WaitForChild('IsHeld')  
_Anti:CreateToggle({  
    Name = 'Anti Grab',  
    Default = false,  
    Save = false,  
    Callback = function(p290)  
        if p290 then  
            if not _LocalPlayer2.Character then  
                _LocalPlayer2.CharacterAdded:Wait()  
            end  
  
            u17 = _RunService2.Heartbeat:Connect(function()  
                local _Character = _LocalPlayer2.Character  
  
                if _Character and _Character:FindFirstChild('Head') then  
                    if _Character.Head:FindFirstChild('PartOwner') then  
                        _Struggle:FireServer()  
                        _ReplicatedStorage.GameCorrectionEvents.StopAllVelocity:FireServer()  
  
                        local v292, v293, v294 = pairs(_Character:GetChildren())  
  
                        while true do  
                            local v295  
  
                            v294, v295 = v292(v293, v294)  
  
                            if v294 == nil then  
                                break  
                            end  
                            if v295:IsA('BasePart') then  
                                v295.Anchored = true  
                            end  
                        end  
                        while _LocalPlayer2.IsHeld.Value do  
                            wait(1)  
                        end  
  
                        local v296, v297, v298 = pairs(_Character:GetChildren())  
  
                        while true do  
                            local v299  
  
                            v298, v299 = v296(v297, v298)  
  
                            if v298 == nil then  
                                break  
                            end  
                            if v299:IsA('BasePart') then  
                                v299.Anchored = false  
                            end  
                        end  
                    end  
  
                    task.wait(0.5)  
                end  
            end)  
        elseif u17 then  
            u17:Disconnect()  
  
            u17 = nil  
        end  
    end,  
})  
_Anti:CreateToggle({  
    Name = 'Anti Blobman',  
    Default = false,  
    Callback = function(p300)  
        u16 = p300  
    end,  
})  
_Anti:CreateToggle({  
    Name = 'Anti Lag',  
    Default = false,  
    Callback = function(p301)  
        u18 = p301  
  
        u232()  
    end,  
})  
_Anti:CreateToggle({  
    Name = 'Anti Void',  
    Default = false,  
    Callback = function(p302)  
        if p302 then  
            game.Workspace.FallenPartsDestroyHeight = 0 / 0  
        else  
            game.Workspace.FallenPartsDestroyHeight = -100  
        end  
    end,  
})  
  
local _ToyMod = v223:CreateTab('Toy Mod', 4483362458)  
  
_ToyMod:CreateSection('Toy Mod Controls')  
_ToyMod:CreateToggle({  
    Name = 'Enable Sparklers',  
    CurrentValue = u20,  
    Flag = 'EnableSparkler',  
    Callback = function(p304)  
        u20 = p304  
  
        if p304 then  
            u157()  
  
            u30 = task.spawn(function()  
                while u20 do  
                    u27 = u27 + _RunService.Heartbeat:Wait()  
  
                    local v305 = u22  
                    local v306 = u231.Position + Vector3.new(0, 5, 0)  
  
                    if u28 ~= 'LOL' then  
                        local v307, v308, v309 = ipairs(u25)  
  
                        while true do  
                            local v310  
  
                            v309, v310 = v307(v308, v309)  
  
                            if v309 == nil then  
                                break  
                            end  
  
                            local v311 = nil  
                            local v312 = nil  
                            local v313 = u27 * u21 + v309 * (math.pi * 2 / #u25)  
  
                            if u28 ~= 'Heart' then  
                                if u28 ~= 'Star' then  
                                    if u28 ~= 'Square' then  
                                        if u28 ~= 'Circle' then  
                                            if u28 ~= 'Infinity' then  
                                                if u28 == 'Spiral' then  
                                                    local v314 = 0.5 * u27 * u21  
  
                                                    v311 = v314 * math.cos(v313)  
                                                    v312 = v314 * math.sin(v313)  
                                                end  
                                            else  
                                                v311 = v305 * math.cos(v313)  
                                                v312 = v305 * math.sin(v313) * math.cos(v313)  
                                            end  
                                        else  
                                            v305 = v305 * math.pow(u29, u27 * 60)  
                                            v311 = v305 * math.cos(v313)  
                                            v312 = v305 * math.sin(v313)  
                                        end  
                                    else  
                                        local v315 = math.fmod(v313, math.pi * 2) / (math.pi * 2)  
                                        local v316 = v305 * 2  
  
                                        v311 = v316 / 2  
  
                                        if v315 < 0.25 then  
                                            v312 = v316 * v315 - v311  
                                        elseif v315 < 0.5 then  
                                            local v317 = v311 - (v315 - 0.25) * v316  
  
                                            v312 = v311  
                                            v311 = v317  
                                        elseif v315 < 0.75 then  
                                            local v318 = -v311  
  
                                            v312 = v311 - (v315 - 0.5) * v316  
                                            v311 = v318  
                                        else  
                                            local v319 = -v311 + (v315 - 0.75) * v316  
  
                                            v312 = -v311  
                                            v311 = v319  
                                        end  
                                    end  
                                else  
                                    local v320 = v305 * 0.4  
                                    local v321 = math.fmod(v313, math.pi * 2)  
  
                                    if math.floor((v321 + math.pi / 2) / (math.pi / 5)) % 2 == 0 and v305 then  
                                        v320 = v305  
                                    end  
  
                                    v311 = v320 * math.cos(v313)  
                                    v312 = v320 * math.sin(v313)  
                                end  
                            else  
                                v311 = v305 * (16 * math.sin(v313) ^ 3)  
                                v312 = v305 * (13 * math.cos(v313) - 5 * math.cos(2 * v313) - 2 * math.cos(3 * v313) - math.cos(4 * v313))  
                            end  
  
                            local v322 = v310.PrimaryPart or v310:FindFirstChildWhichIsA('BasePart')  
  
                            if v322 and v322:FindFirstChild('BodyVelocity') then  
                                local v323 = v306 + Vector3.new(v311, 0, v312) - v322.Position  
                                local _Magnitude2 = v323.Magnitude  
  
                                v322.BodyVelocity.Velocity = 0.1 < _Magnitude2 and v323.Unit * (_Magnitude2 * 5) or Vector3.new()  
                            end  
                        end  
                    else  
                        local v325 = {  
                            Vector3.new(-10, 0, -5),  
                            Vector3.new(-10, 0, -4),  
                            Vector3.new(-10, 0, -3),  
                            Vector3.new(-10, 0, -2),  
                            Vector3.new(-10, 0, -1),  
                            Vector3.new(-10, 0, 0),  
                            Vector3.new(-10, 0, 1),  
                            Vector3.new(-10, 0, 2),  
                            Vector3.new(-10, 0, 2),  
                            Vector3.new(-9, 0, 2),  
                            Vector3.new(-8, 0, 2),  
                            Vector3.new(-7, 0, 2),  
                            Vector3.new(-4, 0, -2),  
                            Vector3.new(-4, 0, -1),  
                            Vector3.new(-4, 0, 0),  
                            Vector3.new(-4, 0, 1),  
                            Vector3.new(-4, 0, 2),  
                            Vector3.new(-3, 0, -2),  
                            Vector3.new(-3, 0, 2),  
                            Vector3.new(-2, 0, -2),  
                            Vector3.new(-2, 0, 2),  
                            Vector3.new(-1, 0, -2),  
                            Vector3.new(-1, 0, 2),  
                            Vector3.new(0, 0, -2),  
                            Vector3.new(0, 0, 2),  
                            Vector3.new(3, 0, -5),  
                            Vector3.new(3, 0, -4),  
                            Vector3.new(3, 0, -3),  
                            Vector3.new(3, 0, -2),  
                            Vector3.new(3, 0, -1),  
                            Vector3.new(3, 0, 0),  
                            Vector3.new(3, 0, 1),  
                            Vector3.new(3, 0, 2),  
                            Vector3.new(3, 0, 2),  
                            Vector3.new(4, 0, 2),  
                            Vector3.new(5, 0, 2),  
                            Vector3.new(6, 0, 2),  
                        }  
                        local v326, v327, v328 = ipairs(u25)  
  
                        while true do  
                            local v329  
  
                            v328, v329 = v326(v327, v328)  
  
                            if v328 == nil then  
                                break  
                            end  
  
                            local v330 = v329.PrimaryPart or v329:FindFirstChildWhichIsA('BasePart')  
  
                            if v330 and v330:FindFirstChild('BodyVelocity') then  
                                local v331 = v306 + v325[(v328 - 1) % #v325 + 1] - v330.Position  
  
                                v330.BodyVelocity.Velocity = v331.Unit * 100  
                            end  
                        end  
                    end  
                end  
            end)  
        else  
            if u30 then  
                task.cancel(u30)  
  
                u30 = nil  
            end  
  
            u23 = false  
            u24 = false  
  
            local v332, v333, v334 = ipairs(u25)  
  
            while true do  
                local v335  
  
                v334, v335 = v332(v333, v334)  
  
                if v334 == nil then  
                    break  
                end  
  
                local u336 = v335.PrimaryPart or v335:FindFirstChildWhichIsA('BasePart')  
  
                if u336 then  
                    pcall(function()  
                        if u336:FindFirstChild('BodyVelocity') then  
                            u336:FindFirstChild('BodyVelocity'):Destroy()  
                        end  
                        if u336:FindFirstChild('BodyGyro') then  
                            u336:FindFirstChild('BodyGyro'):Destroy()  
                        end  
                        if u336:FindFirstChildWhichIsA('WeldConstraint') then  
                            u336:FindFirstChildWhichIsA('WeldConstraint'):Destroy()  
                        end  
  
                        u336.CanCollide = true  
                        u336.CanTouch = true  
  
                        u336:SetNetworkOwner(nil)  
                    end)  
                end  
            end  
        end  
    end,  
})  
_ToyMod:CreateSlider({  
    Name = 'Sparkler Speed',  
    Range = {1, 50},  
    Increment = 1,  
    CurrentValue = u21,  
    Flag = 'SparklerSpeed',  
    Callback = function(p337)  
        u21 = p337  
    end,  
})  
_ToyMod:CreateSlider({  
    Name = 'Sparkler Radius',  
    Range = {5, 50},  
    Increment = 1,  
    CurrentValue = u22,  
    Flag = 'SparklerRadius',  
    Callback = function(p338)  
        u22 = p338  
    end,  
})  
_ToyMod:CreateButton({  
    Name = 'Shoot Sparklers at Nearest Player',  
    Callback = v171,  
})  
_ToyMod:CreateSection('Select Sparkler Shape')  
_ToyMod:CreateToggle({  
    Name = 'Heart Shape',  
    CurrentValue = u28 == 'Heart',  
    Callback = function(p339)  
        if p339 then  
            u28 = 'Heart'  
            u27 = 0  
        end  
    end,  
})  
_ToyMod:CreateToggle({  
    Name = 'Star Shape',  
    CurrentValue = u28 == 'Star',  
    Callback = function(p340)  
        if p340 then  
            u28 = 'Star'  
            u27 = 0  
        end  
    end,  
})  
_ToyMod:CreateToggle({  
    Name = 'Square Shape',  
    CurrentValue = u28 == 'Square',  
    Callback = function(p341)  
        if p341 then  
            u28 = 'Square'  
            u27 = 0  
        end  
    end,  
})  
_ToyMod:CreateToggle({  
    Name = 'Circle Shape (Shrinking)',  
    CurrentValue = u28 == 'Circle',  
    Callback = function(p342)  
        if p342 then  
            u28 = 'Circle'  
            u27 = 0  
        end  
    end,  
})  
_ToyMod:CreateToggle({  
    Name = 'Infinity (\u{221e}) Shape',  
    CurrentValue = u28 == 'Infinity',  
    Callback = function(p343)  
        if p343 then  
            u28 = 'Infinity'  
            u27 = 0  
        end  
    end,  
})  
_ToyMod:CreateToggle({  
    Name = 'Spiral Shape',  
    CurrentValue = u28 == 'Spiral',  
    Callback = function(p344)  
        if p344 then  
            u28 = 'Spiral'  
            u27 = 0  
        end  
    end,  
})  
_ToyMod:CreateToggle({  
    Name = 'LOL Text',  
    CurrentValue = u28 == 'LOL',  
    Callback = function(p345)  
        if p345 then  
            u28 = 'LOL'  
            u27 = 0  
        end  
    end,  
})  
_ToyMod:CreateSection('Pallet Mod')  
_ToyMod:CreateToggle({  
    Name = 'Enable Pallet',  
    CurrentValue = u32,  
    Flag = 'EnablePallet',  
    Callback = function(p346)  
        u32 = p346  
  
        if p346 then  
            u284()  
  
            u41 = task.spawn(function()  
                while u32 do  
                    u38 = u38 + _RunService.Heartbeat:Wait()  
  
                    local v347 = u231.Position + Vector3.new(0, 5, 0)  
                    local v348 = #u33  
                    local v349, v350, v351 = ipairs(u33)  
  
                    while true do  
                        local v352  
  
                        v351, v352 = v349(v350, v351)  
  
                        if v351 == nil then  
                            break  
                        end  
  
                        local v353 = v352.PrimaryPart or v352:FindFirstChildWhichIsA('BasePart')  
  
                        if v353 and (v353:FindFirstChild('BodyPosition') and v353:FindFirstChild('BodyGyro')) then  
                            if u34 then  
                                local v354 = u38 + (v351 - 1) * (math.pi * 2 / v348)  
                                local v355 = 10  
                                local v356 = v355 * math.cos(v354)  
                                local v357 = v355 * math.sin(v354)  
                                local v358 = math.sin(u38 * 2) * 5  
  
                                v353.BodyPosition.Position = v347 + Vector3.new(v356, v358, v357)  
                                v353.BodyGyro.CFrame = CFrame.new(v353.Position, v347) * CFrame.Angles(0, math.pi / 2, 0)  
                            elseif u35 then  
                                local v359 = u38 + (v351 - 1) * (math.pi * 2 / v348)  
                                local v360 = u38 * 2  
                                local v361 = v360 * math.cos(v359)  
                                local v362 = v360 * math.sin(v359)  
  
                                v353.BodyPosition.Position = v347 + Vector3.new(v361, 0, v362)  
                                v353.BodyGyro.CFrame = CFrame.new(v353.Position, v347) * CFrame.Angles(0, math.pi / 2, 0)  
                            elseif u36 then  
                                local v363 = (v351 - 1) * 2  
                                local v364 = (v351 - 1) * 2  
                                local v365 = (v351 - 1) * 2  
  
                                v353.BodyPosition.Position = v347 + Vector3.new(v363, v364, v365)  
                                v353.BodyGyro.CFrame = CFrame.Angles(0, 0, 0)  
                            elseif u37 then  
                                local v366 = u39  
                                local v367 = u38 * u40 + (v351 - 1) * (math.pi * 2 / v348)  
                                local v368 = v366 * math.cos(v367)  
                                local v369 = v366 * math.sin(v367)  
  
                                v353.BodyPosition.Position = v347 + Vector3.new(v368, v369, 0)  
                                v353.BodyGyro.CFrame = CFrame.new(v353.Position)  
                            end  
                        end  
                    end  
                end  
            end)  
        else  
            if u41 then  
                task.cancel(u41)  
  
                u41 = nil  
            end  
  
            local v370, v371, v372 = ipairs(u33)  
  
            while true do  
                local v373  
  
                v372, v373 = v370(v371, v372)  
  
                if v372 == nil then  
                    break  
                end  
  
                local v374 = v373.PrimaryPart or v373:FindFirstChildWhichIsA('BasePart')  
  
                if v374 then  
                    if v374:FindFirstChild('BodyPosition') then  
                        v374:FindFirstChild('BodyPosition'):Destroy()  
                    end  
                    if v374:FindFirstChild('BodyGyro') then  
                        v374:FindFirstChild('BodyGyro'):Destroy()  
                    end  
                end  
            end  
  
            u33 = {}  
        end  
    end,  
})  
_ToyMod:CreateToggle({  
    Name = 'Tornado',  
    CurrentValue = u34,  
    Flag = 'Tornado',  
    Callback = function(p375)  
        u34 = p375  
  
        if p375 then  
            u36 = false  
            u35 = false  
            u37 = false  
            u38 = 0  
  
            if not u32 then  
                u32 = true  
  
                u284()  
  
                if not u41 then  
                    u41 = task.spawn(function()  
                        while u32 do  
                            u38 = u38 + _RunService.Heartbeat:Wait()  
  
                            local v376 = u231.Position + Vector3.new(0, 5, 0)  
                            local v377 = #u33  
                            local v378, v379, v380 = ipairs(u33)  
  
                            while true do  
                                local v381  
  
                                v380, v381 = v378(v379, v380)  
  
                                if v380 == nil then  
                                    break  
                                end  
  
                                local v382 = v381.PrimaryPart or v381:FindFirstChildWhichIsA('BasePart')  
  
                                if v382 and (v382:FindFirstChild('BodyPosition') and v382:FindFirstChild('BodyGyro')) then  
                                    if u34 then  
                                        local v383 = u38 + (v380 - 1) * (math.pi * 2 / v377)  
                                        local v384 = 10  
                                        local v385 = v384 * math.cos(v383)  
                                        local v386 = v384 * math.sin(v383)  
                                        local v387 = math.sin(u38 * 2) * 5  
  
                                        v382.BodyPosition.Position = v376 + Vector3.new(v385, v387, v386)  
                                        v382.BodyGyro.CFrame = CFrame.new(v382.Position, v376) * CFrame.Angles(0, math.pi / 2, 0)  
                                    elseif u35 then  
                                        local v388 = u38 + (v380 - 1) * (math.pi * 2 / v377)  
                                        local v389 = u38 * 2  
                                        local v390 = v389 * math.cos(v388)  
                                        local v391 = v389 * math.sin(v388)  
  
                                        v382.BodyPosition.Position = v376 + Vector3.new(v390, 0, v391)  
                                        v382.BodyGyro.CFrame = CFrame.new(v382.Position, v376) * CFrame.Angles(0, math.pi / 2, 0)  
                                    elseif u36 then  
                                        local v392 = (v380 - 1) * 2  
                                        local v393 = (v380 - 1) * 2  
                                        local v394 = (v380 - 1) * 2  
  
                                        v382.BodyPosition.Position = v376 + Vector3.new(v392, v393, v394)  
                                        v382.BodyGyro.CFrame = CFrame.Angles(0, 0, 0)  
                                    elseif u37 then  
                                        local v395 = u39  
                                        local v396 = u38 * u40 + (v380 - 1) * (math.pi * 2 / v377)  
                                        local v397 = v395 * math.cos(v396)  
                                        local v398 = v395 * math.sin(v396)  
  
                                        v382.BodyPosition.Position = v376 + Vector3.new(v397, v398, 0)  
                                        v382.BodyGyro.CFrame = CFrame.new(v382.Position)  
                                    end  
                                end  
                            end  
                        end  
                    end)  
                end  
            end  
        end  
    end,  
})  
_ToyMod:CreateToggle({  
    Name = 'Spiral',  
    CurrentValue = u35,  
    Flag = 'Spiral',  
    Callback = function(p399)  
        u35 = p399  
  
        if p399 then  
            u36 = false  
            u34 = false  
            u37 = false  
            u38 = 0  
  
            if not u32 then  
                u32 = true  
  
                u284()  
  
                if not u41 then  
                    u41 = task.spawn(function()  
                        while u32 do  
                            u38 = u38 + _RunService.Heartbeat:Wait()  
  
                            local v400 = u231.Position + Vector3.new(0, 5, 0)  
                            local v401 = #u33  
                            local v402, v403, v404 = ipairs(u33)  
  
                            while true do  
                                local v405  
  
                                v404, v405 = v402(v403, v404)  
  
                                if v404 == nil then  
                                    break  
                                end  
  
                                local v406 = v405.PrimaryPart or v405:FindFirstChildWhichIsA('BasePart')  
  
                                if v406 and (v406:FindFirstChild('BodyPosition') and v406:FindFirstChild('BodyGyro')) then  
                                    if u34 then  
                                        local v407 = u38 + (v404 - 1) * (math.pi * 2 / v401)  
                                        local v408 = 10  
                                        local v409 = v408 * math.cos(v407)  
                                        local v410 = v408 * math.sin(v407)  
                                        local v411 = math.sin(u38 * 2) * 5  
  
                                        v406.BodyPosition.Position = v400 + Vector3.new(v409, v411, v410)  
                                        v406.BodyGyro.CFrame = CFrame.new(v406.Position, v400) * CFrame.Angles(0, math.pi / 2, 0)  
                                    elseif u35 then  
                                        local v412 = u38 + (v404 - 1) * (math.pi * 2 / v401)  
                                        local v413 = u38 * 2  
                                        local v414 = v413 * math.cos(v412)  
                                        local v415 = v413 * math.sin(v412)  
  
                                        v406.BodyPosition.Position = v400 + Vector3.new(v414, 0, v415)  
                                        v406.BodyGyro.CFrame = CFrame.new(v406.Position, v400) * CFrame.Angles(0, math.pi / 2, 0)  
                                    elseif u36 then  
                                        local v416 = (v404 - 1) * 2  
                                        local v417 = (v404 - 1) * 2  
                                        local v418 = (v404 - 1) * 2  
  
                                        v406.BodyPosition.Position = v400 + Vector3.new(v416, v417, v418)  
                                        v406.BodyGyro.CFrame = CFrame.Angles(0, 0, 0)  
                                    elseif u37 then  
                                        local v419 = u39  
                                        local v420 = u38 * u40 + (v404 - 1) * (math.pi * 2 / v401)  
                                        local v421 = v419 * math.cos(v420)  
                                        local v422 = v419 * math.sin(v420)  
  
                                        v406.BodyPosition.Position = v400 + Vector3.new(v421, v422, 0)  
                                        v406.BodyGyro.CFrame = CFrame.new(v406.Position)  
                                    end  
                                end  
                            end  
                        end  
                    end)  
                end  
            end  
        end  
    end,  
})  
_ToyMod:CreateToggle({  
    Name = 'Staircase',  
    CurrentValue = u36,  
    Flag = 'Staircase',  
    Callback = function(p423)  
        u36 = p423  
  
        if p423 then  
            u34 = false  
            u35 = false  
            u37 = false  
            u38 = 0  
  
            if not u32 then  
                u32 = true  
  
                u284()  
  
                if not u41 then  
                    u41 = task.spawn(function()  
                        while u32 do  
                            u38 = u38 + _RunService.Heartbeat:Wait()  
  
                            local v424 = u231.Position + Vector3.new(0, 5, 0)  
                            local v425 = #u33  
                            local v426, v427, v428 = ipairs(u33)  
  
                            while true do  
                                local v429  
  
                                v428, v429 = v426(v427, v428)  
  
                                if v428 == nil then  
                                    break  
                                end  
  
                                local v430 = v429.PrimaryPart or v429:FindFirstChildWhichIsA('BasePart')  
  
                                if v430 and (v430:FindFirstChild('BodyPosition') and v430:FindFirstChild('BodyGyro')) then  
                                    if u34 then  
                                        local v431 = u38 + (v428 - 1) * (math.pi * 2 / v425)  
                                        local v432 = 10  
                                        local v433 = v432 * math.cos(v431)  
                                        local v434 = v432 * math.sin(v431)  
                                        local v435 = math.sin(u38 * 2) * 5  
  
                                        v430.BodyPosition.Position = v424 + Vector3.new(v433, v435, v434)  
                                        v430.BodyGyro.CFrame = CFrame.new(v430.Position, v424) * CFrame.Angles(0, math.pi / 2, 0)  
                                    elseif u35 then  
                                        local v436 = u38 + (v428 - 1) * (math.pi * 2 / v425)  
                                        local v437 = u38 * 2  
                                        local v438 = v437 * math.cos(v436)  
                                        local v439 = v437 * math.sin(v436)  
  
                                        v430.BodyPosition.Position = v424 + Vector3.new(v438, 0, v439)  
                                        v430.BodyGyro.CFrame = CFrame.new(v430.Position, v424) * CFrame.Angles(0, math.pi / 2, 0)  
                                    elseif u36 then  
                                        local v440 = (v428 - 1) * 2  
                                        local v441 = (v428 - 1) * 2  
                                        local v442 = (v428 - 1) * 2  
  
                                        v430.BodyPosition.Position = v424 + Vector3.new(v440, v441, v442)  
                                        v430.BodyGyro.CFrame = CFrame.Angles(0, 0, 0)  
                                    elseif u37 then  
                                        local v443 = u39  
                                        local v444 = u38 * u40 + (v428 - 1) * (math.pi * 2 / v425)  
                                        local v445 = v443 * math.cos(v444)  
                                        local v446 = v443 * math.sin(v444)  
  
                                        v430.BodyPosition.Position = v424 + Vector3.new(v445, v446, 0)  
                                        v430.BodyGyro.CFrame = CFrame.new(v430.Position)  
                                    end  
                                end  
                            end  
                        end  
                    end)  
                end  
            end  
        end  
    end,  
})  
_ToyMod:CreateToggle({  
    Name = 'Ferris Wheel',  
    CurrentValue = u37,  
    Flag = 'FerrisWheel',  
    Callback = function(p447)  
        u37 = p447  
  
        if p447 then  
            u34 = false  
            u35 = false  
            u36 = false  
            u38 = 0  
  
            if not u32 then  
                u32 = true  
  
                u284()  
  
                if not u41 then  
                    u41 = task.spawn(function()  
                        while u32 do  
                            u38 = u38 + _RunService.Heartbeat:Wait()  
  
                            local v448 = u231.Position + Vector3.new(0, 5, 0)  
                            local v449 = #u33  
                            local v450, v451, v452 = ipairs(u33)  
  
                            while true do  
                                local v453  
  
                                v452, v453 = v450(v451, v452)  
  
                                if v452 == nil then  
                                    break  
                                end  
  
                                local v454 = v453.PrimaryPart or v453:FindFirstChildWhichIsA('BasePart')  
  
                                if v454 and (v454:FindFirstChild('BodyPosition') and v454:FindFirstChild('BodyGyro')) then  
                                    if u34 then  
                                        local v455 = u38 + (v452 - 1) * (math.pi * 2 / v449)  
                                        local v456 = 10  
                                        local v457 = v456 * math.cos(v455)  
                                        local v458 = v456 * math.sin(v455)  
                                        local v459 = math.sin(u38 * 2) * 5  
  
                                        v454.BodyPosition.Position = v448 + Vector3.new(v457, v459, v458)  
                                        v454.BodyGyro.CFrame = CFrame.new(v454.Position, v448) * CFrame.Angles(0, math.pi / 2, 0)  
                                    elseif u35 then  
                                        local v460 = u38 + (v452 - 1) * (math.pi * 2 / v449)  
                                        local v461 = u38 * 2  
                                        local v462 = v461 * math.cos(v460)  
                                        local v463 = v461 * math.sin(v460)  
  
                                        v454.BodyPosition.Position = v448 + Vector3.new(v462, 0, v463)  
                                        v454.BodyGyro.CFrame = CFrame.new(v454.Position, v448) * CFrame.Angles(0, math.pi / 2, 0)  
                                    elseif u36 then  
                                        local v464 = (v452 - 1) * 2  
                                        local v465 = (v452 - 1) * 2  
                                        local v466 = (v452 - 1) * 2  
  
                                        v454.BodyPosition.Position = v448 + Vector3.new(v464, v465, v466)  
                                        v454.BodyGyro.CFrame = CFrame.Angles(0, 0, 0)  
                                    elseif u37 then  
                                        local v467 = u39  
                                        local v468 = u38 * u40 + (v452 - 1) * (math.pi * 2 / v449)  
                                        local v469 = v467 * math.cos(v468)  
                                        local v470 = v467 * math.sin(v468)  
  
                                        v454.BodyPosition.Position = v448 + Vector3.new(v469, v470, 0)  
                                        v454.BodyGyro.CFrame = CFrame.new(v454.Position)  
                                    end  
                                end  
                            end  
                        end  
                    end)  
                end  
            end  
        end  
    end,  
})  
_ToyMod:CreateSlider({  
    Name = 'Ferris Wheel Radius',  
    Range = {10, 100},  
    Increment = 1,  
    CurrentValue = 35,  
    Flag = 'FerrisWheelRadius',  
    Callback = function(p471)  
        u39 = p471  
    end,  
})  
_ToyMod:CreateSlider({  
    Name = 'Ferris Wheel Speed',  
    Range = {0.1, 2},  
    Increment = 0.1,  
    CurrentValue = 0.5,  
    Flag = 'FerrisWheelSpeed',  
    Callback = function(p472)  
        u40 = p472  
    end,  
})  
_ToyMod:CreateSection('Ladder Mod')  
_ToyMod:CreateToggle({  
    Name = 'Enable Ladder Jump Rope',  
    CurrentValue = u43,  
    Flag = 'EnableLadder',  
    Callback = function(p473)  
        u43 = p473  
  
        if p473 then  
            u241()  
  
            u47 = task.spawn(function()  
                while u43 do  
                    local v474 = u231.Position + Vector3.new(0, 5, 0)  
                    local v475 = #u44  
                    local v476 = os.clock()  
                    local v477, v478, v479 = ipairs(u44)  
  
                    while true do  
                        local v480  
  
                        v479, v480 = v477(v478, v479)  
  
                        if v479 == nil then  
                            break  
                        end  
  
                        local v481 = v480.PrimaryPart or v480:FindFirstChildWhichIsA('BasePart')  
  
                        if v481 and (v481:FindFirstChild('BodyPosition') and v481:FindFirstChild('BodyGyro')) then  
                            local v482 = (v479 - 1) * (math.pi * 2 / v475)  
                            local v483 = u46 * math.cos(v482)  
                            local v484 = u46 * math.sin(v482)  
                            local v485 = -5 + 5 * math.cos(v476 * u45 + v482)  
  
                            v481.BodyPosition.Position = v474 + Vector3.new(v483, v485, v484)  
                            v481.BodyGyro.CFrame = CFrame.new(v481.Position, v474) * CFrame.Angles(0, math.pi / 2, 0)  
                        end  
                    end  
  
                    _RunService.Heartbeat:Wait()  
                end  
            end)  
        else  
            if u47 then  
                task.cancel(u47)  
  
                u47 = nil  
            end  
  
            local v486, v487, v488 = ipairs(u44)  
  
            while true do  
                local v489  
  
                v488, v489 = v486(v487, v488)  
  
                if v488 == nil then  
                    break  
                end  
  
                local v490 = v489.PrimaryPart or v489:FindFirstChildWhichIsA('BasePart')  
  
                if v490 then  
                    if v490:FindFirstChild('BodyPosition') then  
                        v490:FindFirstChild('BodyPosition'):Destroy()  
                    end  
                    if v490:FindFirstChild('BodyGyro') then  
                        v490:FindFirstChild('BodyGyro'):Destroy()  
                    end  
  
                    v490:SetNetworkOwner(nil)  
                end  
            end  
  
            u44 = {}  
        end  
    end,  
})  
_ToyMod:CreateSlider({  
    Name = 'Jump Rope Speed',  
    Range = {1, 10},  
    Increment = 0.5,  
    CurrentValue = u45,  
    Flag = 'JumpRopeSpeed',  
    Callback = function(p491)  
        u45 = p491  
    end,  
})  
_ToyMod:CreateSlider({  
    Name = 'Jump Rope Radius',  
    Range = {5, 30},  
    Increment = 1,  
    CurrentValue = u46,  
    Flag = 'JumpRopeRadius',  
    Callback = function(p492)  
        u46 = p492  
    end,  
})  
_ToyMod:CreateSection('Giant Robot Mod')  
_ToyMod:CreateToggle({  
    Name = 'Enable Giant Robot',  
    CurrentValue = u48,  
    Flag = 'EnableRobot',  
    Callback = function(p493)  
        u48 = p493  
  
        if p493 then  
            u32 = false  
            u43 = false  
  
            if u41 then  
                task.cancel(u41)  
  
                u41 = nil  
            end  
            if u47 then  
                task.cancel(u47)  
  
                u47 = nil  
            end  
  
            u284()  
            u241()  
            u258()  
  
            u53 = task.spawn(function()  
                while u48 do  
                    local v494 = u231.Position + Vector3.new(0, u52, 0)  
                    local v495 = 5  
                    local v496 = Vector3.new(0, 1.5 * v495, 0)  
                    local v497 = Vector3.new(1.5 * v495, 0.5 * v495, 0)  
                    local v498 = Vector3.new(0.5 * v495, -1.5 * v495, 0)  
                    local v499 = math.sin(os.clock() * u50) * u51  
  
                    if u49.Torso then  
                        local _Torso = u49.Torso  
  
                        _Torso.BodyPosition.Position = v494  
                        _Torso.BodyGyro.CFrame = CFrame.new(_Torso.Position, u231.Position)  
                    end  
                    if u49.Head then  
                        local _Head = u49.Head  
                        local v502  
  
                        if u49.Torso then  
                            v502 = u49.Torso.Position or v494  
                        else  
                            v502 = v494  
                        end  
  
                        _Head.BodyPosition.Position = v502 + v496  
                        _Head.BodyGyro.CFrame = CFrame.new(_Head.Position, u231.Position)  
                    end  
                    if u49.LeftArm then  
                        local _LeftArm = u49.LeftArm  
                        local v504  
  
                        if u49.Torso then  
                            v504 = u49.Torso.Position or v494  
                        else  
                            v504 = v494  
                        end  
  
                        _LeftArm.BodyPosition.Position = v504 + Vector3.new(-v497.X, v497.Y + v499, v497.Z)  
                        _LeftArm.BodyGyro.CFrame = CFrame.new(_LeftArm.Position, u231.Position) * CFrame.Angles(0, 0, math.rad(-90))  
                    end  
                    if u49.RightArm then  
                        local _RightArm = u49.RightArm  
                        local v506  
  
                        if u49.Torso then  
                            v506 = u49.Torso.Position or v494  
                        else  
                            v506 = v494  
                        end  
  
                        _RightArm.BodyPosition.Position = v506 + Vector3.new(v497.X, v497.Y - v499, v497.Z)  
                        _RightArm.BodyGyro.CFrame = CFrame.new(_RightArm.Position, u231.Position) * CFrame.Angles(0, 0, math.rad(90))  
                    end  
                    if u49.LeftLeg then  
                        local _LeftLeg = u49.LeftLeg  
                        local v508  
  
                        if u49.Torso then  
                            v508 = u49.Torso.Position or v494  
                        else  
                            v508 = v494  
                        end  
  
                        _LeftLeg.BodyPosition.Position = v508 + Vector3.new(-v498.X, v498.Y, v498.Z)  
                        _LeftLeg.BodyGyro.CFrame = CFrame.new(_LeftLeg.Position, u231.Position)  
                    end  
                    if u49.RightLeg then  
                        local _RightLeg = u49.RightLeg  
  
                        if u49.Torso then  
                            v494 = u49.Torso.Position or v494  
                        end  
  
                        _RightLeg.BodyPosition.Position = v494 + Vector3.new(v498.X, v498.Y, v498.Z)  
                        _RightLeg.BodyGyro.CFrame = CFrame.new(_RightLeg.Position, u231.Position)  
                    end  
  
                    _RunService.Heartbeat:Wait()  
                end  
            end)  
        else  
            if u53 then  
                task.cancel(u53)  
  
                u53 = nil  
            end  
  
            local v510, v511, v512 = pairs(u49)  
  
            while true do  
                local v513  
  
                v512, v513 = v510(v511, v512)  
  
                if v512 == nil then  
                    break  
                end  
                if v513 then  
                    if v513:FindFirstChild('BodyPosition') then  
                        v513:FindFirstChild('BodyPosition'):Destroy()  
                    end  
                    if v513:FindFirstChild('BodyGyro') then  
                        v513:FindFirstChild('BodyGyro'):Destroy()  
                    end  
  
                    v513:SetNetworkOwner(nil)  
  
                    v513.CanCollide = true  
                end  
            end  
  
            local v514, v515, v516 = pairs(u49)  
  
            while true do  
                v516 = v514(v515, v516)  
  
                if v516 == nil then  
                    break  
                end  
  
                u49[v516] = nil  
            end  
        end  
    end,  
})  
_ToyMod:CreateSlider({  
    Name = 'Arm Movement Speed',  
    Range = {1, 10},  
    Increment = 0.5,  
    CurrentValue = u50,  
    Flag = 'ArmMovementSpeed',  
    Callback = function(p517)  
        u50 = p517  
    end,  
})  
_ToyMod:CreateSlider({  
    Name = 'Arm Movement Range',  
    Range = {1, 15},  
    Increment = 1,  
    CurrentValue = u51,  
    Flag = 'ArmMovementRange',  
    Callback = function(p518)  
        u51 = p518  
    end,  
})  
_ToyMod:CreateSlider({  
    Name = 'Robot Height',  
    Range = {5, 30},  
    Increment = 1,  
    CurrentValue = u52,  
    Flag = 'RobotHeight',  
    Callback = function(p519)  
        u52 = p519  
    end,  
})  
_ToyMod:CreateSection('Cloud Robot Mod')  
_ToyMod:CreateToggle({  
    Name = 'Enable Cloud Robot',  
    CurrentValue = u54,  
    Flag = 'EnableCloudRobot',  
    Callback = function(p520)  
        u54 = p520  
  
        if p520 then  
            u32 = false  
            u43 = false  
            u48 = false  
  
            if u41 then  
                task.cancel(u41)  
  
                u41 = nil  
            end  
            if u47 then  
                task.cancel(u47)  
  
                u47 = nil  
            end  
            if u53 then  
                task.cancel(u53)  
  
                u53 = nil  
            end  
  
            u284()  
            u241()  
            u275()  
  
            u59 = task.spawn(function()  
                while u54 do  
                    local v521 = u231.Position + Vector3.new(0, 10, 0)  
                    local v522 = u229.MoveDirection.Magnitude > 0.1  
                    local v523 = #u55.Body  
                    local v524, v525, v526 = ipairs(u55.Body)  
                    local v527 = 15  
                    local v528 = 5  
  
                    while true do  
                        local v529  
  
                        v526, v529 = v524(v525, v526)  
  
                        if v526 == nil then  
                            break  
                        end  
  
                        local v530 = os.clock() * 0.5 + v526 * (math.pi * 2 / v523)  
                        local v531 = v527 * math.cos(v530) + math.random(-2, 2)  
                        local v532 = v527 * math.sin(v530) + math.random(-2, 2)  
                        local v533 = v528 + math.sin(os.clock() * 2 + v526) * 1  
  
                        v529.BodyPosition.Position = v521 + Vector3.new(v531, v533, v532)  
                        v529.BodyGyro.CFrame = CFrame.new(v529.Position)  
                    end  
  
                    if v522 then  
                        u56 = u56 + _RunService.Heartbeat:Wait()  
  
                        local _ = u229.MoveDirection.X * 10  
                        local _ = u229.MoveDirection.Z * 10  
                        local v534 = math.atan2(u229.MoveDirection.Z, u229.MoveDirection.X)  
                        local v535 = {  
                            Vector3.new(u58 * math.sin(u56 * u57), 0, -u58 * math.cos(u56 * u57)),  
                            Vector3.new(u58 * math.sin(u56 * u57 + math.pi), 0, -u58 * math.cos(u56 * u57 + math.pi)),  
                            Vector3.new(u58 * math.cos(u56 * u57), 0, u58 * math.sin(u56 * u57)),  
                            Vector3.new(u58 * math.cos(u56 * u57 + math.pi), 0, u58 * math.sin(u56 * u57 + math.pi)),  
                        }  
  
                        if u55.LeftFrontLeg then  
                            local _LeftFrontLeg = u55.LeftFrontLeg  
                            local v537 = v521 + Vector3.new(0, -10, 0) + CFrame.Angles(0, v534, 0) * v535[1]  
  
                            _LeftFrontLeg.BodyPosition.Position = v537  
                            _LeftFrontLeg.BodyGyro.CFrame = CFrame.new(_LeftFrontLeg.Position, u231.Position)  
                        end  
                        if u55.RightFrontLeg then  
                            local _RightFrontLeg = u55.RightFrontLeg  
                            local v539 = v521 + Vector3.new(0, -10, 0) + CFrame.Angles(0, v534, 0) * v535[2]  
  
                            _RightFrontLeg.BodyPosition.Position = v539  
                            _RightFrontLeg.BodyGyro.CFrame = CFrame.new(_RightFrontLeg.Position, u231.Position)  
                        end  
                        if u55.LeftBackLeg then  
                            local _LeftBackLeg = u55.LeftBackLeg  
                            local v541 = v521 + Vector3.new(0, -10, 0) + CFrame.Angles(0, v534, 0) * v535[3]  
  
                            _LeftBackLeg.BodyPosition.Position = v541  
                            _LeftBackLeg.BodyGyro.CFrame = CFrame.new(_LeftBackLeg.Position, u231.Position)  
                        end  
                        if u55.RightBackLeg then  
                            local _RightBackLeg = u55.RightBackLeg  
                            local v543 = v521 + Vector3.new(0, -10, 0) + CFrame.Angles(0, v534, 0) * v535[4]  
  
                            _RightBackLeg.BodyPosition.Position = v543  
                            _RightBackLeg.BodyGyro.CFrame = CFrame.new(_RightBackLeg.Position, u231.Position)  
                        end  
                    else  
                        local v544 = Vector3.new(5, -10, 5)  
  
                        if u55.LeftFrontLeg then  
                            u55.LeftFrontLeg.BodyPosition.Position = v521 + Vector3.new(-v544.X, v544.Y, -v544.Z)  
                        end  
                        if u55.RightFrontLeg then  
                            u55.RightFrontLeg.BodyPosition.Position = v521 + Vector3.new(v544.X, v544.Y, -v544.Z)  
                        end  
                        if u55.LeftBackLeg then  
                            u55.LeftBackLeg.BodyPosition.Position = v521 + Vector3.new(-v544.X, v544.Y, v544.Z)  
                        end  
                        if u55.RightBackLeg then  
                            u55.RightBackLeg.BodyPosition.Position = v521 + Vector3.new(v544.X, v544.Y, v544.Z)  
                        end  
                    end  
  
                    _RunService.Heartbeat:Wait()  
                end  
            end)  
        else  
            if u59 then  
                task.cancel(u59)  
  
                u59 = nil  
            end  
  
            local v545, v546, v547 = pairs(u55.Body)  
  
            while true do  
                local v548  
  
                v547, v548 = v545(v546, v547)  
  
                if v547 == nil then  
                    break  
                end  
                if v548 and v548:FindFirstChild('BodyPosition') then  
                    v548:FindFirstChild('BodyPosition'):Destroy()  
                end  
                if v548 and v548:FindFirstChild('BodyGyro') then  
                    v548:FindFirstChild('BodyGyro'):Destroy()  
                end  
                if v548 then  
                    v548:SetNetworkOwner(nil)  
  
                    v548.CanCollide = true  
                end  
            end  
  
            local v549, v550, v551 = pairs({  
                u55.LeftFrontLeg,  
                u55.RightFrontLeg,  
                u55.LeftBackLeg,  
                u55.RightBackLeg,  
            })  
  
            while true do  
                local v552  
  
                v551, v552 = v549(v550, v551)  
  
                if v551 == nil then  
                    break  
                end  
                if v552 and v552:FindFirstChild('BodyPosition') then  
                    v552:FindFirstChild('BodyPosition'):Destroy()  
                end  
                if v552 and v552:FindFirstChild('BodyGyro') then  
                    v552:FindFirstChild('BodyGyro'):Destroy()  
                end  
                if v552 then  
                    v552:SetNetworkOwner(nil)  
  
                    v552.CanCollide = true  
                end  
            end  
  
            local v553, v554, v555 = pairs(u55)  
  
            while true do  
                local v556  
  
                v555, v556 = v553(v554, v555)  
  
                if v555 == nil then  
                    break  
                end  
                if v555 == 'Body' then  
                    u55[v555] = {}  
                else  
                    u55[v555] = nil  
                end  
            end  
        end  
    end,  
})  
_ToyMod:CreateSlider({  
    Name = 'Leg Movement Speed',  
    Range = {1, 20},  
    Increment = 0.5,  
    CurrentValue = u57,  
    Flag = 'LegMovementSpeed',  
    Callback = function(p557)  
        u57 = p557  
    end,  
})  
_ToyMod:CreateSlider({  
    Name = 'Leg Movement Range',  
    Range = {1, 10},  
    Increment = 0.5,  
    CurrentValue = u58,  
    Flag = 'LegMovementRange',  
    Callback = function(p558)  
        u58 = p558  
    end,  
})  
  
local _Line = v223:CreateTab('Line', 4483345998)  
  
_Line:CreateSection('Server lag')  
_Line:CreateToggle({  
    Name = "Conqueror's Haki (Shanks)",  
    CurrentValue = false,  
    Flag = 'LagServer',  
    Callback = function(p560)  
        u60 = p560  
  
        if u60 then  
            coroutine.wrap(function()  
                while u60 do  
                    local _Part = workspace:FindFirstChildOfClass('Part')  
  
                    if _Part then  
                        u179(_Part, 1000)  
                    end  
  
                    task.wait(0.1)  
                end  
            end)()  
        end  
    end,  
})  
_Line:CreateToggle({  
    Name = 'Lag Server (PING 999999999)',  
    CurrentValue = false,  
    Flag = 'LagServerExtreme',  
    Callback = function(p562)  
        u62 = p562  
  
        if u62 then  
            coroutine.wrap(function()  
                while u62 do  
                    local _Part2 = workspace:FindFirstChildOfClass('Part')  
  
                    if _Part2 then  
                        u179(_Part2, 4545454545)  
                    end  
  
                    task.wait(1)  
                end  
            end)()  
        end  
    end,  
})  
_Line:CreateSection('Crazy Line')  
_Line:CreateToggle({  
    Name = 'Crazy Line',  
    CurrentValue = false,  
    Flag = 'EnableCrazyline',  
    Callback = function(p564)  
        if p564 then  
            u61 = true  
            u66 = false  
            u65 = task.spawn(function()  
                while u61 do  
                    local v565 = u228  
                    local v566, v567, v568 = pairs(v565:GetPlayers())  
  
                    while true do  
                        local v569  
  
                        v568, v569 = v566(v567, v568)  
  
                        if v568 == nil then  
                            break  
                        end  
                        if v569 ~= _LocalPlayer and v569.Character and v569.Character:FindFirstChild('HumanoidRootPart') then  
                            _ReplicatedStorage.GrabEvents.CreateGrabLine:FireServer(v569.Character.HumanoidRootPart, CFrame.new(0, 0, -1))  
                            task.wait(0.01)  
                        end  
                    end  
  
                    task.wait(0.05)  
                end  
            end)  
        else  
            u61 = false  
            u66 = true  
  
            if u65 then  
                task.cancel(u65)  
  
                u65 = nil  
            end  
  
            local v570 = u228  
            local v571, v572, v573 = pairs(v570:GetPlayers())  
  
            while true do  
                local v574  
  
                v573, v574 = v571(v572, v573)  
  
                if v573 == nil then  
                    break  
                end  
                if v574 ~= _LocalPlayer and v574.Character and v574.Character:FindFirstChild('HumanoidRootPart') then  
                    _ReplicatedStorage2.GrabEvents.CreateGrabLine:FireServer(v574.Character.HumanoidRootPart, CFrame.new(0, 0, -1))  
                    task.wait(0.01)  
                end  
            end  
  
            task.wait(0.05)  
        end  
    end,  
})  
_Line:CreateToggle({  
    Name = 'RGB',  
    CurrentValue = false,  
    Flag = 'RGB',  
    Callback = function(p575)  
        u63 = p575  
  
        if u63 then  
            coroutine.wrap(function()  
                local v576 = _UpdateLineColorsEvent  
  
                while u63 do  
                    local v577 = Color3.new(math.random(), math.random(), math.random())  
                    local v578 = {  
                        ColorSequence.new({  
                            ColorSequenceKeypoint.new(0, v577),  
                            ColorSequenceKeypoint.new(1, v577),  
                        }),  
                        v577,  
                        v577,  
                        v577,  
                        v577,  
                        v577,  
                        v577,  
                        v577,  
                        v577,  
                        v577,  
                    }  
  
                    v576:FireServer(unpack(v578))  
                    task.wait(0.1)  
                end  
            end)()  
        end  
    end,  
})  
  
local _Aura = v223:CreateTab('Aura', 4483345998)  
  
_Aura:CreateSection('Aura Mod')  
_Aura:CreateToggle({  
    Name = 'Grab Aura',  
    CurrentValue = false,  
    Flag = 'GrabAura',  
    Callback = function(p580)  
        if p580 then  
            u68 = coroutine.create(function()  
                while true do  
                    if _LocalPlayer.Character and _LocalPlayer.Character:FindFirstChild('HumanoidRootPart') then  
                        local v581 = u101(_LocalPlayer.Character.HumanoidRootPart, u67)  
                        local v582, v583, v584 = pairs(v581)  
  
                        while true do  
                            local u585  
  
                            v584, u585 = v582(v583, v584)  
  
                            if v584 == nil then  
                                break  
                            end  
  
                            coroutine.wrap(function()  
                                local _Character2 = u585.Character  
                                local v587 = _Character2:FindFirstChild('Torso') or _Character2:FindFirstChild('HumanoidRootPart')  
  
                                if v587 then  
                                    u230:FireServer(v587, _Character2.HumanoidRootPart.CFrame)  
  
                                    local _BodyVelocity4 = Instance.new('BodyVelocity')  
  
                                    _BodyVelocity4.Parent = v587  
                                    _BodyVelocity4.Velocity = Vector3.zero  
                                    _BodyVelocity4.MaxForce = Vector3.new(math.huge, math.huge, math.huge)  
  
                                    _Debris:AddItem(_BodyVelocity4, 0.1)  
                                end  
                            end)()  
                        end  
                    end  
  
                    task.wait(0.1)  
                end  
            end)  
  
            coroutine.resume(u68)  
        elseif u68 then  
            coroutine.close(u68)  
  
            u68 = nil  
        end  
    end,  
})  
_Aura:CreateToggle({  
    Name = 'Spin Aura',  
    CurrentValue = false,  
    Flag = 'SpinAura',  
    Callback = function(p589)  
        if p589 then  
            u69 = coroutine.create(function()  
                while true do  
                    if _LocalPlayer.Character and _LocalPlayer.Character:FindFirstChild('HumanoidRootPart') then  
                        local v590 = u101(_LocalPlayer.Character.HumanoidRootPart, u67)  
                        local v591, v592, v593 = pairs(v590)  
  
                        while true do  
                            local u594  
  
                            v593, u594 = v591(v592, v593)  
  
                            if v593 == nil then  
                                break  
                            end  
  
                            coroutine.wrap(function()  
                                local _Character3 = u594.Character  
                                local v596 = _Character3:FindFirstChild('Torso') or _Character3:FindFirstChild('HumanoidRootPart')  
  
                                if v596 then  
                                    local _BodyAngularVelocity2 = Instance.new('BodyAngularVelocity')  
  
                                    _BodyAngularVelocity2.Parent = v596  
                                    _BodyAngularVelocity2.AngularVelocity = Vector3.new(0, 10, 0)  
                                    _BodyAngularVelocity2.MaxTorque = Vector3.new(0, math.huge, 0)  
  
                                    _Debris:AddItem(_BodyAngularVelocity2, 0.1)  
                                end  
                            end)()  
                        end  
                    end  
  
                    task.wait(0.1)  
                end  
            end)  
  
            coroutine.resume(u69)  
        elseif u69 then  
            coroutine.close(u69)  
  
            u69 = nil  
        end  
    end,  
})  
_Aura:CreateToggle({  
    Name = 'Fling Aura',  
    CurrentValue = false,  
    Flag = 'FlingAura',  
    Callback = function(p598)  
        if p598 then  
            u70 = coroutine.create(function()  
                while true do  
                    if _LocalPlayer.Character and _LocalPlayer.Character:FindFirstChild('HumanoidRootPart') then  
                        local _HumanoidRootPart = _LocalPlayer.Character.HumanoidRootPart  
                        local v600 = u101(_HumanoidRootPart, u67)  
                        local v601, v602, v603 = pairs(v600)  
  
                        while true do  
                            local u604  
  
                            v603, u604 = v601(v602, v603)  
  
                            if v603 == nil then  
                                break  
                            end  
  
                            coroutine.wrap(function()  
                                local _Character4 = u604.Character  
                                local v606 = _Character4:FindFirstChild('Torso') or _Character4:FindFirstChild('HumanoidRootPart')  
  
                                if v606 then  
                                    local _BodyVelocity5 = Instance.new('BodyVelocity')  
  
                                    _BodyVelocity5.Parent = v606  
                                    _BodyVelocity5.Velocity = (v606.Position - _HumanoidRootPart.Position).unit * 1000  
                                    _BodyVelocity5.MaxForce = Vector3.new(math.huge, math.huge, math.huge)  
  
                                    _Debris:AddItem(_BodyVelocity5, 0.1)  
                                end  
                            end)()  
                        end  
                    end  
  
                    task.wait(0.1)  
                end  
            end)  
  
            coroutine.resume(u70)  
        elseif u70 then  
            coroutine.close(u70)  
  
            u70 = nil  
        end  
    end,  
})  
_Aura:CreateToggle({  
    Name = 'Sink Aura',  
    CurrentValue = false,  
    Flag = 'SinkAura',  
    Callback = function(p608)  
        if p608 then  
            u71 = coroutine.create(function()  
                while true do  
                    if _LocalPlayer.Character and _LocalPlayer.Character:FindFirstChild('HumanoidRootPart') then  
                        local v609 = u101(_LocalPlayer.Character.HumanoidRootPart, u67)  
                        local v610, v611, v612 = pairs(v609)  
  
                        while true do  
                            local u613  
  
                            v612, u613 = v610(v611, v612)  
  
                            if v612 == nil then  
                                break  
                            end  
  
                            coroutine.wrap(function()  
                                local _Character5 = u613.Character  
                                local v615 = _Character5:FindFirstChild('Torso') or _Character5:FindFirstChild('HumanoidRootPart')  
  
                                if v615 then  
                                    local _BodyVelocity6 = Instance.new('BodyVelocity')  
  
                                    _BodyVelocity6.Parent = v615  
                                    _BodyVelocity6.Velocity = Vector3.new(0, -100, 0)  
                                    _BodyVelocity6.MaxForce = Vector3.new(math.huge, math.huge, math.huge)  
  
                                    _Debris:AddItem(_BodyVelocity6, 0.1)  
                                end  
                            end)()  
                        end  
                    end  
  
                    task.wait(0.1)  
                end  
            end)  
  
            coroutine.resume(u71)  
        elseif u71 then  
            coroutine.close(u71)  
  
            u71 = nil  
        end  
    end,  
})  
_Aura:CreateToggle({  
    Name = 'Move Up/Down Aura',  
    CurrentValue = false,  
    Flag = 'MoveUpDownAura',  
    Callback = function(p617)  
        if p617 then  
            u72 = coroutine.create(function()  
                while true do  
                    if _LocalPlayer.Character and _LocalPlayer.Character:FindFirstChild('HumanoidRootPart') then  
                        local v618 = u101(_LocalPlayer.Character.HumanoidRootPart, u67)  
                        local v619, v620, v621 = pairs(v618)  
  
                        while true do  
                            local u622  
  
                            v621, u622 = v619(v620, v621)  
  
                            if v621 == nil then  
                                break  
                            end  
  
                            coroutine.wrap(function()  
                                local _Character6 = u622.Character  
                                local v624 = _Character6:FindFirstChild('Torso') or _Character6:FindFirstChild('HumanoidRootPart')  
  
                                if v624 then  
                                    local _BodyVelocity7 = Instance.new('BodyVelocity')  
  
                                    _BodyVelocity7.Parent = v624  
                                    _BodyVelocity7.Velocity = Vector3.new(0, math.random(50, 100), 0)  
                                    _BodyVelocity7.MaxForce = Vector3.new(math.huge, math.huge, math.huge)  
  
                                    _Debris:AddItem(_BodyVelocity7, 0.1)  
                                end  
                            end)()  
                        end  
                    end  
  
                    task.wait(0.1)  
                end  
            end)  
  
            coroutine.resume(u72)  
        elseif u72 then  
            coroutine.close(u72)  
  
            u72 = nil  
        end  
    end,  
})  
_Aura:CreateToggle({  
    Name = 'Chaos Aura',  
    CurrentValue = false,  
    Flag = 'ChaosAura',  
    Callback = function(p626)  
        if p626 then  
            u73 = coroutine.create(function()  
                while true do  
                    if _LocalPlayer.Character and _LocalPlayer.Character:FindFirstChild('HumanoidRootPart') then  
                        local v627 = u101(_LocalPlayer.Character.HumanoidRootPart, u67)  
                        local v628, v629, v630 = pairs(v627)  
  
                        while true do  
                            local u631  
  
                            v630, u631 = v628(v629, v630)  
  
                            if v630 == nil then  
                                break  
                            end  
  
                            coroutine.wrap(function()  
                                local _Character7 = u631.Character  
                                local v633 = _Character7:FindFirstChild('Torso') or _Character7:FindFirstChild('HumanoidRootPart')  
  
                                if v633 then  
                                    local _BodyVelocity8 = Instance.new('BodyVelocity')  
  
                                    _BodyVelocity8.Parent = v633  
                                    _BodyVelocity8.Velocity = Vector3.new(math.random(-1000, 1000), math.random(-1000, 1000), math.random(-1000, 1000))  
                                    _BodyVelocity8.MaxForce = Vector3.new(math.huge, math.huge, math.huge)  
  
                                    _Debris:AddItem(_BodyVelocity8, 0.1)  
                                end  
                            end)()  
                        end  
                    end  
  
                    task.wait(0.1)  
                end  
            end)  
  
            coroutine.resume(u73)  
        elseif u73 then  
            coroutine.close(u73)  
  
            u73 = nil  
        end  
    end,  
})  
_Aura:CreateToggle({  
    Name = 'ByeBye Aura',  
    CurrentValue = false,  
    Flag = 'SkyFlingAura',  
    Callback = function(p635)  
        if p635 then  
            u74 = coroutine.create(function()  
                while true do  
                    if _LocalPlayer.Character and _LocalPlayer.Character:FindFirstChild('HumanoidRootPart') then  
                        local v636 = u101(_LocalPlayer.Character.HumanoidRootPart, u67)  
                        local v637, v638, v639 = pairs(v636)  
  
                        while true do  
                            local u640  
  
                            v639, u640 = v637(v638, v639)  
  
                            if v639 == nil then  
                                break  
                            end  
  
                            coroutine.wrap(function()  
                                local _Character8 = u640.Character  
                                local v642 = _Character8:FindFirstChild('Torso') or _Character8:FindFirstChild('HumanoidRootPart')  
  
                                if v642 then  
                                    local _BodyVelocity9 = Instance.new('BodyVelocity')  
  
                                    _BodyVelocity9.Parent = v642  
                                    _BodyVelocity9.Velocity = Vector3.new(0, 999999, 0)  
                                    _BodyVelocity9.MaxForce = Vector3.new(99999999, 99999999, 99999999)  
  
                                    _Debris:AddItem(_BodyVelocity9, 0.1)  
                                end  
                            end)()  
                        end  
                    end  
  
                    task.wait(0.1)  
                end  
            end)  
  
            coroutine.resume(u74)  
        elseif u74 then  
            coroutine.close(u74)  
  
            u74 = nil  
        end  
    end,  
})  
  
local _Player = v223:CreateTab('Player', 4483345998)  
  
_Player:CreateSection('Player Mod')  
  
local u645 = 0  
local u646 = false  
  
game:GetService('RunService').Heartbeat:Connect(function()  
    if u646 then  
        if _LocalPlayer2.Character and (_LocalPlayer2.Character:FindFirstChild('HumanoidRootPart') and _LocalPlayer2.Character:FindFirstChild('Humanoid')) then  
            local _HumanoidRootPart2 = _LocalPlayer2.Character:WaitForChild('HumanoidRootPart')  
  
            _HumanoidRootPart2.CFrame = _HumanoidRootPart2.CFrame + _LocalPlayer2.Character.Humanoid.MoveDirection * (u645 / 10)  
        end  
    elseif _LocalPlayer2.Character and _LocalPlayer2.Character:FindFirstChild('Humanoid') then  
        _LocalPlayer2.Character.Humanoid.WalkSpeed = 16  
    end  
end)  
_Player:CreateToggle({  
    Name = 'WalkSpeed Mod',  
    Default = false,  
    Callback = function(p648)  
        u646 = p648  
    end,  
})  
_Player:CreateSlider({  
    Name = 'WalkSpeed',  
    Range = {1, 200},  
    Increment = 1,  
    CurrentValue = u645,  
    Callback = function(p649)  
        u645 = p649  
    end,  
})  
_Player:CreateToggle({  
    Name = 'JumpPower Mod',  
    CurrentValue = false,  
    Callback = function(p650)  
        if p650 then  
            if _LocalPlayer2.Character and _LocalPlayer2.Character:FindFirstChild('Humanoid') then  
                _LocalPlayer2.Character.Humanoid.JumpPower = u19.jps  
            end  
        elseif _LocalPlayer2.Character and _LocalPlayer2.Character:FindFirstChild('Humanoid') then  
            _LocalPlayer2.Character.Humanoid.JumpPower = 24  
        end  
    end,  
})  
_Player:CreateSlider({  
    Name = 'JumpPower',  
    Range = {1, 1000},  
    Increment = 10,  
    CurrentValue = u19.jps,  
    Callback = function(p651)  
        u19.jps = p651  
  
        if _LocalPlayer2.Character and _LocalPlayer2.Character:FindFirstChild('Humanoid') then  
            _LocalPlayer2.Character.Humanoid.JumpPower = u19.jps  
        end  
    end,  
})  
_Player:CreateToggle({  
    Name = 'Gravity Mod',  
    CurrentValue = false,  
    Callback = function(p652)  
        if p652 then  
            game.Workspace.Gravity = u19.Gr  
        else  
            game.Workspace.Gravity = u19.def  
        end  
    end,  
})  
_Player:CreateSlider({  
    Name = 'Gravity',  
    Range = {0, 1000},  
    Increment = 1,  
    CurrentValue = u19.def,  
    Callback = function(p653)  
        u19.Gr = p653  
    end,  
})  
  
local _Misc = v223:CreateTab('Misc', 4483345998)  
  
_Misc:CreateSection('Crazy All Mod')  
  
local u655 = false  
  
_Misc:CreateToggle({  
    Name = 'Crazy All',  
    CurrentValue = false,  
    Flag = 'CrazyAll',  
    Callback = function(p656)  
        u655 = p656  
  
        if p656 then  
            local u657 = 1000  
  
            u68 = coroutine.create(function()  
                while u655 do  
                    if _LocalPlayer.Character and _LocalPlayer.Character:FindFirstChild('HumanoidRootPart') then  
                        local v658 = u101(_LocalPlayer.Character.HumanoidRootPart, u657)  
                        local v659, v660, v661 = pairs(v658)  
  
                        while true do  
                            local u662  
  
                            v661, u662 = v659(v660, v661)  
  
                            if v661 == nil then  
                                break  
                            end  
  
                            coroutine.wrap(function()  
                                local _Character9 = u662.Character  
                                local v664 = _Character9:FindFirstChild('Torso') or _Character9:FindFirstChild('HumanoidRootPart')  
  
                                if v664 then  
                                    u230:FireServer(v664, _Character9.HumanoidRootPart.CFrame)  
  
                                    local _BodyVelocity10 = Instance.new('BodyVelocity')  
  
                                    _BodyVelocity10.Parent = v664  
                                    _BodyVelocity10.Velocity = Vector3.zero  
                                    _BodyVelocity10.MaxForce = Vector3.new(math.huge, math.huge, math.huge)  
  
                                    _Debris:AddItem(_BodyVelocity10, 0.1)  
                                end  
                            end)()  
                        end  
                    end  
  
                    task.wait(0.1)  
                end  
            end)  
  
            coroutine.resume(u68)  
  
            u72 = coroutine.create(function()  
                while u655 do  
                    if _LocalPlayer.Character and _LocalPlayer.Character:FindFirstChild('HumanoidRootPart') then  
                        local v666 = u101(_LocalPlayer.Character.HumanoidRootPart, u657)  
                        local v667, v668, v669 = pairs(v666)  
  
                        while true do  
                            local u670  
  
                            v669, u670 = v667(v668, v669)  
  
                            if v669 == nil then  
                                break  
                            end  
  
                            coroutine.wrap(function()  
                                local _Character10 = u670.Character  
                                local v672 = _Character10:FindFirstChild('Torso') or _Character10:FindFirstChild('HumanoidRootPart')  
  
                                if v672 then  
                                    local _BodyVelocity11 = Instance.new('BodyVelocity')  
  
                                    _BodyVelocity11.Parent = v672  
                                    _BodyVelocity11.Velocity = Vector3.new(0, math.random(50, 100), 0)  
                                    _BodyVelocity11.MaxForce = Vector3.new(math.huge, math.huge, math.huge)  
  
                                    _Debris:AddItem(_BodyVelocity11, 0.1)  
                                end  
                            end)()  
                        end  
                    end  
  
                    task.wait(0.1)  
                end  
            end)  
  
            coroutine.resume(u72)  
  
            teleportCoroutine = coroutine.create(function()  
                while u655 do  
                    local v674 = u228:GetPlayers()  
                    local v675, v676, v677 = pairs(v674)  
                    local v678 = {}  
  
                    while true do  
                        local v679  
  
                        v677, v679 = v675(v676, v677)  
  
                        if v677 == nil then  
                            break  
                        end  
                        if v679 ~= _LocalPlayer and v679.Character and v679.Character:FindFirstChild('HumanoidRootPart') then  
                            table.insert(v678, v679)  
                        end  
                    end  
  
                    if #v678 > 0 then  
                        local v680, v681, v682 = ipairs(v678)  
  
                        while true do  
                            local v683  
  
                            v682, v683 = v680(v681, v682)  
  
                            if v682 == nil then  
                                break  
                            end  
  
                            local _HumanoidRootPart3 = v683.Character.HumanoidRootPart  
                            local v685, v686 = pcall(function()  
                                _LocalPlayer.Character.HumanoidRootPart.CFrame = _HumanoidRootPart3.CFrame + Vector3.new(5, 5, 5)  
                            end)  
  
                            if not v685 then  
                                warn('Teleport failed: ' .. tostring(v686))  
                            end  
  
                            task.wait(0.3)  
  
                            if not u655 then  
                                break  
                            end  
                        end  
                    end  
  
                    task.wait(0.1)  
                end  
            end)  
  
            coroutine.resume(teleportCoroutine)  
        else  
            if u68 then  
                coroutine.close(u68)  
  
                u68 = nil  
            end  
            if u72 then  
                coroutine.close(u72)  
  
                u72 = nil  
            end  
            if teleportCoroutine then  
                coroutine.close(teleportCoroutine)  
  
                teleportCoroutine = nil  
            end  
        end  
    end,  
})  
_Misc:CreateSection('Anti-Kick Mod')  
_Misc:CreateToggle({  
    Name = 'ANTI KICK DESTROY',  
    CurrentValue = false,  
    Flag = 'AntikickMod',  
    Callback = function(p687)  
        if p687 then  
            if not u81 then  
                u81 = true  
                u82 = coroutine.create(u196)  
  
                coroutine.resume(u82)  
            end  
        elseif u81 then  
            u81 = false  
        end  
    end,  
})  
  
local _LoopPlayer = v223:CreateTab('Loop Player', 4483345998)  
  
_LoopPlayer:CreateSection('Targeted Player')  
_LoopPlayer:CreateInput({  
    Name = 'Target Player Name',  
    CurrentValue = '',  
    PlaceholderText = 'Enter Username or DisplayName',  
    RemoveTextAfterFocusLost = false,  
    Flag = 'PlayerNameInput',  
    Callback = function(p689)  
        u79 = p689:lower()  
        u75 = nil  
  
        if u79 ~= '' then  
            local v690 = u228:GetPlayers()  
            local v691, v692, v693 = pairs(v690)  
  
            while true do  
                local v694  
  
                v693, v694 = v691(v692, v693)  
  
                if v693 == nil then  
                    break  
                end  
                if v694 ~= _LocalPlayer then  
                    local v695 = v694.Name:lower():find(u79, 1, true)  
                    local v696 = v694.DisplayName:lower():find(u79, 1, true)  
  
                    if v695 == 1 or v696 == 1 then  
                        u75 = v694  
  
                        break  
                    end  
                end  
            end  
  
            if not u75 then  
                local v697, v698, v699 = pairs(v690)  
  
                while true do  
                    local v700  
  
                    v699, v700 = v697(v698, v699)  
  
                    if v699 == nil then  
                        break  
                    end  
                    if v700 ~= _LocalPlayer and (v700.Name:lower():find(u79, 1, false) or v700.DisplayName:lower():find(u79, 1, false)) then  
                        u75 = v700  
  
                        break  
                    end  
                end  
            end  
        end  
    end,  
})  
_LoopPlayer:CreateToggle({  
    Name = 'Loop ByeBye',  
    CurrentValue = false,  
    Flag = 'EnableLoopActions',  
    Callback = function(p701)  
        u76 = p701  
  
        if p701 then  
            if not (u75 and u75.Character) then  
                warn('\u{5bfe}\u{8c61}\u{30d7}\u{30ec}\u{30a4}\u{30e4}\u{30fc}\u{304c}\u{9078}\u{629e}\u{3055}\u{308c}\u{3066}\u{3044}\u{306a}\u{3044}\u{304b}\u{3001}\u{30ad}\u{30e3}\u{30e9}\u{30af}\u{30bf}\u{30fc}\u{304c}\u{898b}\u{3064}\u{304b}\u{308a}\u{307e}\u{305b}\u{3093}\u{3002}')  
  
                u76 = false  
  
                return  
            end  
  
            u78 = u231.CFrame  
            u80 = coroutine.create(function()  
                while u76 do  
                    local _Character11 = u75.Character  
                    local v703  
  
                    if _Character11 then  
                        v703 = _Character11:FindFirstChild('Torso') or _Character11:FindFirstChild('HumanoidRootPart')  
                    else  
                        v703 = _Character11  
                    end  
                    if v703 then  
                        local _BodyVelocity12 = Instance.new('BodyVelocity')  
  
                        _BodyVelocity12.Parent = v703  
                        _BodyVelocity12.Velocity = Vector3.new(0, 999999, 0)  
                        _BodyVelocity12.MaxForce = Vector3.new(99999999, 99999999, 99999999)  
  
                        _Debris:AddItem(_BodyVelocity12, 0.1)  
                        u230:FireServer(v703, _Character11.HumanoidRootPart.CFrame)  
  
                        local _BodyVelocity13 = Instance.new('BodyVelocity')  
  
                        _BodyVelocity13.Parent = v703  
                        _BodyVelocity13.Velocity = Vector3.zero  
                        _BodyVelocity13.MaxForce = Vector3.new(math.huge, math.huge, math.huge)  
  
                        _Debris:AddItem(_BodyVelocity13, 0.1)  
                    end  
  
                    task.wait(0.1)  
                end  
            end)  
  
            coroutine.resume(u80)  
  
            u77 = coroutine.create(function()  
                while u76 do  
                    local _Character12 = u75.Character  
  
                    if _Character12 then  
                        _Character12 = _Character12:FindFirstChild('Torso') or _Character12:FindFirstChild('HumanoidRootPart')  
                    end  
                    if _Character12 then  
                        u231.CFrame = _Character12.CFrame * CFrame.new(0, 5, 5)  
  
                        task.wait(1)  
  
                        u231.CFrame = u78  
                    end  
  
                    task.wait(2)  
                end  
            end)  
  
            coroutine.resume(u77)  
        else  
            if u77 then  
                coroutine.close(u77)  
  
                u77 = nil  
            end  
            if u80 then  
                coroutine.close(u80)  
  
                u80 = nil  
            end  
  
            u75 = nil  
        end  
    end,  
})  
_Workspace.ChildAdded:Connect(function(p707)  
    if p707.Name == 'GrabParts' then  
        if u15['Kill Grab'] then  
            u104(p707)  
        end  
        if u15['Sky Grab'] then  
            u108(p707)  
        end  
        if u15['Spin Grab'] then  
            u116(p707)  
        end  
        if u15['Teleport Up'] then  
            u141(p707, 'up')  
        end  
        if u15['Teleport Down'] then  
            u141(p707, 'down')  
        end  
        if u15['Chaos Grab'] then  
            u122(p707, function()  
                return u15['Chaos Grab']  
            end)  
        end  
        if u15['Supersonic Grab'] then  
            u126(p707)  
        end  
        if u15['Freeze Grab'] then  
            u130(p707)  
        end  
        if u15['Noclip Grab'] then  
            u137(p707)  
        end  
    end  
end)  
_Workspace.DescendantAdded:Connect(function(p708)  
    if p708:IsA('Model') and p708.Name == 'FireworkSparkler' then  
        task.wait(0.1)  
  
        if u20 and not u23 then  
            u157()  
        end  
    elseif p708:IsA('Model') and p708.Name == u31 then  
        if u32 or (u48 or u54) then  
            u284()  
  
            if u48 then  
                u258()  
            end  
            if u54 then  
                u275()  
            end  
        end  
    elseif p708:IsA('Model') and (p708.Name == u42 and (u43 or (u48 or u54))) then  
        task.wait(0.1)  
        u241()  
  
        if u48 then  
            u258()  
        end  
        if u54 then  
            u275()  
        end  
    end  
end)  
_Workspace.DescendantRemoving:Connect(function(p709)  
    if p709:IsA('Model') and p709.Name == 'FireworkSparkler' then  
        task.wait(0.1)  
  
        if u20 and not u23 then  
            u157()  
        end  
    elseif p709:IsA('Model') and p709.Name == u31 then  
        if u32 or (u48 or u54) then  
            u284()  
  
            if u48 then  
                u258()  
            end  
            if u54 then  
                u275()  
            end  
        end  
    elseif p709:IsA('Model') and (p709.Name == u42 and (u43 or (u48 or u54))) then  
        task.wait(0.1)  
        u241()  
  
        if u48 then  
            u258()  
        end  
        if u54 then  
            u275()  
        end  
    end  
end)  
