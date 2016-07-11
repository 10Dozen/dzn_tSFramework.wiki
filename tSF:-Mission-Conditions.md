 

**MVP/Объект доставлен в зону**
<br/>Машина или человек (TGT) был доставлен в зону определенную триггером (TRG_NAME): 
<br/>`TGT inArea TRG_NAME`

**MVP/Объект жив**
<br/>Машина или человек (TGT) жив:
<br/>`alive TGT`

**MVP/Объект уничтожен**
<br/>Машина или человек (TGT) уничтожен:
<br/>`!alive TGT`

**MVP/Объект уничтожен**
<br/>Машина или человек (TGT) уничтожен:
<br/>`!alive TGT`

**Все игроки добрались до зоны**
<br/>`{call fnc_CheckPlayersReturned}`

**Хоть один игрок добрался до зоны**
<br/>Хоть один игрок добрался до зоны обозначенной триггером (TGT_NAME):
<br/>`{ {_x inArea TGT_NAME} count (call BIS_fnc_listPlayers) > 0}`

**Все игроки умерли**
<br/>`{ {alive _x} count (call BIS_fnc_listPlayers) < 1}`