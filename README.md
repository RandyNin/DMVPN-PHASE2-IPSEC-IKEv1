# DMVPN-PHASE2-IPSEC-IKEv1

> **Autor:** Randy Nin **| Laboratorio de Redes | GNS3**

Implementación completa de DMVPN Phase 2 con IPSec IKEv1 en una topología hub-and-spoke de tres sites sobre Cisco IOS. Combina mGRE (tunnel multipunto), NHRP (resolución dinámica de peers) e IPSec (cifrado en modo transport) con OSPF Area 0. Los spokes crean tunnels directos entre sí tras resolución NHRP, evidenciado por el cambio de TTL de 61 a 62 en los pings spoke-to-spoke.

---

## Contenido del repositorio

```
DMVPN-PHASE2-IPSEC-IKEv1/
├── images/
| ├── topology.png
| ├── before-vpn-ping.png
| ├── after-vpn-ping.png
| ├── wireshark-isakmp-sitea-siteb.png
| ├── wireshark-isakmp-sitec-siteb.png
| ├── wireshark-esp.png
| ├── wireshark-esp-detail.png
| ├── dmvpn-sitea.png
| ├── dmvpn-siteb.png
| ├── dmvpn-sitec.png
| ├── nhrp-sitea.png
| ├── nhrp-siteb.png
| ├── nhrp-sitec.png
| ├── sitea-ipsec-sa.png
| ├── siteb-ipsec-sa.png
| ├── sitec-ipsec-sa.png
| ├── sitea-isakmp-sa.png
| ├── siteb-isakmp-sa.png
| ├── sitec-isakmp-sa.png
| ├── sitea-ospf-neighbor.png
| ├── siteb-ospf-neighbor.png
| ├── sitec-ospf-neighbor.png
| ├── sitea-ospf-route.png
| ├── siteb-ospf-route.png
| ├── sitec-ospf-route.png
├── Documentación Tecnica Profesional VPN - DMVPN Fase 2 - IPSec IKEv1 (Randy Nin -- 2025-0660).pdf
└── README.md
```

---

## Documentación técnica

**[Documentación Tecnica Profesional VPN - DMVPN Fase 2 - IPSec IKEv1 (Randy Nin -- 2025-0660).pdf](Documentación%20Tecnica%20Profesional%20VPN%20-%20DMVPN%20Fase%202%20-%20IPSec%20IKEv1%20(Randy%20Nin%20--%202025-0660).pdf)**

---

## Topología

![Topología](IMG/topology.png)

|Dispositivo|Rol|WAN IP|Tunnel IP|LAN|
|:--|:--|:--|:--|:--|
|R-SITE-B-HUB|Hub (NHS/DR)|30.31.32.1|172.16.0.1|192.168.20.0/24|
|R-SITE-A-SPOKE|Spoke|20.21.22.1|172.16.0.2|192.168.10.0/24|
|R-SITE-C-SPOKE|Spoke|40.41.42.1|172.16.0.3|192.168.30.0/24|

---

## DMVPN Phase 2 en resumen

```
Spoke-A envía ping a Spoke-C:
  1. Primer paquete → Hub → Spoke-C (TTL=61, 3 hops)
  2. Hub envía NHRP Redirect a Spoke-A con NBMA de Spoke-C
  3. Spoke-A crea tunnel directo a Spoke-C (nueva SA IPSec)
  4. Segundo paquete → Spoke-C directamente (TTL=62, 2 hops)
```

---

## Configuración clave

Archivo completo: [`DMVPN-F2-IKEv1`](./DMVPN-F2-IKEv1)

**Hub:**

```
crypto isakmp key randy123 address 0.0.0.0 0.0.0.0

interface Tunnel0
 ip address 172.16.0.1 255.255.255.0
 tunnel source GigabitEthernet0/2
 tunnel mode gre multipoint
 ip nhrp network-id 1
 ip nhrp authentication randy321
 ip nhrp map multicast dynamic
 ip ospf network broadcast
 ip ospf priority 255
 tunnel protection ipsec profile DMVPN_PROF
```

**Spoke (ejemplo SITE-A):**

```
interface Tunnel0
 ip address 172.16.0.2 255.255.255.0
 tunnel source GigabitEthernet0/1
 tunnel mode gre multipoint
 ip nhrp network-id 1
 ip nhrp authentication randy321
 ip nhrp nhs 172.16.0.1
 ip nhrp map 172.16.0.1 30.31.32.1
 ip nhrp map multicast 30.31.32.1
 ip ospf network broadcast
 ip ospf priority 0
 tunnel protection ipsec profile DMVPN_PROF
```

---

## Evidencia del shortcut spoke-to-spoke

El primer ping de PC7 (SITE-A) a PC8 (SITE-C) muestra ttl=61 (a traves del hub), luego ttl=62 (directo):

![Ping con cambio de TTL](IMG/after-vpn-ping.png)

---

## Verificación

### show dmvpn

Los spokes muestran peers dinámicos (D) hacia otros spokes:

![Spoke-A show dmvpn](IMG/dmvpn-sitea.png)

### show ip nhrp

Mappings resueltos dinámicamente:

![Hub show ip nhrp](IMG/nhrp-siteb.png)

### show crypto isakmp sa

3 SAs en cada spoke (hub + spoke remoto):

![Spoke-A isakmp sa](IMG/sitea-isakmp-sa.png) ![Hub isakmp sa](IMG/siteb-isakmp-sa.png)

### show ip route ospf

Next-hops apuntan directamente a los spokes, no al hub:

![Spoke-A routes](IMG/sitea-ospf-route.png) ![Hub routes](IMG/siteb-ospf-route.png) ![Spoke-C routes](IMG/sitec-ospf-route.png)

---

## Video demostrativo

**LINK:** [https://youtu.be/cLrvLBNzEWU](https://youtu.be/cLrvLBNzEWU)

---

_Randy Nin / Matrícula 2025-0660_

---
