# Misión 1: Configuración Básica y Acceso Seguro mediante SSH

Implementación de configuraciones iniciales orientadas a la administración segura de dispositivos de red, estableciendo parámetros de identificación, acceso remoto cifrado y validación de conectividad en la infraestructura LAN.

---

# 1.1 Configuración de Parámetros Iniciales de un Switch

Configuración inicial del switch para habilitar la administración remota, establecer conectividad básica y verificar el estado operativo del dispositivo dentro de la red LAN.

### Configuración de la Interfaz de Administración

```cisco
enable
configure terminal

hostname SW-CORE-01

interface vlan 1
 ip address 192.168.10.2 255.255.255.0
 no shutdown
exit
```

### Configuración del Gateway Predeterminado

```cisco
configure terminal

ip default-gateway 192.168.10.1
```

### Verificación de la Configuración

```cisco
show ip interface brief

show running-config

show vlan brief

ping 192.168.10.1
```

--- 

# 1.2 Configuración de Puertos de un Switch

Configuración y administración de interfaces físicas para segmentación y control operativo.

## Objetivos
- Activar interfaces necesarias.
- Configurar descripciones administrativas.
- Establecer puertos de acceso.

## Configuración

```cisco
configure terminal

interface fastEthernet 0/1
 description Conexion-PC-Administracion
 switchport mode access
 no shutdown
exit

interface fastEthernet 0/2
 description Conexion-PC-Soporte
 switchport mode access
 no shutdown
exit
```

---

# 1.3 Configuración de Acceso Remoto Seguro (SSH)

Implementación de acceso remoto cifrado para la administración segura de dispositivos de red mediante el protocolo SSH.

## Objetivos
- Habilitar acceso remoto seguro.
- Configurar autenticación local.
- Restringir conexiones inseguras.
- Validar el funcionamiento del servicio SSH.

### Verificar Soporte SSH

```cisco
show ip ssh
```

### Configurar el Dominio del Dispositivo

```cisco
configure terminal

ip domain-name empresa.local
```

### Generar un Par de Claves RSA

```cisco
crypto key generate rsa
```

> Seleccionar 1024 o 2048 bits cuando el dispositivo lo solicite.

### Configurar Autenticación de Usuarios

```cisco
username admin privilege 15 secret AdminPass456
```

### Configurar las Líneas VTY

```cisco
line vty 0 4
 login local
 transport input ssh
exit
```

### Habilitar SSH Versión 2

```cisco
ip ssh version 2
```

### Verificar que SSH está Operativo

```cisco
show ip ssh

show running-config | include ssh

show users
```

---

# 1.4 Configuración Básica de un Router

Configuración inicial del router para habilitar la administración del dispositivo, asegurar accesos básicos y establecer conectividad entre redes IPv4 e IPv6.

## Objetivos
- Configurar parámetros básicos del router.
- Proteger accesos administrativos.
- Configurar interfaces IPv4 e IPv6.
- Habilitar conectividad entre segmentos de red.

### Configuración de Parámetros Básicos del Router

```cisco
enable
configure terminal

hostname R1

enable secret class

line console 0
 password cisco
 login
exit

line vty 0 4
 password cisco
 login
exit

service password-encryption
```

### Configuración de Interfaces del Router

```cisco
interface gigabitethernet 0/0/0
 ip address 192.168.10.1 255.255.255.0
 ipv6 address 2001:db8:acad:1::1/64
 description Link to LAN 1
 no shutdown
exit

interface gigabitethernet 0/0/1
 ip address 192.168.11.1 255.255.255.0
 ipv6 address 2001:db8:acad:2::1/64
 description Link to LAN 2
 no shutdown
exit

interface serial 0/0/0
 ip address 209.165.200.225 255.255.255.252
 ipv6 address 2001:db8:acad:3::225/64
 description Link to R2
 no shutdown
exit
```

### Verificación de Interfaces y Configuración

```cisco
show ip interface brief

show ipv6 interface brief

show running-config

ping 192.168.10.1
```

---

# 1.5 Verificación de Redes Conectadas Directamente

Validación operativa de interfaces, direccionamiento IP y conectividad de las redes directamente conectadas al router.

## Objetivos
- Verificar el estado de las interfaces.
- Validar direccionamiento IPv4 e IPv6.
- Comprobar redes conectadas directamente.
- Interpretar tablas de enrutamiento.
- Utilizar filtros de visualización en comandos `show`.

### Verificación de Interfaces IPv4

```cisco
show ip interface brief
```

### Resultado Esperado

```cisco
Interface              IP-Address        OK? Method Status      Protocol

GigabitEthernet0/0/0   192.168.10.1      YES manual up          up
GigabitEthernet0/0/1   192.168.11.1      YES manual up          up
Serial0/0/0            209.165.200.225   YES manual up          up
Serial0/0/1            unassigned        YES unset  down        down
```

---

### Verificación de Interfaces IPv6

```cisco
show ipv6 interface brief
```

### Resultado Esperado

```cisco
GigabitEthernet0/0/0   [up/up]
GigabitEthernet0/0/1   [up/up]
Serial0/0/0            [up/up]
Serial0/0/1            [down/down]
```

---

### Verificación Detallada de Interfaces IPv6

```cisco
show ipv6 interface
```

### Resultado Esperado

```cisco
GigabitEthernet0/0/0 is up, line protocol is up
IPv6 is enabled, link-local address is FE80::1
Global unicast address(es):
2001:DB8:ACAD:1::1
Joined group address(es):
FF02::1
```

---

### Verificación de Configuración de Interfaces

```cisco
show running-config interface gigabitethernet 0/0/0
```

### Resultado Esperado

```cisco
interface GigabitEthernet0/0/0
 description Link to LAN 1
 ip address 192.168.10.1 255.255.255.0
 ipv6 address 2001:DB8:ACAD:1::1/64
 no shutdown
```

---

### Verificación de la Tabla de Enrutamiento

```cisco
show ip route
```

### Resultado Esperado

```cisco
Codes: L - local, C - connected, S - static, R - RIP

Gateway of last resort is not set

192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks

C    192.168.10.0/24 is directly connected, GigabitEthernet0/0/0
L    192.168.10.1/32 is directly connected, GigabitEthernet0/0/0
```

---

# Filtrado de Resultados en Comandos SHOW

Uso de filtros para facilitar la lectura y análisis de configuraciones extensas.

### Filtrar Coincidencias con INCLUDE

```cisco
show running-config | include ip address
```

### Excluir Resultados con EXCLUDE

```cisco
show running-config | exclude shutdown
```

### Mostrar Desde una Sección con BEGIN

```cisco
show running-config | begin interface
```

### Mostrar Secciones Específicas con SECTION

```cisco
show running-config | section interface
```

---

# Historial de Comandos

Visualización del historial de comandos ejecutados en la sesión actual.

### Mostrar Historial

```cisco
show history
```

### Navegación Rápida del Historial

```text
Flecha Arriba   -> Comando anterior
Flecha Abajo    -> Comando siguiente
Tab             -> Autocompletar comando
Ctrl + Shift + 6 -> Interrumpir procesos
```

---

# Resultado Esperado

- Las interfaces configuradas deberán encontrarse en estado `up/up`.
- Las redes conectadas deberán aparecer en la tabla de enrutamiento.
- Las direcciones IPv4 e IPv6 deberán visualizarse correctamente.
- Los filtros `include`, `exclude`, `begin` y `section` deberán facilitar la búsqueda de información específica.
- El historial de comandos permitirá reutilizar y auditar configuraciones recientes.

---