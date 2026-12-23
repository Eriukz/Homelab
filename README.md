# Home Lab de Ciberseguridad

Laboratorio personal de virtualización, redes y seguridad, montado desde cero sobre hardware reutilizado. Lo uso para practicar administración de infraestructura, servicios autoalojados, detección de amenazas (SOC) y pentesting en un entorno real y aislado.

**Erik Pérez Mercado** — Estudiante de Ciberseguridad (UdeG, CUGDL) · Buscando oportunidades como **SOC Analyst Jr.**
[LinkedIn](https://www.linkedin.com/in/erik-perez-mercado) · Eriukzut@gmail.com

---

## Casos de detección (SOC)

Ataques simulados en el lab, documentados de punta a punta: reconocimiento, explotación y verificación de la detección en el SIEM.

| # | Caso | Técnica | Detectado por |
|---|---|---|---|
| 01 | [Fuerza bruta SSH](./detecciones/01-bruteforce-ssh/) | Nmap + Hydra | Wazuh — regla de correlación 40112 (nivel 12) |

*(más casos en camino)*

---

## Arquitectura

```mermaid
graph TD
    NET[Internet] --> MODEM[Módem Huawei - Megacable<br/>Gateway 192.168.100.1]
    MODEM --> SW[Switch TP-Link ES205G<br/>Gigabit administrable]
    SW --> PC[PC escritorio<br/>Ryzen 5 5500 - RX 6600<br/>Pentesting / nodo IA]
    SW --> AP[Router 2 WiFi<br/>Modo Access Point]
    SW --> PVE[Mini PC Lenovo M710q<br/>Proxmox VE - 192.168.100.50]

    PVE --> NAS[NAS Samba LXC<br/>192.168.100.51]
    PVE --> ADG[AdGuard Home LXC<br/>DNS - 192.168.100.53]
    PVE --> LABS[Labs Docker LXC<br/>DVWA + Juice Shop<br/>192.168.100.54]
    PVE --> WAZUH[Wazuh SIEM<br/>192.168.100.71]
    PVE --> VICTIM[VM víctimas<br/>Ubuntu Server / Metasploitable]
    PVE --> KALI[VM Kali Linux<br/>Red de ataque aislada]
    PVE --> TS[Tailscale VPN<br/>Subnet router / acceso remoto]
```

## Hardware

| Equipo | Especificaciones | Rol |
|---|---|---|
| Mini PC Lenovo ThinkCentre M710q | Intel i5-6600T · 16 GB RAM · SSD 256 GB + SSD 1 TB | Servidor de virtualización (Proxmox) |
| PC de escritorio | Ryzen 5 5500 · 30 GB RAM · RX 6600 | Pentesting y nodo de procesamiento |
| Switch TP-Link ES205G | 5 puertos Gigabit, administrable (VLAN, QoS) | Núcleo de la red cableada |
| Módem Huawei EchoLife (Megacable) | 4 puertos Gigabit | Salida a internet |

## Servicios

Todos corren en Proxmox VE, separados por función (LXC o VM según el caso).

| Servicio | Descripción | Tecnología |
|---|---|---|
| **SIEM / detección** | Recolección de logs, correlación y alertamiento tipo SOC | Wazuh |
| NAS | Almacenamiento en red compartido por usuarios | Samba |
| AdGuard Home | Filtrado de anuncios y rastreadores a nivel DNS en toda la red | AdGuard |
| Labs de pentesting | Entorno vulnerable para práctica ofensiva | Docker (DVWA, OWASP Juice Shop) |
| Máquinas de ataque/víctima | Laboratorio de red aislada para simular ataques reales | Kali Linux, Ubuntu Server, Metasploitable 2 |
| Tailscale | Acceso remoto seguro a todo el lab sin exponer puertos | VPN (WireGuard) |

## Prácticas de pentesting y detección

El contenedor de labs y las VMs de ataque exponen servicios vulnerables de forma aislada (red interna sin salida a internet). Práctica de:

- Reconocimiento de red (Nmap)
- Fuerza bruta (Hydra) — [ver caso documentado](./detecciones/01-bruteforce-ssh/)
- SQL Injection
- Cross-Site Scripting (XSS)
- Command Injection

Cada ataque se verifica del lado defensivo: qué alerta generó Wazuh, con qué regla y qué nivel de severidad. Los write-ups completos están en [`detecciones/`](./detecciones/).

## Tecnologías

Proxmox VE · Linux (Debian / Arch / Kali) · LXC · Docker · Wazuh (SIEM) · Nmap · Hydra · Samba · AdGuard Home · Tailscale · Redes TCP/IP · DNS · VPN

## Certificaciones

- Google: Fundamentos de la ciberseguridad
- Google: Gestiona los riesgos de seguridad
- Google: Ciberseguridad de Google
- IBM: Scrum
- En curso: Cisco — Fundamentos de las operaciones de ciberseguridad (SOC)
- En curso: CCNA (200-301)

## Roadmap

- [x] SIEM / monitoreo de seguridad (Wazuh)
- [x] Máquinas virtuales para pentesting (Kali + víctimas)
- [ ] Active Response en Wazuh (bloqueo automático de IP — SOAR simplificado)
- [ ] Más casos de detección: escaneo agresivo, SQL injection sobre DVWA
- [ ] Monitoreo con Uptime Kuma
- [ ] Nodo de IA local (Ollama) para proyecto personal

## Notas

Proyecto documentado con fines de aprendizaje. La información de red (IPs, nombres) corresponde a un entorno de laboratorio privado.
