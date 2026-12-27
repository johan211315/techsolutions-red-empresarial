# Fallo en el router 
En la configuracion del cisco tenemos un fallo critico entre el router y el MLS:

## Sintomas: 
* Los paquetes no llegan al router
* No hay conexion de un punto a otro
* No funciona el protocolo OSPF
* No hay salida a internet


## Comandos
* ping 10.0.0.2
* r1#show ip int brief
* r1#show running-config
* r1#show ip protocols

## Causa
Hemos encontrado la causa, un error en la configuracion
* la interfaz es incorrecta
* la mascara que se le ha asignado al router es incorrecta
* La mascara wildcard del protocolo OSPF es incorrecta

Podemos corroborar esta informacion utilizando el comando de git
* git diff HEAD~1 HEAD

====================================================
diff --git a/configuraciones/R1.txt b/configuraciones/R1.txt
--- a/configuraciones/R1.txt
+++ b/configuraciones/R1.txt
-Configuracio r1
+COnfiguracion r1
 
 Router(config)#hostname r1
-r1(config)#int gig0/0/0
-r1(config-if)#ip address 10.0.0.2 255.255.255.252 #correcta
+r1(config)#int gig0/0/15
+r1(config-if)#ip address 10.0.0.2 255.255.255.0 #incorrecta
 r1(config-if)#no shut
 
 r1(config-if)#router ospf 10
-r1(config-router)#network 10.0.0.0 0.0.0.3 area 0 #correcta
+r1(config-router)#network 10.0.0.0 0.0.0.255 area 0 #incorrecta
 r1(config-router)#end
 ======================================================