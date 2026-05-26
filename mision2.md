# Misión 2: Segmentación de Red con VLANs

Implementación de VLANs y enlaces troncales para segmentar el tráfico de red, optimizar el rendimiento y aislar dominios de difusión dentro de la infraestructura LAN.

## Objetivos
- Crear y administrar VLANs.
- Asignar puertos de acceso.
- Configurar VLANs de voz y datos.
- Implementar enlaces troncales.
- Verificar configuraciones VLAN y Trunk.
- Restablecer interfaces a valores predeterminados.

---

# 2.1 Configuración de VLANs

Creación y administración de VLANs para segmentar dispositivos por áreas o departamentos.

### Creación de VLANs

```cisco
configure terminal

vlan 10
 name Administracion

vlan 20
 name Datos

vlan 30
 name Voz

exit
```

---

### Asignación de Puertos a VLANs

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

### Configuración de VLAN de Voz y Datos

```cisco
interface fastEthernet 0/3
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 30
exit
```

---

### Verificar Información de VLANs

```cisco
show vlan brief

show interfaces switchport
```

---

### Cambiar la Pertenencia de una VLAN

```cisco
interface fastEthernet 0/1
 switchport access vlan 20
exit
```

---

### Eliminar una VLAN

```cisco
configure terminal

no vlan 30
```

---

# 2.2 Configuración de Enlaces Troncales (Trunk)

Configuración de enlaces troncales para permitir el transporte de múltiples VLANs entre dispositivos de red.

### Configuración del Enlace Troncal

```cisco
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
exit
```

---

### Verificar Configuración del Enlace Troncal

```cisco
show interfaces trunk

show interfaces gigabitEthernet 0/1 switchport
```

---

### Restablecer Interfaz a Estado Predeterminado

```cisco
default interface gigabitEthernet 0/1
```

---

# Resultado Esperado

- Las VLANs deberán aparecer correctamente en la tabla VLAN.
- Los puertos deberán pertenecer a la VLAN asignada.
- El enlace troncal deberá transportar las VLANs permitidas.
- La VLAN de voz deberá coexistir correctamente con la VLAN de datos.
- Las interfaces restablecidas deberán regresar a configuración por defecto.

---