# Misión 3: Enrutamiento Inter-VLAN y Conmutación de Capa 3

Implementación de comunicación entre VLANs mediante técnicas de Router-on-a-Stick y Switching de Capa 3, permitiendo el enrutamiento interno entre segmentos lógicos de la red.

## Objetivos
- Configurar enlaces troncales para transporte de VLANs.
- Implementar Router-on-a-Stick.
- Configurar subinterfaces VLAN.
- Implementar enrutamiento Inter-VLAN mediante switches multicapa.
- Verificar conectividad entre VLANs.
- Diagnosticar problemas de enrutamiento y trunking.

---

# 3.1 Configuración de Enlaces Troncales para Inter-VLAN

Configuración de interfaces troncales entre switches y routers para permitir el transporte de múltiples VLANs.

### Configuración del Puerto Troncal

```cisco
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
exit
```

---

### Verificación del Enlace Troncal

```cisco
show interfaces trunk

show interfaces gigabitEthernet 0/1 switchport
```

---

# 3.2 Configuración de Router-on-a-Stick

Implementación de enrutamiento Inter-VLAN utilizando subinterfaces en un router conectado mediante un enlace troncal.

### Habilitar la Interfaz Física

```cisco
interface gigabitEthernet 0/0
 no shutdown
exit
```

---

### Configuración de Subinterfaces VLAN

```cisco
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 description VLAN 10 - Administracion
exit

interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 description VLAN 20 - Datos
exit

interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 description VLAN 30 - Voz
exit
```

---

### Verificación de Subinterfaces

```cisco
show ip interface brief

show running-config interface gigabitEthernet 0/0.10
```

---

# 3.3 Configuración de Inter-VLAN Routing con Switch Capa 3

Implementación de enrutamiento Inter-VLAN utilizando interfaces virtuales (SVI) en un switch multicapa.

### Habilitar Enrutamiento IP

```cisco
configure terminal

ip routing
```

---

### Configuración de Interfaces VLAN (SVI)

```cisco
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit

interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit

interface vlan 30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
exit
```

---

### Configuración de Puertos de Acceso

```cisco
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
exit

interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
exit
```

---

### Verificación del Enrutamiento Capa 3

```cisco
show ip route

show ip interface brief

ping 192.168.20.1
```

---

# 3.4 Resolución de Problemas de Inter-VLAN Routing

Verificación y diagnóstico de problemas relacionados con VLANs, troncales y enrutamiento.

### Verificar VLANs Configuradas

```cisco
show vlan brief
```

---

### Verificar Interfaces Troncales

```cisco
show interfaces trunk
```

---

### Verificar Subinterfaces

```cisco
show running-config interface gigabitEthernet 0/0.10
```

---

### Verificar Estado de Interfaces

```cisco
show ip interface brief
```

---

### Verificar Tabla de Enrutamiento

```cisco
show ip route
```

---

### Pruebas de Conectividad

```cisco
ping 192.168.10.10

ping 192.168.20.10

traceroute 192.168.30.10
```

---

# Problemas Comunes

| Problema | Posible Causa |
|---|---|
| VLAN sin conectividad | VLAN no creada o puerto mal asignado |
| Fallo entre VLANs | Subinterfaz incorrecta o trunk inactivo |
| Interfaces down/down | Falta de `no shutdown` |
| VLAN no permitida | VLAN ausente en trunk |
| Sin rutas Inter-VLAN | `ip routing` deshabilitado |

---

# Resultado Esperado

- Las VLANs deberán comunicarse correctamente entre sí.
- Los enlaces troncales deberán transportar todas las VLANs configuradas.
- Las subinterfaces deberán encontrarse activas.
- El switch multicapa deberá enrutar tráfico entre VLANs.
- Las pruebas ICMP deberán responder exitosamente entre segmentos de red.

---