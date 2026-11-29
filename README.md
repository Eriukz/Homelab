#Home Lab de Ciberseguridad

Laboratorio personal de virtualización, redes y seguridad montado desde cero sobre hardware reutilizado. Lo uso para practicar administración de infraestructura, servicios autoalojados y pentesting en un entorno real y aislado.

Proyecto personal en curso (2026) · Erik Pérez Mercado — Estudiante de Ciberseguridad (UdeG CUGDL)

Arquitectura

graph TD
    NET[Internet] --> MODEM[Modem Huawei - Megacable<br/>Gateway 192.168.100.1]
    MODEM --> SW[Switch TP-Link ES205G<br/>Gigabit administrable]
    SW --> PC[PC escritorio<br/>Ryzen 5 5500 - RX 6600<br/>Pentesting / nodo IA]
    SW --> AP[Router 2 WiFi<br/>Modo Access Point]
    SW --> PVE[Mini PC Lenovo M710q<br/>Proxmox VE - 192.168.100.50]

    PVE --> NAS[NAS Samba LXC<br/>192.168.100.51]
    PVE --> ADG[AdGuard Home LXC<br/>DNS - 192.168.100.53]
    PVE --> LABS[Labs Docker LXC<br/>DVWA + Juice Shop<br/>192.168.100.54]
    PVE --> TS[Tailscale VPN<br/>Subnet router / acceso remoto]

Hardware

Equipo	Especificaciones	Rol
Mini PC Lenovo ThinkCentre M710q	Intel i5-6600T · 16 GB RAM · SSD 256 GB + SSD 1 TB	Servidor de virtualización (Proxmox)
PC de escritorio	Ryzen 5 5500 · 30 GB RAM · RX 6600	Pentesting y nodo de procesamiento
Switch TP-Link ES205G	5 puertos Gigabit, administrable (VLAN, QoS)	Núcleo de la red cableada
Módem Huawei EchoLife (Megacable)	4 puertos Gigabit	Salida a internet

Servicios

Todos los servicios corren en contenedores LXC sobre Proxmox VE, separados por función.

Servicio	Descripción	Tecnología
NAS	Almacenamiento en red compartido por usuarios	Samba
AdGuard Home	Filtrado de anuncios y rastreadores a nivel DNS en toda la red	AdGuard
Labs de pentesting	Entorno vulnerable para práctica ofensiva	Docker (DVWA, OWASP Juice Shop)
Tailscale	Acceso remoto seguro a todo el lab sin exponer puertos	VPN (WireGuard)

Prácticas de pentesting

El contenedor de labs expone aplicaciones vulnerables de forma aislada, solo accesibles dentro de la red privada (nunca hacia internet). Práctica de:

	•	SQL Injection
	•	Cross-Site Scripting (XSS)
	•	Command Injection
	•	Fuerza bruta (Hydra)

Estas aplicaciones son intencionalmente inseguras. Se mantienen aisladas de internet y accesibles únicamente vía VPN.

Tecnologías

Proxmox VE · Linux (Debian / Arch) · LXC · Docker · Samba · AdGuard Home · Tailscale · Redes TCP/IP · DNS · VPN

Roadmap

	☐︎	Monitoreo con Uptime Kuma
	☐︎	SIEM / monitoreo de seguridad (Wazuh)
	☐︎	Máquinas virtuales para pentesting (Kali + víctimas) al habilitar VT-x
	☐︎	Nodo de IA local (Ollama) para proyecto personal

📎 Notas

Proyecto documentado con fines de aprendizaje. La información de red (IPs, nombres) corresponde a un entorno de laboratorio privado.