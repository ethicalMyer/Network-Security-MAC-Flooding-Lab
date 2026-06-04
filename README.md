# MAC Flooding Attack

## Autor

Nombre: Myer Casado
Matrícula: 20250694

## Objetivo del laboratorio

Demostrar un ataque MAC Flooding sobre un switch Cisco IOSvL2 y aplicar una medida de mitigación mediante Port Security.

## Objetivo del script

Generar múltiples direcciones MAC falsas para llenar la tabla CAM del switch.

## Requisitos

- Kali Linux
- Python 3
- Scapy
- Cisco IOSvL2

## Uso

```bash
sudo python3 MyerCasado_20250694_MACFlooding_P1.py -i eth0 -c 5000
```

## Topología

- VLAN 94
- Red: 192.168.94.0/24
- Kali Linux conectado a SW-1 por Et0/1

## Verificación

Antes del ataque:

```bash
show mac address-table
```

Resultado inicial:

```text
Total Mac Addresses for this criterion: 4
```

Después del ataque:

```bash
show mac address-table
```

## Mitigación

```bash
interface Ethernet0/1
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
```

## Resultado esperado

El switch aprende múltiples MAC falsas durante el ataque. Al habilitar Port Security, el puerto limita las MAC permitidas y bloquea el ataque.
