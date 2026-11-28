# De On-Premises a la Nube: Construyendo una infraestructura híbrida segura

**DevFest Tarija 2026 · Guía de laboratorio para participantes**

## 1. Objetivo

Construir una infraestructura híbrida que permita acceder a una aplicación privada en Microsoft Azure desde una red local, mediante una VPN IPsec Site-to-Site. El laboratorio utiliza EVE-NG, FortiGate, Ubuntu, strongSwan y Nginx. No requiere Azure VPN Gateway administrado.

## 2. Arquitectura

```mermaid
flowchart LR
  U[Ubuntu local<br/>192.168.10.20] --- F[FortiGate<br/>192.168.10.1]
  F <-->|IPsec / Internet| S[Ubuntu strongSwan<br/>10.20.1.4 + IP pública]
  S --- W[Ubuntu Nginx<br/>10.20.2.4]
  subgraph Local[EVE-NG - On-Premises]
    U
    F
  end
  subgraph Cloud[Azure - VNet 10.20.0.0/16]
    S
    W
  end
```

| Componente | Direccionamiento |
| --- | --- |
| FortiGate port1 (WAN) | DHCP, con salida a Internet |
| FortiGate port2 (LAN) | 192.168.10.1/24 |
| Ubuntu local | 192.168.10.20/24 |
| Gateway Ubuntu local | 192.168.10.1 |
| Azure VNet | 10.20.0.0/16 |
| Subred VPN | 10.20.1.0/24 |
| VM VPN strongSwan | 10.20.1.4 + IP pública propia |
| Subred de aplicación | 10.20.2.0/24 |
| VM Web Nginx | 10.20.2.4, sin IP pública |

## 3. Requisitos previos

- Computadora con virtualización habilitada (Intel VT-x/AMD-V); se recomiendan 16 GB de RAM como punto de partida, preferiblemente 32 GB.
- EVE-NG Community Edition instalado en un entorno compatible, con virtualización anidada si corresponde.
- Imagen FortiGate-VM obtenida legalmente y licencia válida para las funciones requeridas. En el workshop se utilizó FortiOS 7.4.13. Las licencias de evaluación pueden limitar interfaces, políticas o algoritmos criptográficos.
- Imagen Ubuntu Server para EVE-NG y conocimientos básicos de Linux, redes IPv4 y routing.
- Cuenta de Microsoft Azure, conexión a Internet y permisos para crear recursos.

