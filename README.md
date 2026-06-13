# Ataque DTP — VLAN Hopping

**Autor:** Jonathan Sención  
**Matrícula:** 20250851  
**Materia:** Seguridad de Redes — ITLA (Instituto Tecnológico de las Américas)

---

## Objetivo del laboratorio
Demostrar cómo un atacante explota el protocolo **DTP (Dynamic Trunking Protocol)** de Cisco para convertir un puerto de acceso en un enlace **troncal**, obteniendo acceso a todas las VLANs de la red (**VLAN hopping**), y documentar la contramedida.

## Objetivo del script
`ataque_dtp.py` envía tramas DTP de forma continua hacia el switch para **forzar la negociación de un troncal** en el puerto donde está conectado el atacante.

## Topología
| Equipo | IP | Conexión |
|--------|-----|----------|
| Kali (atacante) | 192.168.10.50 | SW1 `Et0/1` |
| SW1 / SW2 | — | Switches Cisco IOL L2, troncal `Et0/0` |

- **VLANs:** 10 (USUARIOS), 99 (GESTION)
- El puerto `Et0/1` de SW1 está en modo **dynamic desirable** (`Negotiation of Trunking: On`) — estado vulnerable.

## Requisitos
- Kali Linux con Python 3 y **Scapy** (`sudo apt install python3-scapy`).
- Interfaz conectada a un puerto de switch en modo dinámico (`dynamic auto` / `dynamic desirable`).
- Privilegios de **root**.

## Parámetros utilizados
```
sudo python3 ataque_dtp.py [interfaz]
```
- `interfaz` (opcional): interfaz de red a usar. Por defecto `eth0`.

## Funcionamiento del script
1. El puerto del switch está en modo dinámico con DTP activo (`Negotiation of Trunking: On`).
2. El script usa Scapy (`negotiate_trunk`) para enviar, en bucle, tramas DTP anunciando que el atacante desea formar un troncal.
3. Al recibir estas tramas de manera sostenida, el switch completa la negociación y **convierte el puerto de acceso en troncal**.
4. El atacante queda con acceso a **todas las VLANs** que circulan por ese troncal (VLAN hopping).

## Ejecución
```
sudo python3 ataque_dtp.py
```
Dejar el ataque corriendo (envía tramas cada 5 s).

## Verificación (en SW1)
```
show interface e0/1 switchport   -> Operational Mode: trunk
show interface trunk             -> Et0/1 aparece troncando
```
El cambio de `static access` a `trunk` confirma el VLAN hopping.

## Contramedidas
Deshabilitar la negociación DTP y fijar los puertos de usuario como acceso:
```
SW1(config)# interface e0/1
 switchport mode access
 switchport nonegotiate
```
- `switchport mode access`: fuerza el puerto a modo acceso (nunca troncal).
- `switchport nonegotiate`: deshabilita el envío/recepción de tramas DTP.

Resultado: el puerto deja de responder a las tramas DTP del atacante y permanece en acceso.
