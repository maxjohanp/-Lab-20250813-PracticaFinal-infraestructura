# Laboratorio M3 · GRE sobre IPsec con enrutamiento dinámico

## Video demostrativo

[![Video demostrativo del Laboratorio M3](https://img.youtube.com/vi/7Cc9ieBkSOg/hqdefault.jpg)](https://youtu.be/7Cc9ieBkSOg)

**Documentación en PDF:** [docs/Documentacion_GRE-IPsec-OSPF_2025-0813.pdf](docs/Documentacion_GRE-IPsec-OSPF_2025-0813.pdf)

**Maxyohan Montas** · Matrícula **2025-0813**

## Propósito

Dos sedes necesitan intercambiar tráfico a través de Internet sin que el proveedor conozca sus redes privadas y sin que ese tráfico viaje en claro. En este laboratorio las sedes se unen con un túnel GRE protegido por un perfil IPsec, y dentro del túnel corre OSPF con autenticación MD5 para que cada sede aprenda de forma dinámica las LAN de la otra. Si el túnel cae, las rutas aprendidas desaparecen, y cuando vuelve se recuperan sin intervención.

## Resumen de cumplimiento

| # | Objetivo | Implementación | Evidencias |
|---|---|---|---|
| 1 | Direccionamiento por matrícula, nombres y conectividad básica | Redes 200.8.13.x, 10.13.x y 172.16.13.0/30; equipos de red con el sufijo -0813; nombre y matrícula en la topología | [01](imagenes/01-topologia.png) · [02](imagenes/02-interfaces.png) · [07](imagenes/07-ip-publicas.png) |
| 2 | VLAN 10 y 20 con router-on-a-stick y DHCP; rutas por defecto y NAT en las sedes; el ISP no conoce las redes privadas | Subinterfaces 802.1Q en SEDE-A-0813, un pool DHCP por VLAN, ruta por defecto y NAT con sobrecarga en cada sede; el ISP solo tiene sus redes conectadas | [03](imagenes/03-vlan-troncal.png) · [04](imagenes/04-dhcp.png) · [05](imagenes/05-nat.png) · [06](imagenes/06-isp-rutas.png) · [07](imagenes/07-ip-publicas.png) |
| 3 | Túnel GRE entre sedes con MTU y MSS ajustados | Tunnel0 entre 200.8.13.2 y 200.8.13.6 con `ip mtu 1400` e `ip tcp adjust-mss 1360` | [08](imagenes/08-tunel.png) · [09](imagenes/09-traceroute.png) |
| 4 | Túnel GRE protegido con un perfil IPsec | IKEv1 con AES-256, SHA y DH 14; ESP con AES-256 y SHA en modo transporte, PFS grupo 14; `tunnel protection` en Tunnel0 | [10](imagenes/10-ipsec-sa.png) · [11](imagenes/11-wireshark-esp.png) |
| 5 | OSPF autenticado solo sobre el túnel, publicando las LAN | Área 0 con MD5 en Tunnel0 y el resto de las interfaces pasivas | [12](imagenes/12-ospf.png) · [13](imagenes/13-tunel-caido.png) · [14](imagenes/14-tunel-recuperado.png) |
| 6 | Repositorio | Este README, la documentación en PDF, una configuración por equipo de red y las imágenes | [configs](configs) · [imagenes](imagenes) · [docs](docs) |

## Topología

![Diagrama de la topología](imagenes/topologia.png)

| Equipo | Plataforma | Función |
|---|---|---|
| SEDE-A-0813 | Cisco 7200, IOS 15.2(4)S6 | Router de la sede A: router-on-a-stick, servidor DHCP, NAT y extremo A del túnel |
| SEDE-B-0813 | Cisco 7200, IOS 15.2(4)S6 | Router de la sede B: NAT y extremo B del túnel |
| ISP-0813 | Cisco 7200, IOS 15.2(4)S6 | Proveedor: solo redes públicas, con 8.8.8.8 en Loopback0 como Internet simulada |
| SW-A-0813 | Cisco IOSvL2 15.2 | Switch de la sede A con las VLAN 10 y 20 |
| PC-A10, PC-A20, PC-B | VPCS 0.8.3 | Equipos finales de las tres LAN |

La topología se montó en GNS3 con la GNS3 VM:

![Topología en GNS3 con nombre y matrícula](imagenes/01-topologia.png)

## Direccionamiento

Las redes salen de la matrícula **2025-0813**: los grupos 08 y 13 forman las redes públicas 200.8.13.0/30 y 200.8.13.4/30, las LAN 10.13.10.0/24, 10.13.20.0/24 y 10.13.30.0/24, y la red del túnel 172.16.13.0/30.

| Equipo | Interfaz | Dirección | Red | Uso |
|---|---|---|---|---|
| ISP-0813 | Fa0/0 | 200.8.13.1 | 200.8.13.0/30 | Enlace con SEDE-A-0813 |
| ISP-0813 | Fa1/0 | 200.8.13.5 | 200.8.13.4/30 | Enlace con SEDE-B-0813 |
| ISP-0813 | Loopback0 | 8.8.8.8 | 8.8.8.8/32 | Internet simulada |
| SEDE-A-0813 | Fa0/0 | 200.8.13.2 | 200.8.13.0/30 | WAN, NAT outside |
| SEDE-A-0813 | Fa1/0.10 | 10.13.10.1 | 10.13.10.0/24 | Gateway de la VLAN 10 |
| SEDE-A-0813 | Fa1/0.20 | 10.13.20.1 | 10.13.20.0/24 | Gateway de la VLAN 20 |
| SEDE-A-0813 | Tunnel0 | 172.16.13.1 | 172.16.13.0/30 | Túnel GRE sobre IPsec |
| SEDE-B-0813 | Fa0/0 | 200.8.13.6 | 200.8.13.4/30 | WAN, NAT outside |
| SEDE-B-0813 | Fa1/0 | 10.13.30.1 | 10.13.30.0/24 | Gateway de la LAN B |
| SEDE-B-0813 | Tunnel0 | 172.16.13.2 | 172.16.13.0/30 | Túnel GRE sobre IPsec |
| SW-A-0813 | Vlan10 | 10.13.10.2 | 10.13.10.0/24 | Gestión, gateway 10.13.10.1 |
| PC-A10 | e0 | 10.13.10.10 (DHCP) | 10.13.10.0/24 | VLAN 10 |
| PC-A20 | e0 | 10.13.20.10 (DHCP) | 10.13.20.0/24 | VLAN 20 |
| PC-B | e0 | 10.13.30.10 (estática) | 10.13.30.0/24 | LAN B |

Identificadores de OSPF: SEDE-A-0813 usa 1.1.1.1 y SEDE-B-0813 usa 2.2.2.2.

## Implementación y evidencias

### 1 · Direccionamiento, nombres y conectividad básica

Cada equipo de red lleva la matrícula en el nombre (ISP-0813, SEDE-A-0813, SEDE-B-0813 y SW-A-0813) y las direcciones de la tabla anterior. Los tres routers tienen todas sus interfaces en *up/up*.

**02 · `show ip interface brief` en SEDE-A-0813, ISP-0813 y SEDE-B-0813**

![Interfaces de los tres routers](imagenes/02-interfaces.png)

### 2 · VLAN, router-on-a-stick, DHCP, rutas por defecto y NAT

- **SW-A-0813:** VLAN 10 en Gi0/1 y VLAN 20 en Gi0/2, como puertos de acceso con PortFast. Gi0/0 es troncal 802.1Q hacia el router y solo deja pasar las VLAN 10 y 20. Las VLAN se guardan en la base de VLAN del switch, por eso no aparecen en su running-config; `show vlan brief` las muestra.
- **SEDE-A-0813:** las subinterfaces Fa1/0.10 y Fa1/0.20 son el gateway de cada VLAN (router-on-a-stick) y el router entrega las direcciones con un pool DHCP por VLAN, excluyendo de la .1 a la .9.
- **Rutas por defecto:** SEDE-A-0813 hacia 200.8.13.1 y SEDE-B-0813 hacia 200.8.13.5.
- **NAT:** sobrecarga en la interfaz WAN de cada sede, con la ACL `NAT-LAN` limitada a sus propias LAN.
- **ISP-0813:** no tiene rutas estáticas ni ruta por defecto, así que solo conoce sus redes conectadas.

```
interface FastEthernet1/0.10
 description VLAN 10
 encapsulation dot1Q 10
 ip address 10.13.10.1 255.255.255.0
 ip nat inside
!
ip dhcp excluded-address 10.13.10.1 10.13.10.9
ip dhcp pool VLAN10
 network 10.13.10.0 255.255.255.0
 default-router 10.13.10.1
 dns-server 8.8.8.8
!
ip route 0.0.0.0 0.0.0.0 200.8.13.1
ip nat inside source list NAT-LAN interface FastEthernet0/0 overload
```

| Prueba | Resultado |
|---|---|
| VLAN y troncal en SW-A-0813 | Gi0/1 en la VLAN 10, Gi0/2 en la VLAN 20 y Gi0/0 en troncal 802.1Q con las VLAN 10 y 20 |
| DHCP | PC-A10 recibe 10.13.10.10 y PC-A20 recibe 10.13.20.10; en SEDE-A-0813 las dos asignaciones aparecen como *Automatic / Active* en Fa1/0.10 y Fa1/0.20 |
| Entre VLAN | PC-A10 llega a PC-A20 con TTL 63, es decir, pasando por el router |
| NAT | PC-A10 llega a 8.8.8.8 y SEDE-A-0813 traduce 10.13.10.10 a 200.8.13.2 |
| El ISP y las redes privadas | La tabla del ISP solo tiene 200.8.13.0/30, 200.8.13.4/30 y 8.8.8.8, sin *gateway of last resort*; el ping a 10.13.10.10 da 0 % |
| IP públicas | SEDE-A-0813 llega a 200.8.13.6 con el 100 % de éxito |

**03 · `show vlan brief` y `show interfaces trunk` en SW-A-0813**

![VLAN y troncal](imagenes/03-vlan-troncal.png)

**04 · DHCP en PC-A10 y PC-A20, y `show ip dhcp binding` en SEDE-A-0813**

![Asignaciones DHCP](imagenes/04-dhcp.png)

**05 · Ping entre VLAN y a 8.8.8.8 desde PC-A10, y `show ip nat translations` en SEDE-A-0813**

![NAT en SEDE-A-0813](imagenes/05-nat.png)

**06 · Tabla de rutas del ISP y ping fallido a la LAN de la sede A**

![El ISP no conoce las redes privadas](imagenes/06-isp-rutas.png)

**07 · Ping entre las IP públicas de las sedes**

![Conectividad entre IP públicas](imagenes/07-ip-publicas.png)

### 3 · Túnel GRE con MTU y MSS ajustados

```
interface Tunnel0
 description GRE hacia SEDE-B-0813
 ip address 172.16.13.1 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source FastEthernet0/0
 tunnel destination 200.8.13.6
```

SEDE-B-0813 tiene el túnel espejo, con 172.16.13.2 y destino 200.8.13.2. GRE agrega 24 bytes a cada paquete y ESP en modo transporte con AES y SHA agrega hasta 53 más. Con `ip mtu 1400`, los paquetes del túnel caben en los 1500 bytes de Ethernet sin fragmentarse. Con `ip tcp adjust-mss 1360` (1400 menos 40 bytes de cabeceras IP y TCP), las sesiones TCP que cruzan el túnel ya negocian segmentos de ese tamaño.

El traceroute de PC-A10 a PC-B pasa por 10.13.10.1 y 172.16.13.2. El ISP no aparece porque el tráfico entre las LAN viaja dentro del túnel.

**08 · Tunnel0 en SEDE-A-0813: estado, MTU, configuración y ping al otro extremo**

![Tunnel0 en SEDE-A-0813](imagenes/08-tunel.png)

**09 · Traceroute y ping de PC-A10 (VLAN 10) a PC-B (LAN B)**

![Traceroute entre LAN](imagenes/09-traceroute.png)

### 4 · Perfil IPsec sobre el túnel

```
password encryption aes
!
crypto isakmp policy 10
 encr aes 256
 authentication pre-share
 group 14
crypto isakmp key 6 ]f\IgOUWaNIUeMHYHcdgBVg`FbSFZHGLIZcfeC^AAB address 200.8.13.6
!
crypto ipsec transform-set TS-AES256 esp-aes 256 esp-sha-hmac
 mode transport
!
crypto ipsec profile PERFIL-GRE-0813
 set transform-set TS-AES256
 set pfs group14
!
interface Tunnel0
 tunnel protection ipsec profile PERFIL-GRE-0813
```

- La fase 1 usa AES-256, SHA, el grupo Diffie-Hellman 14 y una clave precompartida.
- La fase 2 cifra con AES-256 y autentica con SHA. Usa PFS con el grupo 14.
- El modo transporte es suficiente porque GRE ya añade la cabecera IP entre las direcciones públicas, así que IPsec protege el paquete GRE completo (protocolo 47) sin sumar otra cabecera.
- La clave precompartida queda cifrada como tipo 6 gracias a `password encryption aes` y a una clave maestra (`key config-key password-encrypt`). Esa clave maestra no forma parte de la configuración.
- CDP (`no cdp run`) y los keepalives de Ethernet (`no keepalive`) están desactivados en los enlaces con el ISP, y MOP (`no mop enabled`, `no mop sysid`) en el enlace donde se tomó la captura. Así en ella no aparecen mensajes de control de los routers ajenos al túnel.

En `show crypto isakmp sa` aparecen dos SA en QM_IDLE porque las dos sedes iniciaron la negociación casi al mismo tiempo. Las dos están activas.

La captura de Wireshark se tomó en el enlace entre ISP-0813 Fa0/0 y SEDE-A-0813 Fa0/0 mientras pasaban los mensajes de OSPF y pings entre las LAN. Todos los paquetes son ESP entre 200.8.13.2 y 200.8.13.6, con un SPI por sentido: 0x3679a956 de la sede A a la B y 0xc680c48e de la B a la A. Con el filtro `!esp` se muestran 0 de 60 paquetes. Durante la captura no se generó tráfico hacia 8.8.8.8, que sale por NAT y no por el túnel.

**10 · SA de IKE e IPsec en SEDE-A-0813 y clave precompartida cifrada**

![SA de IPsec](imagenes/10-ipsec-sa.png)

**11 · Captura en el enlace SEDE-A-0813 ↔ ISP-0813: solo ESP, y el filtro `!esp` sin resultados**

![Wireshark solo con ESP](imagenes/11-wireshark-esp.png)

### 5 · OSPF autenticado solo sobre el túnel

```
interface Tunnel0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 7 020B054312545F73191E51485656
 ip ospf network point-to-point
!
router ospf 1
 router-id 1.1.1.1
 passive-interface default
 no passive-interface Tunnel0
 network 10.13.10.0 0.0.0.255 area 0
 network 10.13.20.0 0.0.0.255 area 0
 network 172.16.13.0 0.0.0.3 area 0
```

- Con `passive-interface default`, OSPF solo envía hellos por Tunnel0. Las LAN se anuncian, pero en ellas no se forman vecinos.
- La autenticación MD5 se configura únicamente en Tunnel0. La clave aparece como tipo 7 por `service password-encryption`.
- Las redes públicas no entran en OSPF. Si se aprendieran por el túnel, el camino hacia el destino del túnel pasaría por el propio túnel y este se caería (enrutamiento recursivo). Por eso el túnel se apoya en la ruta por defecto.

| Prueba | Resultado |
|---|---|
| Vecinos | SEDE-A-0813 ve a 2.2.2.2 y SEDE-B-0813 ve a 1.1.1.1, los dos en FULL por Tunnel0 |
| Rutas aprendidas | SEDE-A-0813 aprende 10.13.30.0/24 y SEDE-B-0813 aprende 10.13.10.0/24 y 10.13.20.0/24, todas `O [110/1001]` por Tunnel0 |
| Autenticación | `Message digest authentication enabled` con la clave 1 en Tunnel0 |
| Solo sobre el túnel | Fa0/0, Fa1/0, Fa1/0.10 y Fa1/0.20 son pasivas; Tunnel0 es la única interfaz activa |
| Túnel caído | Con `shutdown` en Tunnel0, el vecino pasa de FULL a DOWN y desaparece la ruta 10.13.30.0/24. El ping de PC-A10 a PC-B sale por la ruta por defecto y el ISP responde *Destination host unreachable* porque no conoce la red privada |
| Túnel recuperado | Con `no shutdown`, IPsec negocia de nuevo, el vecino vuelve a FULL en unos tres segundos, regresa la ruta y el ping responde |

**12 · Vecinos, rutas, autenticación e interfaces pasivas en SEDE-A-0813, y rutas aprendidas en SEDE-B-0813**

![OSPF sobre el túnel](imagenes/12-ospf.png)

**13 · Túnel caído: sin vecino, sin rutas OSPF y sin conectividad entre las LAN**

![Túnel caído](imagenes/13-tunel-caido.png)

**14 · Túnel recuperado: vecino en FULL, ruta de vuelta y ping entre las LAN**

![Túnel recuperado](imagenes/14-tunel-recuperado.png)

## Configuraciones

Las configuraciones se obtuvieron de cada equipo con `terminal length 0` y `show running-config`.

| Archivo | Equipo |
|---|---|
| [SEDE-A-0813.txt](configs/SEDE-A-0813.txt) | Router de la sede A |
| [SEDE-B-0813.txt](configs/SEDE-B-0813.txt) | Router de la sede B |
| [ISP-0813.txt](configs/ISP-0813.txt) | Router del proveedor |
| [SW-A-0813.txt](configs/SW-A-0813.txt) | Switch de la sede A |

## Estructura del repositorio

```
.
├── README.md
├── configs/
│   ├── ISP-0813.txt
│   ├── SEDE-A-0813.txt
│   ├── SEDE-B-0813.txt
│   └── SW-A-0813.txt
├── docs/
│   └── Documentacion_GRE-IPsec-OSPF_2025-0813.pdf
└── imagenes/
    ├── topologia.png
    ├── 01-topologia.png
    ├── 02-interfaces.png
    ├── 03-vlan-troncal.png
    ├── 04-dhcp.png
    ├── 05-nat.png
    ├── 06-isp-rutas.png
    ├── 07-ip-publicas.png
    ├── 08-tunel.png
    ├── 09-traceroute.png
    ├── 10-ipsec-sa.png
    ├── 11-wireshark-esp.png
    ├── 12-ospf.png
    ├── 13-tunel-caido.png
    └── 14-tunel-recuperado.png
```

## Problemas encontrados

| Situación | Causa | Solución |
|---|---|---|
| `show ip dhcp binding` salía vacío después de reiniciar SEDE-A-0813 | El router no conserva las asignaciones DHCP al reiniciarse y las VPCS no las renuevan solas | Se volvió a pedir la dirección con `ip dhcp` en PC-A10 y PC-A20 |
| Al iniciar toda la topología, las VPCS mostraban *Can't find dhcp server* | Las VPCS arrancan antes que los routers | Se ejecutó `ip dhcp` en cada PC cuando el router ya estaba activo |
