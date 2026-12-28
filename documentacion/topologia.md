# Topologia y direccionamiento

## 1. Tabla de conexiones físicas

| Origen | Puerto origen | Destino | Puerto destino |
| --- | --- | --- | --- |
| R1 | G0/0 | MLS | G0/1 |
| MLS | Fa0/1 | PC-Admin | Fa0 |
| MLS | Fa0/2 | PC-Ventas | Fa0 |
| MLS | Fa0/24 | SW1 | Fa0/24 (trunk) |
| SW1 | Fa0/1 | Servidor DHCP Dentro de VLAN 30 | Fa0 |   #Cambio documentacion-admin
| SW1 | Fa0/1 | Servidor DHCP Configurado DHCP RELAY en MLS | Fa0 |   #Cambios documentacion-ventas
| SW1 | Fa0/2 | Servidor DNS | Fa0 |
| SW1 | Fa0/3 | PC-SRV | Fa0 |


## 2. Tabla de direccionamiento IP

| Segmento | Red | Gateway / IP |
| --- | --- | --- |
| VLAN 10 · Administración | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 · Ventas | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30 · Servicios | 192.168.30.0/24 | 192.168.30.1 |
| VLAN 40 · RRHH | 192.168.40.0/24 | 192.168.40.1 |   #NUEVA VLAN
| Enlace R1–MLS | 10.0.0.0/30 | R1: 10.0.0.2 · MLS: 10.0.0.1 |
| Servidor DNS | 192.168.30.0/24 | 192.168.30.10 |
| Servidor DHCP | 192.168.30.0/24 | 192.168.30.20 |