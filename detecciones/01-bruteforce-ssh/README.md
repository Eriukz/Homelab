# Caso 01 — Detección de fuerza bruta SSH con Wazuh

Simulación de un ataque de fuerza bruta contra el servicio SSH de una máquina víctima dentro del home lab, para verificar que el SIEM (Wazuh) detecte y correlacione el ataque correctamente.

## Entorno

| Rol | Detalle |
|---|---|
| Hipervisor | Proxmox VE 9.3, mini PC Lenovo ThinkCentre M710q Tiny |
| Atacante | Kali Linux (VM) |
| SIEM | Wazuh 4.14 — Ubuntu Server 24.04, `192.168.100.71` |
| Víctima | Ubuntu Server 24.04 "UbuntuS" — `192.168.100.88`, OpenSSH 9.6p1 |
| Red | `192.168.100.0/24` |
| Usuario de prueba | `prueba` (creado solo para este ejercicio) |

## Metodología

1. Reconocimiento de red
2. Identificación de servicios expuestos
3. Ataque de diccionario contra SSH con Hydra
4. Verificación de la detección en Wazuh

### 1. Reconocimiento de red

Sin conocer previamente la IP de la víctima, se barrió la red local:

```bash
nmap -sn 192.168.100.0/24
```

![Barrido de red](./01_nmap_sn.png)

Se detectaron 21 hosts activos. El host `192.168.100.88` quedó identificado con una MAC de "Proxmox Server Solutions GmbH", indicio de que se trata de una VM.

### 2. Identificación de servicios

```bash
nmap -sV 192.168.100.88
```

![Escaneo de versión](./02_nmap_sv.png)

Puerto 22/tcp abierto, corriendo **OpenSSH 9.6p1** sobre Ubuntu Linux. Este fue el vector de ataque.

### 3. Ataque de fuerza bruta con Hydra

```bash
hydra -l prueba -P Contraseñas.txt ssh://192.168.100.88
```

![Resultado de Hydra](./03_hydra.png)

Hydra encontró la contraseña correcta en el intento 13: `prueba : 0601151234`.

### 4. Detección en Wazuh

Panel de Wazuh (Threat Hunting) para el agente `ubuntu-victima`, últimas 24 horas:

![Dashboard de Wazuh](./04_wazuh_dashboard.png)

24 eventos de `authentication failure` y 3 de `authentication success` en la ventana del ataque, más 1 alerta de nivel 12 o superior.

Filtrando por `rule.level >= 10` se aislaron las alertas de correlación:

![Alertas de correlación](./05_wazuh_regla40112.png)

| Regla | Descripción | Nivel |
|---|---|---|
| 5763 | sshd: brute force trying to get access to the system | 10 |
| 5551 | PAM: Multiple failed logins in a small period of time | 10 |
| **40112** | **Multiple authentication failures followed by a success** | **12** |

## Resultado

Wazuh detectó correctamente el ataque. Lo relevante no fueron los fallos individuales, sino la **regla de correlación 40112**: identificó el patrón completo de múltiples fallos de autenticación seguidos de un éxito — la firma característica de un ataque de fuerza bruta exitoso, y no solo errores de tecleo del usuario.

## Próximos pasos

- Configurar **Active Response** en Wazuh para bloquear automáticamente la IP atacante tras la regla 5763 (SOAR simplificado).
- Repetir el ejercicio con un escaneo agresivo de Nmap y una inyección SQL contra DVWA, cada uno como un caso independiente.
