# TechSolutions · Red empresarial

Proyecto de 2.º de ASIR para simular la red de una empresa en Cisco Packet Tracer. El objetivo es que cada departamento tenga su propia red y pueda utilizar los mismos servidores sin configurar a mano cada ordenador.

La práctica empieza con Administración, Ventas y Servicios. Después se incorpora Recursos Humanos para comprobar cómo ampliar la red sin perder la conexión de los demás equipos.

## Cómo funciona la red

Cada departamento tiene una red independiente llamada VLAN. El switch multicapa (MLS) permite que los equipos de distintas VLAN se comuniquen. El segundo switch (SW1) conecta los servidores y el ordenador de Servicios.

Por ejemplo, cuando un ordenador de Ventas solicita una dirección IP, el MLS reenvía la petición al servidor DHCP de Servicios. Así, el ordenador recibe una dirección de su propia red. El servidor DNS permite usar nombres como `empresa.local` en lugar de recordar direcciones IP.

El MLS y el router R1 intercambian información sobre cómo llegar a las redes mediante OSPF. En el enlace entre ambos, el MLS usa `10.0.0.1` y R1 usa `10.0.0.2`.

| VLAN | Área | Red | Puerta de enlace |
| --- | --- | --- | --- |
| 10 | Administración | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Ventas | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Servicios | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Recursos Humanos | 192.168.40.0/24 | 192.168.40.1 |

## Cómo probar el proyecto

1. Abre el archivo `.pkt` de [packet-tracer/](packet-tracer/) con Cisco Packet Tracer.
2. Selecciona **PC-Ventas** y entra en **Desktop → IP Configuration**. Comprueba que esté seleccionada la opción **DHCP**.
3. Abre **Desktop → Command Prompt** y ejecuta estos comandos uno a uno.

| Comando | Resultado esperado |
| --- | --- |
| `ipconfig` | La IP empieza por `192.168.20.` y la puerta de enlace es `192.168.20.1`. |
| `ping 192.168.20.1` | Responde la puerta de enlace de Ventas. |
| `ping 192.168.30.10` | Responde el servidor DNS. |
| `ping 192.168.30.20` | Responde el servidor DHCP. |
| `ping empresa.local` | El nombre se traduce a `192.168.30.10` y el servidor responde. |
| `ping dhcp.local` | El nombre se traduce a `192.168.30.20` y el servidor responde. |

Si el servidor responde por IP pero falla la prueba por nombre, revisa que el PC use `192.168.30.10` como DNS y que el nombre esté registrado en el servidor.

Para comprobar la ampliación, repite las pruebas desde Recursos Humanos. La IP debe empezar por `192.168.40.` y la puerta de enlace debe ser `192.168.40.1`.

## Dónde encontrar cada archivo

| Carpeta | Contenido |
| --- | --- |
| [packet-tracer/](packet-tracer/) | Simulación de la red. |
| [configuraciones/](configuraciones/) | Copias de la configuración de R1, MLS y SW1. |
| [servidores/](servidores/) | Configuración y pruebas de [DHCP](servidores/DHCP.md) y [DNS](servidores/DNS.md). |
| [documentacion/](documentacion/) | [Conexiones entre equipos](documentacion/topologia.md), [direcciones IP](documentacion/direccionamiento.md) e [incidencias y soluciones](documentacion/incidencias.md). |
| [evidencias/](evidencias/) | Capturas de las pruebas de red y del trabajo en GitHub. |

## Seguimiento de los cambios

La práctica utiliza Git y GitHub para guardar el historial de cambios. Cada mejora se prepara en una rama independiente y se revisa mediante una solicitud de incorporación (*Pull Request*) antes de integrarla en `main`. Por ejemplo, la rama `feature/vlan40-rrhh` corresponde a la incorporación de Recursos Humanos.

Git guarda las copias de las configuraciones. Si editas un archivo de texto, también tendrás que aplicar el cambio en Packet Tracer y guardar la simulación.
