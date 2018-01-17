distribution function
DOTA_UNIT_ORDERS
ExecuteOrderFromTable
local newOrder = {
 		UnitIndex = yourNPC:entindex(), 
 		OrderType = DOTA_UNIT_ORDER_ATTACK_MOVE,
 		TargetIndex = entToAttack:entindex(), --Optional.  Only used when targeting units
 		AbilityIndex = 0, --Optional.  Only used when casting abilities
 		Position = nil, --Optional.  Only used when targeting the ground
 		Queue = 0 --Optional.  Used for queueing up abilities
 	}

CastAbilityImmediately
CastAbilityNoTarget
CastAbilityOnPosition
CastAbilityOnTarget
CastAbilityToggle

addition
Say( player, message, teamOnly )

maybe useful func
ExecuteOrderFromTable( table )

feature (A,B)
self feature

target feature

health hero:GetHealth() hero:GetMaxHealth()

如何处理分身 召唤影响


# unit action
* move
* attack
* stop
# ability action
# item action

reforcement

