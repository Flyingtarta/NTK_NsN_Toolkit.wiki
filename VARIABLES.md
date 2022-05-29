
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
`missionNamespace getvariable ["NSN_VAR_LONEWOLF_DISTANCE",150];`

***

# CLIENTE
Funciones que limitan variaciones en el cliente durante la mision

### NSN_VAR_VIEWDISTANCE_FOOT
**Maximo viewdistance a pie:**

`missionNamespace getvariable ["NSN_VAR_VIEWDISTANCE_FOOT",3000];`


### Maximo viewdistance en vehiculo:
`missionNamespace getvariable ["NSN_VAR_VIEWDISTANCE_veh",5000];`

### Mods extra permitidos ( experimental )
`missionNamespace getvariable ["allowed_prefixes",[]];`




***

#WIP

//LIMITE DE RECONEXIONES Y LLEGADAS TARDE 
missionNamespace SetVariable ["NSN_VAR_LIMIT_RECONECTIONS",true];
missionNamespace SetVariable ["NSN_VAR_MAX_RECONECTIONS",4];
missionNamespace SetVariable ["NSN_VAR_LIMIT_RECONECTIONS",true];
missionNamespace SetVariable ["NSN_VAR_LATE",(60*20)]; 
