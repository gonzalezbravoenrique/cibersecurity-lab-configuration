# Laboratorio Kali y Windows en UTM

Kali tiene dos adaptadores. Uno le da salida para actualizar herramientas y el otro la conecta con Windows en la red privada `LAB`. Windows participa únicamente en `LAB`. Esta guía describe el montaje en macOS con el motor **QEMU** de UTM.

```mermaid
flowchart LR
    accTitle: Topología de Kali y Windows en UTM con QEMU
    accDescr: Kali cuenta con una interfaz en Shared Network y otra en LAB. Windows solo pertenece a LAB. Internet y el Mac se alcanzan por la red compartida según sus reglas.
    K["Kali Linux"] <-->|Adaptador 1| N["Shared Network (NAT)"]
    N <--> I(["Internet"])
    N --- M["Mac anfitrión"]
    K <-->|Adaptador 2| L["Host Network LAB"]
    L <--> W["Windows"]
    classDef vm fill:#EAF3F3,stroke:#24676B,color:#123C43,stroke-width:2px
    classDef nat fill:#EAF0FC,stroke:#3A5A90,color:#223955,stroke-width:2px
    classDef lab fill:#FCF1D9,stroke:#896126,color:#533810,stroke-width:2px
    class K,W vm
    class N,I,M nat
    class L lab
```

## Montaje en UTM

1. **Crea `LAB`** en los ajustes de UTM, en *Host Networks*. Con las máquinas apagadas, edita sus adaptadores y comprueba que las dos usan el mismo motor y la misma red personalizada.
2. **Configura Kali** con un primer adaptador en *Shared Network* y un segundo en *Host Only* con *Host Network* = `LAB`. La primera interfaz recibe la ruta de salida. Identifica la segunda con `ip -br addr` y asígnale la dirección de la tabla en su perfil de red.
3. **Configura Windows** con un solo adaptador en *Host Only*, selecciona `LAB` y completa las propiedades IPv4 con los valores de la tabla. Esta modalidad de red personalizada de QEMU requiere direccionamiento manual. [Configuración de red de QEMU](https://docs.getutm.app/settings-qemu/devices/network/network/)

| Interfaz | Red de UTM | IPv4 del ejemplo | Puerta de enlace y DNS |
|---|---|---|---|
| Kali · adaptador 1 | Shared Network | Asignada por la red compartida | Asignados por la red compartida |
| Kali · adaptador 2 | LAB | `192.168.50.10/24` | En blanco |
| Windows · único adaptador | LAB | `192.168.50.20/24` | En blanco |

La máscara de `/24` es `255.255.255.0`. Escoge otra subred privada si `192.168.50.0/24` coincide con la LAN, la VPN o la red compartida del Mac.

**Asignación temporal en Kali.** Si `ip -br addr` identifica `eth1` como el adaptador de `LAB`, estos comandos activan la interfaz y asignan la dirección del ejemplo hasta el reinicio. Para conservarla, guárdala en el perfil de red de esa interfaz.

```bash
sudo ip link set dev eth1 up
sudo ip addr add 192.168.50.10/24 dev eth1
```

## Qué comprobar en las máquinas

| Comprobación | Resultado esperado |
|---|---|
| Interfaces y rutas | Kali muestra dos interfaces y su ruta predeterminada usa la compartida. Windows muestra la dirección de `LAB` y carece de ruta IPv4 o IPv6 por defecto. |
| Comunicación entre invitados | Desde Kali, `ping 192.168.50.20`. Desde Windows, `ping 192.168.50.10`. Una respuesta confirma conectividad entre esos dos puntos. Un silencio también puede deberse al cortafuegos. |
| Reenvío en Kali | Los dos valores de reenvío del bloque siguiente deben ser `0`. Revisa también que no haya puentes, proxies ni reglas de compartición que unan las dos redes. |
| Acceso al anfitrión | En QEMU la red personalizada `LAB` está diseñada para aislar a sus participantes del Mac. La interfaz *Shared Network* de Kali sí comparte red con el anfitrión. |

**En Kali**

```bash
ip -br addr
ip route
ip -6 route
sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding
```

**En Windows (PowerShell)**

```powershell
Get-NetIPConfiguration
Get-NetRoute -AddressFamily IPv4 | Where-Object DestinationPrefix -eq '0.0.0.0/0'
Get-NetRoute -AddressFamily IPv6 | Where-Object DestinationPrefix -eq '::/0'
```

La tabla describe resultados esperados. El repositorio incluye la configuración propuesta y carece de capturas de estas pruebas. Comprueba también las carpetas compartidas y el portapapeles de cada VM. Las reglas de red de UTM no controlan esos canales. [Buenas prácticas iniciales de la práctica](configuraciones-adicionales.md#buenas-prácticas-iniciales)

**Si usas Apple Virtualization**, revisa el modo elegido antes de aplicar el esquema. En macOS 26 o posterior, UTM documenta que las máquinas en *Host Only* con ese motor pueden comunicarse entre sí y con el Mac. [Host Networks en QEMU](https://docs.getutm.app/preferences/macos/) · [Red en Apple Virtualization](https://docs.getutm.app/settings-apple/devices/network/)
