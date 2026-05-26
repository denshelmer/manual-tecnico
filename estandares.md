# Recomendaciones Basadas en Estándares Internacionales

Análisis comparativo de las configuraciones implementadas en la infraestructura LAN frente a lineamientos y buenas prácticas establecidas por organismos internacionales y fabricantes líderes en redes y ciberseguridad.

---

# Lineamientos y Buenas Prácticas de la Industria

## Cisco Network Baseline

Las guías de endurecimiento de Cisco recomiendan implementar configuraciones orientadas a minimizar riesgos operativos y vulnerabilidades en dispositivos de red.

### Recomendaciones Principales

- Deshabilitar interfaces no utilizadas mediante `shutdown`.
- Asignar puertos inactivos a VLANs aisladas o no utilizadas.
- Restringir acceso remoto únicamente mediante SSH v2.
- Implementar Port Security en puertos de acceso.
- Utilizar BPDU Guard y PortFast en interfaces de usuario final.
- Limitar VLANs permitidas en enlaces troncales.
- Separar tráfico administrativo, datos y voz mediante VLANs.

### Ejemplo de Endurecimiento Cisco

```cisco
interface range fastEthernet 0/10 - 24
 shutdown
 switchport access vlan 999
 description UNUSED_PORT
exit
```

---

## ISO/IEC 27033

La norma ISO/IEC 27033 establece principios de seguridad para infraestructuras de red, enfocándose en segmentación, control de acceso y protección de comunicaciones internas.

### Lineamientos Aplicados

- Segmentación lógica mediante VLANs.
- Separación de dominios administrativos y de usuarios.
- Implementación de controles de acceso internos.
- Reducción de superficies de ataque en Capa 2.
- Protección de enlaces de administración remota.

### Aplicación en el Manual

| Control ISO/IEC 27033 | Implementación |
|---|---|
| Segmentación de tráfico | VLANs de datos, voz y administración |
| Control de acceso | Port Security |
| Protección de infraestructura | BPDU Guard |
| Seguridad de administración | SSH v2 |

---

## NIST SP 800-115

El estándar NIST SP 800-115 se enfoca en pruebas técnicas de seguridad y validación de infraestructuras de red.

### Recomendaciones Principales

- Verificar periódicamente configuraciones activas.
- Auditar tablas de enrutamiento y VLANs.
- Validar mecanismos de mitigación de ataques.
- Monitorear eventos de seguridad y logs.
- Realizar pruebas de conectividad y resiliencia.

### Comandos de Auditoría Utilizados

```cisco
show running-config

show ip route

show vlan brief

show port-security

show logging
```

---

# Comparativa: Configuración Implementada vs Estándares de la Industria

| Área Técnica | Configuración Implementada | Recomendación de la Industria | Nivel de Cumplimiento |
|---|---|---|---|
| Acceso Remoto | SSH v2 habilitado | Uso exclusivo de SSH v2 | Alto |
| Segmentación | VLANs de datos y voz | Segmentación lógica completa | Alto |
| Seguridad de Puertos | Port Security configurado | Port Security + 802.1X | Intermedio-Alto |
| Protección STP | BPDU Guard habilitado | BPDU Guard + Root Guard | Alto |
| DHCP Security | DHCP Snooping | DHCP Snooping + IPSG | Alto |
| Protección ARP | Dynamic ARP Inspection | DAI + validación IP-MAC | Alto |
| Interfaces Inactivas | Configuración parcial | Shutdown + VLAN aislada | Intermedio |
| Auditoría | Verificación manual | Monitoreo continuo y SIEM | Intermedio |

---

# Recomendaciones Técnicas Propuestas

## Implementar AAA Centralizado

Se recomienda integrar servicios AAA mediante TACACS+ o RADIUS para centralizar autenticación, autorización y auditoría de administradores.

### Beneficios

- Control centralizado de accesos.
- Auditoría de actividades administrativas.
- Mayor trazabilidad y cumplimiento de seguridad.

---

## Implementar Autenticación 802.1X

La autenticación basada en puertos permitiría validar dispositivos antes de permitir acceso a la red LAN.

### Beneficios

- Prevención de accesos no autorizados.
- Integración con Active Directory o RADIUS.
- Control dinámico de políticas de acceso.

---

## Deshabilitar Protocolos Innecesarios

Se recomienda desactivar servicios de descubrimiento y administración no requeridos.

### Ejemplo

```cisco
no cdp run
```

o por interfaz:

```cisco
interface fastEthernet 0/5
 no cdp enable
exit
```

---

## Implementar VLAN de Gestión Dedicada

Separar completamente la administración de dispositivos de la red de usuarios.

### Beneficios

- Reducción de exposición administrativa.
- Mejor segmentación de tráfico sensible.
- Mayor control de accesos.

---

## Aplicar Monitoreo y Registro Centralizado

Integrar Syslog y SNMP para monitoreo continuo de eventos y alertas de seguridad.

### Beneficios

- Detección temprana de incidentes.
- Auditoría continua.
- Correlación de eventos de red.

---

# Conclusión Técnica

La infraestructura implementada cumple con múltiples prácticas recomendadas por Cisco, ISO/IEC 27033 y NIST SP 800-115, especialmente en segmentación, acceso seguro y protección de Capa 2.

Sin embargo, en entornos empresariales de mayor escala, se recomienda complementar la solución con mecanismos avanzados de autenticación, monitoreo centralizado y control de acceso dinámico para incrementar la resiliencia y el nivel de seguridad operacional.

---