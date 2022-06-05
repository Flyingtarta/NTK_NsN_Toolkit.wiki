
**Variables para activar-desactivar funciones del mod**

Estas variables ya tienen un valor por defecto ( el que ya traen), si se quiere deshabilitar alguna de estas opciones o modificarla, se puede hacer mediante el init.sqf o el archivo de configuracion adjuntado en el preset de edicion.

***

# INVENTARIO

### NSN_VAR_INVENTORY_CHECK
**Limitar inventario para que no puedan agarrar mas de lo que cargan en un principio**
 `missionNamespace setvariable ["NSN_VAR_INVENTORY_CHECK",true];`

### RADIOS (WIP)

***

# **LONEWOLF**

### NSN_VAR_LONEWOLF_ENABLED
Activa o desactiva la funcion de lonewolf
`missionNamespace setvariable ["NSN_VAR_LONEWOLF_ENABLED",true]`


### NSN_VAR_LONEWOLF_DISTANCE
**Distancia en la que se activa el lonewolf ( distancia maxima al aliado mas cercano)**
`missionNamespace setvariable ["NSN_VAR_LONEWOLF_DISTANCE",150];`

***

# CLIENTE
Funciones que limitan variaciones en el cliente durante la mision

### NSN_VAR_VIEWDISTANCE_FOOT
**Maximo viewdistance a pie:**

`missionNamespace setvariable ["NSN_VAR_VIEWDISTANCE_FOOT",3000];`


### Maximo viewdistance en vehiculo:
`missionNamespace setvariable ["NSN_VAR_VIEWDISTANCE_veh",5000];`

### Mods extra permitidos ( experimental )
`missionNamespace setvariable ["allowed_prefixes",[]];`

***

# LIMITE DE VIDAS POR JUGADOR

### NSN_VAR_LIMITEVIDAS
Modulo activado (default:true)
`missionNamespace setvariable ["NSN_VAR_LIMITEVIDAS",true];`

### NSN_VAR_RESPAWN_VIDAS
Limite de cantidad de respawns por persona (default: 2)
`missionNamespace setvariable ["NSN_VAR_RESPAWN_VIDAS",2];`

***

# REGLAS DE VEHICULOS

### NSN_FNC_VAR_LIMITE_VEHICULOS
Activa/desactiva la funcion
`missionNamespace setvariable [ "NSN_FNC_VAR_LIMITE_VEHICULOS",true];`

### NSN_VAR_VEHICLE_BAN_TIME
Tiempo en el que previene que un jugador pueda usar un vehiculo de conductor por x cantidad de tiempo ( default 600 segundos) 
`missionNamespace setvariable [ "NSN_VAR_VEHICLE_BAN_TIME",600]`

***
#WIP

//LIMITE DE RECONEXIONES Y LLEGADAS TARDE 
missionNamespace SetVariable ["NSN_VAR_LIMIT_RECONECTIONS",true];
missionNamespace SetVariable ["NSN_VAR_MAX_RECONECTIONS",4];
missionNamespace SetVariable ["NSN_VAR_LIMIT_RECONECTIONS",true];
missionNamespace SetVariable ["NSN_VAR_LATE",(60*20)]; 
