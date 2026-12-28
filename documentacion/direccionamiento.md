# Ventajas de OSPF
- Gracias al protocolo OSPF, obtendremos una ventaja de la escalabilidad, debido a que divide la red en areas, facilitando su admnistracion.
- Permite enrutamiento dinamico, ya que aprende las rutas automaticamente
- Recalcula las rutas cuando se produce un cambio en la topologia
- Permite trabajar con diferentes mascaras de subred


# Que significa ser vecino en OSPF
Cuando dos dispositivos coinciden en los requisitos para ser vecinos OSPF, sincronizas sus bases de datos de estado de enlace, entran en un estado de confianza, saben como llegar a cada red.

# Por que MLS necesita ip routing

Por defecto en los modelos Cisco, el enrutamiento Ipv4 viene desactivado por defecto, debemos activarlo, una vez hecho le permitimos comunicarse entre diferentes VLANS, reenviar paquetes IPv4 entre subredes, funcionar como puerta de enlace de las vlans, puede participar en protocolos dinamicos como OSPF.


# Por que sus redes conectadas no aparecen necesariamente como rutas OSPF en su propia tabla
Cuando configuramos una direccion IP en una interfaz del MLS, el dispositivo lo incorpora automaticamente a la tabla de enrutamietno como una red directametne conectada (Connected), sin embargo el Router si que la aprende mediante OSPF



# Por que no es necesario configurar DHCP relay en la vlan 30
Debido a que los equipos que se encuentran en la vlan 30, la misma subred en la cual esta el servidor DHCP, el mensaje de broadcast llegara directamente el servidor, en el caso de encontrarse en una vlan diferente el switch multicapa deberia hacer la retransmision.