# Misión 4: Blindaje LAN y Seguridad de Capa 2

Implementación de mecanismos de seguridad en switches para mitigar ataques comunes de Capa 2 como MAC Flooding, DHCP Spoofing, ARP Spoofing y conexiones no autorizadas dentro de la infraestructura LAN.

## Objetivos
- Implementar Port Security.
- Proteger la topología STP mediante BPDU Guard.
- Mitigar ataques DHCP Spoofing con DHCP Snooping.
- Implementar Dynamic ARP Inspection (DAI).
- Verificar eventos y violaciones de seguridad.
- Fortalecer la seguridad de puertos de acceso.

---

# 4.1 Configuración de Port Security

Implementación de restricciones de acceso por dirección MAC en puertos de acceso.

### Habilitar Port Security

```cisco
interface fastEthernet 0/5

 switchport mode access

 switchport port-security

 switchport port-security maximum 2

 switchport port-security violation shutdown

 switchport port-security mac-address sticky

 no shutdown
exit
```

---

### Verificar Port Security

```cisco
show port-security

show port-security interface fastEthernet 0/5

show running-config interface fastEthernet 0/5
```

---

### Modos de Violación Port Security

```cisco
switchport port-security violation shutdown
switchport port-security violation restrict
switchport port-security violation protect
```

| Modo | Acción |
|---|---|
| `shutdown` | Deshabilita el puerto |
| `restrict` | Descarta tráfico y registra eventos |
| `protect` | Descarta tráfico sin alertas |

---

### Recuperación de Puerto en Estado Err-Disabled

```cisco
interface fastEthernet 0/5
 shutdown
 no shutdown
exit
```

---

# 4.2 Configuración de BPDU Guard

Protección contra switches no autorizados conectados a puertos de acceso.

### Habilitar PortFast

```cisco
interface fastEthernet 0/5
 spanning-tree portfast
exit
```

---

### Habilitar BPDU Guard

```cisco
interface fastEthernet 0/5
 spanning-tree bpduguard enable
exit
```

---

### Verificar BPDU Guard

```cisco
show spanning-tree summary

show running-config interface fastEthernet 0/5
```

---

### Recuperación de Interfaces BPDU Err-Disabled

```cisco
interface fastEthernet 0/5
 shutdown
 no shutdown
exit
```

---

# 4.3 Configuración de DHCP Snooping

Mitigación de servidores DHCP falsos y protección de asignaciones IP dinámicas.

### Habilitar DHCP Snooping Global

```cisco
configure terminal

ip dhcp snooping
```

---

### Habilitar DHCP Snooping por VLAN

```cisco
ip dhcp snooping vlan 10,20,30
```

---

### Configurar Puerto Confiable (Trusted)

```cisco
interface gigabitEthernet 0/1
 ip dhcp snooping trust
exit
```

---

### Limitar Tasa de Solicitudes DHCP

```cisco
interface fastEthernet 0/5
 ip dhcp snooping limit rate 10
exit
```

---

### Verificar DHCP Snooping

```cisco
show ip dhcp snooping

show ip dhcp snooping binding

show ip dhcp snooping statistics
```

---

# 4.4 Configuración de Dynamic ARP Inspection (DAI)

Protección contra ataques de ARP Spoofing y Man-in-the-Middle.

### Habilitar DAI por VLAN

```cisco
ip arp inspection vlan 10,20,30
```

---

### Configurar Puerto Confiable para DAI

```cisco
interface gigabitEthernet 0/1
 ip arp inspection trust
exit
```

---

### Verificar Dynamic ARP Inspection

```cisco
show ip arp inspection

show ip arp inspection interfaces

show ip arp inspection statistics
```

---

# 4.5 Verificación Integral de Seguridad LAN

Validación de mecanismos de protección implementados en Capa 2.

### Verificar Estado de Interfaces

```cisco
show interfaces status
```

---

### Verificar Seguridad de Puertos

```cisco
show port-security address
```

---

### Verificar Eventos de Seguridad

```cisco
show logging
```

---

### Verificar Configuración Activa

```cisco
show running-config
```

---

# Problemas Comunes

| Problema | Posible Causa |
|---|---|
| Puerto en err-disabled | Violación Port Security o BPDU Guard |
| DHCP no funciona | Puerto uplink no confiable |
| ARP bloqueado | DAI activado sin DHCP Snooping |
| MAC no aprendida | Sticky MAC no habilitado |
| Tráfico descartado | Límite DHCP excedido |

---

# Resultado Esperado

- Los puertos de acceso deberán aceptar únicamente dispositivos autorizados.
- Los switches no autorizados deberán ser bloqueados automáticamente.
- Los servidores DHCP ilegítimos deberán ser descartados.
- Los ataques ARP Spoofing deberán ser mitigados.
- Los eventos de seguridad deberán registrarse correctamente.

---