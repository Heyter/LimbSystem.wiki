## sv_limb.lua

-- # A function to take damage a player's limb.
`function Limb:TakeDamage(player, hitGroup, dmgInfo)`

-- # A function to reset a player's limb data.
`function Limb:ResetLimbData(player)`

-- # A function to set bleeding player data.
`function Limb:SetBleedingData(player, hitGroup, amount, bIsTick)`

-- # A function to get a player's limb health.
`function Limb:GetHealth(player, hitGroup, asFraction)`

-- # A function to get a limb's name.
`function Limb:GetName(hitGroup)`

-- # A function to get a player's broken limb.
`function Limb:IsBroken(player, hitGroup)`

-- # A function to get a player's bleeding limb.
`function Limb:IsBleeding(player, hitGroup)`

-- # A function to set a player's broken limb.
`function Limb:SetBroken(player, hitGroup, bBroken)`

-- # A function to set a player's bleeding limb.
`function Limb:SetBleeding(player, hitGroup, bBleeding)`

-- A function to get the local player's limb percentage health.
`function Limb:GetHealthPercentage(player, hitGroup, health)`

-- # A function to get the max health.
`function Limb:GetMaxHealth(hitgroup)`

-- # A function to get scale damage.
`function Limb:GetScaleDamage(hitgroup)`

-- # A function to add/take a player's health limb.
`function Limb:SetHealth(player, hitGroup, damage)`

-- # A function to heal a player's body.
`function Limb:HealBody(player, amount)`

-- # A function when a player's lock info is needed.
`function Limb:GetLockTime(player, time)`

-- # A function when a player's unlock info is needed.
`function Limb:GetUnlockTime(player, time)`

-- # A function to get limb data.
`function Limb:Data()`

-- # A function to get limb a player data.
`function playerMeta:LimbData()`


## Example
`Limb:SetHealth(player, HITGROUP_HEAD, 10) -- Decrease health limb`

`Limb:SetHealth(player, HITGROUP_HEAD, -10) -- Increase health limb`