Documentación: [EVE-NG](https://www.eve-ng.net/), [Fortinet](https://docs.fortinet.com/), [Ubuntu Server](https://ubuntu.com/server/docs).

## 4. Crear una cuenta de Azure

1. Visitar [Azure Free Account](https://azure.microsoft.com/free/) y revisar la elegibilidad y condiciones vigentes. La oferta habitual para nuevos clientes incluye USD 200 de crédito durante 30 días, sujeto a disponibilidad y condiciones del país.
2. Si eres estudiante, revisar [Azure for Students](https://azure.microsoft.com/free/students/), que habitualmente ofrece USD 100 de crédito a estudiantes elegibles sin tarjeta de crédito.
3. Completar el registro y las verificaciones solicitadas. La cuenta gratuita estándar puede requerir una tarjeta.
4. Ingresar a [Azure Portal](https://portal.azure.com/) y verificar la suscripción y el saldo disponible en Cost Management + Billing.
5. Crear un presupuesto y alertas de consumo. Las alertas no detienen automáticamente los recursos.

Los créditos no garantizan que todos los recursos sean gratuitos. Revisar precios, cuotas, región y condiciones antes de desplegar. No es necesario cambiar a pago por uso para este laboratorio si la suscripción y los créditos permiten crear todos los recursos.

## 5. Desplegar el entorno on-premises

1. Instalar EVE-NG siguiendo su documentación oficial y cargar las imágenes compatibles de FortiGate y Ubuntu.
2. Crear un laboratorio con un FortiGate, un Ubuntu Server y una red externa (Cloud/NAT o bridge según la instalación).
3. Conectar port1 del FortiGate a la red externa y port2 a Ubuntu.
4. Configurar port1 mediante DHCP y verificar que exista una ruta por defecto hacia Internet.
5. Configurar port2 con 192.168.10.1/24 y Ubuntu con 192.168.10.20/24, gateway 192.168.10.1 y DNS válido.
6. Crear temporalmente una política LAN → WAN con NAT para instalar paquetes y comprobar Internet. Restringirla según necesidad.
7. Desde Ubuntu, comprobar `ping -c 3 192.168.10.1` y, si la política lo permite, `curl -I https://github.com`.

La conexión externa debe permitir UDP 500 y 4500 hacia Azure. Si hay NAT doméstico, el FortiGate iniciará el túnel y utilizará NAT-T. No es necesario exponer la administración del FortiGate a Internet.

## 6. Desplegar Azure

En Azure Portal:

1. Crear un Resource Group dedicado, por ejemplo `rg-devfest-lab`.
2. Crear una Virtual Network `10.20.0.0/16` con las dos subredes de la tabla.
3. Crear una VM Ubuntu Server en la subred VPN con IP privada `10.20.1.4` (asignación estática en la NIC de Azure) y una IP pública. Anotar la IP pública asignada.
4. Crear otra VM Ubuntu Server en la subred de aplicación con IP privada `10.20.2.4` y sin IP pública.
5. Elegir tamaños pequeños disponibles en la región y autenticación SSH por clave. Revisar el costo estimado antes de confirmar.
6. Habilitar IP forwarding en la NIC de la VM VPN (Networking / Network interface / IP configurations, según la interfaz del portal).
7. Crear una Route Table y asociarla a la subred de aplicación. Añadir la siguiente ruta:

| Destino | Next hop type | Next hop address |
| --- | --- | --- |
| 192.168.10.0/24 | Virtual appliance | 10.20.1.4 |

Esta UDR permite que las respuestas del servidor web regresen a la red local a través de strongSwan.

## 7. Configurar las máquinas virtuales

Acceder a la VM VPN mediante SSH restringido a tu IP pública. Para administrar la VM privada, utilizar Azure Run Command o SSH mediante un salto por la VM VPN, con reglas apropiadas. La VM web necesita un mecanismo de salida a Internet para instalar paquetes (por ejemplo, un NAT Gateway temporal, que tiene costo); no asumir que Azure proporciona salida por defecto.

En la VM web:

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
curl -I http://localhost
```

En la VM VPN:

```bash
sudo apt update
sudo apt install -y strongswan
printf 'net.ipv4.ip_forward=1\n' | sudo tee /etc/sysctl.d/99-vpn-forwarding.conf
sudo sysctl --system
```

Verificar `sysctl net.ipv4.ip_forward` y probar `curl -I http://10.20.2.4` desde la VM VPN antes de configurar IPsec. Si hay firewall Linux activo, permitir el forwarding requerido entre la red local y el servidor web sin aplicar masquerade al tráfico protegido.

## 8. Configurar los Network Security Groups (NSG)

| NIC / dirección | Origen | Destino | Protocolo |
| --- | --- | --- | --- |
| VPN / entrada | IP pública de salida on-premises | VM VPN | UDP 500, 4500 |
| VPN / entrada | IP pública de administración | VM VPN | TCP 22 (si se usa SSH) |
| VPN / salida | 192.168.10.0/24 | 10.20.2.4 | TCP 80, ICMP |
| Web / entrada | 192.168.10.0/24 | 10.20.2.4 | TCP 80, ICMP |

Añadir permisos de administración y de prueba desde la VM VPN según necesidad. Revisar también los NSG asociados a las subredes y las reglas de mayor prioridad. Azure NSG es stateful: el tráfico de respuesta a conexiones permitidas no requiere una regla independiente. Para conexiones nuevas iniciadas desde Azure hacia on-premises se requieren permisos adicionales.

**Punto clave del workshop:** en la NIC de la VM VPN se necesitaron reglas de salida explícitas para el tráfico reenviado con origen `192.168.10.0/24` hacia `10.20.2.4` (TCP 80 e ICMP). El tráfico conserva su IP de origen.

## 9. Configurar IPsec Site-to-Site

Crear un túnel route-based en FortiGate y una conexión IPsec en strongSwan. Usar la IP pública de Azure como remote gateway en FortiGate. En strongSwan, aceptar el peer dinámico si la red doméstica utiliza NAT o una IP cambiante; autenticarlo con una identidad IKE y una PSK fuerte y exclusiva del laboratorio.

| Parámetro | FortiGate | strongSwan |
| --- | --- | --- |
| Selector local | 192.168.10.0/24 | 10.20.2.4/32 |
| Selector remoto | 10.20.2.4/32 | 192.168.10.0/24 |
| Autenticación | PSK | Misma PSK |
| NAT Traversal | Habilitado | Automático / compatible |
| IKE recomendado | IKEv2 | IKEv2 |
| Phase 1 propuesta de ejemplo | AES-256 / SHA-256 / DH14 | Equivalente |
| Phase 2 propuesta de ejemplo | AES-256 / SHA-256 / PFS DH14 | Equivalente |

Los parámetros de IKE, ESP, PFS, identidades y autenticación deben coincidir. Los algoritmos de ejemplo dependen de la licencia FortiGate disponible. El workshop utilizó IKEv1 y DES en su entorno de laboratorio; DES es obsoleto y no debe utilizarse en producción. Se recomienda usar los parámetros modernos de la tabla si la licencia los admite. Esta guía conserva la arquitectura, no reproduce literalmente la configuración criptográfica de la demostración.

En strongSwan, configurar `/etc/ipsec.conf` y `/etc/ipsec.secrets` si se utiliza el backend clásico starter, o sus equivalentes de swanctl si se utiliza ese backend. Definir los selectores de la tabla, la identidad local y remota, la PSK y las propuestas acordadas. En Azure, la dirección local de strongSwan es la IP privada de su NIC; la IP pública se traduce mediante NAT de Azure. No colocar la IP pública como dirección de interfaz local de Linux.

Reiniciar el servicio correspondiente y comprobar el estado con `sudo ipsec statusall` (starter) o `sudo swanctl --list-sas` (swanctl). Iniciar el túnel desde FortiGate. Referencia: [strongSwan documentation](https://docs.strongswan.org/).

## 10. Routing y políticas en FortiGate

- Crear una ruta estática hacia `10.20.2.4/32` por la interfaz del túnel IPsec.
- Crear una política LAN → VPN con origen `192.168.10.0/24`, destino `10.20.2.4/32`, servicios HTTP e ICMP y NAT deshabilitado.
- Si se desea iniciar ping desde Azure, crear una política VPN → LAN para ICMP con NAT deshabilitado y los permisos correspondientes en Azure y Linux.
- Verificar que la ruta por defecto hacia Internet permanezca por port1.

No confundir la ruta hacia la IP pública del peer (Internet) con la ruta hacia la aplicación privada (VPN).

## 11. Validación y monitoreo

Desde Ubuntu on-premises:

```bash
ping -c 5 10.20.2.4
curl -I http://10.20.2.4
```

Resultado esperado: respuestas ICMP y HTTP `200 OK` con la instalación predeterminada de Nginx. El servidor web no necesita IP pública para responder por la VPN.

En FortiGate, comprobar las asociaciones IPsec y contadores de tráfico:

```text
get vpn ipsec tunnel summary
diagnose vpn tunnel list
```

Ejecutar el script Python de monitoreo compartido en este repositorio (si está disponible). Ajustar `PING_HOST` a `10.20.2.4` y `HTTP_URL` a `http://10.20.2.4`. Ejecutar `python3 nombre_del_script.py`, sustituyendo el nombre por el archivo real. Observar la disponibilidad ICMP, el estado HTTP y los registros CSV que genere el script. Comparar los resultados con el túnel activo y desactivado.

## 12. Troubleshooting

| Síntoma | Revisar |
| --- | --- |
| IKE no establece | IP pública, UDP 500/4500, NAT-T, PSK, identidades y propuestas |
| IKE activo, sin Child SA / Phase 2 | Selectores, ESP y PFS |
| Túnel activo, sin ping | Rutas, políticas FortiGate, IP forwarding en Azure y Linux, NSG y firewall Linux |
| Solicitudes llegan pero no regresan | UDR de la subred web, selectores y rutas de retorno |
| Ping funciona pero HTTP no | Nginx, TCP 80, NSG y políticas |
| No se instalan paquetes | DNS, conectividad de salida explícita y reglas de seguridad |

Herramientas útiles en Linux: `ip route`, `ip xfrm state`, `ip xfrm policy`, `sudo tcpdump -ni any host 10.20.2.4`.

## 13. Limpieza y costos

Al terminar, guardar las configuraciones sin secretos y eliminar el Resource Group dedicado si ya no se necesita. Confirmar que no quedan discos, IP públicas, NAT Gateway u otros recursos facturables fuera del grupo. Detener y desasignar una VM reduce el costo de cómputo, pero otros recursos pueden seguir generando cargos. Revisar Cost Management + Billing.

## 14. Próximos desafíos

- Añadir una segunda aplicación privada y ampliar los selectores y políticas de manera controlada.
- Implementar HTTPS y monitoreo de latencia HTTP.
- Comparar strongSwan con Azure VPN Gateway administrado.
- Automatizar el despliegue con Terraform o Azure CLI.

**Idea principal:** una infraestructura híbrida segura no depende únicamente de establecer una VPN; requiere routing bidireccional, políticas de seguridad coherentes y validación de extremo a extremo.
