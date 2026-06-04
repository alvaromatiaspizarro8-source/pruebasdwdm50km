# Caracterización y Certificación de Enlaces DWDM
* Alvaro Matias Pizarro Castillo
**Institución:** INACAP - Sede La Serena
**Área:** Telecomunicaciones y Redes 


## 1. Objetivos de la Actividad

* **introduccion :** Configurar y certificar un enlace de transporte óptico de 8 canales utilizando la plataforma HT6000 y fibra de 50 km.
Procedimiento de Acceso y Gestión a la Plataforma HTFuture HT6000
Identificación del módulo de administración (NMU): En el chasis del equipo (independientemente de su factor de forma: 1U, 2U o 5U), localice la tarjeta de administración de red (NMU). Este módulo dispone de puertos de gestión Ethernet, generalmente etiquetados como LAN1, LAN2, entre otros.
* **ESQUEMA LOGICO DE LA RED**
<img width="768" height="645" alt="image" src="https://github.com/user-attachments/assets/21fdc4fb-80c2-4f9d-8699-170ac069e6f0" />

Conexión física: Establezca una conexión directa utilizando un cable de red (estándar Cat6) desde el adaptador de red de su equipo informático hacia el puerto LAN1 del módulo NMU. Este es el puerto designado por el fabricante para la gestión local del dispositivo.

Configuración de direccionamiento IP local: Configure una dirección IP estática en el adaptador de red de su computadora. Esta dirección debe pertenecer al mismo segmento lógico de la IP predeterminada de fábrica del chasis HT6000. En ausencia de la documentación técnica o etiquetado físico, se sugiere escanear los segmentos de red habituales, tales como 192.168.1.x o 192.168.0.x.

Acceso mediante Interfaz Gráfica de Usuario (Web GUI): Abra un navegador web estándar e ingrese la dirección IP del equipo en la barra de direcciones. El sistema desplegará el portal de autenticación, donde deberá ingresar las credenciales administrativas predeterminadas (típicamente admin / admin).

Acceso alternativo mediante Línea de Comandos (CLI): En caso de contingencia con el servicio web, la plataforma soporta gestión mediante línea de comandos. Utilice un emulador de terminal (como PuTTY) para establecer una sesión vía Telnet utilizando la IP de gestión. Asimismo, el equipo es compatible con la administración a través del protocolo SNMP o mediante el software NMS (Network Management System) propietario.


* **Instrumentación:** Operar el analizador de espectro RXT-4510, el tester Ethernet MTX150x y herramientas de gestión remota.
* <img width="746" height="596" alt="image" src="https://github.com/user-attachments/assets/57044cd2-bd60-4da2-b90b-8b92b5c58f48" />

Guía Rápida de Operación: Instrumentación y Pruebas de Red
Este documento establece el procedimiento estándar para la operación básica del analizador de espectro óptico RXT-4510, el comprobador de servicios Ethernet MTX150x y sus respectivas herramientas de gestión remota.

1. Operación del Analizador de Espectro Óptico (RXT-4510)
El módulo OSA (Optical Spectrum Analyzer) se utiliza para caracterizar redes WDM (CWDM/DWDM) midiendo la potencia de los canales, las longitudes de onda y la relación señal a ruido óptica (OSNR).

Paso 1: Inspección y limpieza. Antes de cualquier conexión, limpie rigurosamente los conectores de la fibra óptica utilizando herramientas certificadas (lápiz limpiador o casete) para evitar daños en el puerto óptico del equipo.

Paso 2: Conexión física. Inserte la fibra óptica en el puerto de entrada del módulo RXT-4510 asegurando un acople firme.

Paso 3: Configuración de parámetros. Encienda el chasis RXT-1200, navegue hasta la aplicación OSA y configure el rango de longitud de onda (generalmente Banda C o Banda L dependiendo de la red) y la resolución de la medición.

Paso 4: Ejecución del barrido. Inicie la prueba presionando el botón de barrido continuo o único (Sweep/Scan). Observe la gráfica del espectro en pantalla.

Paso 5: Análisis y guardado. Verifique que los picos de potencia (dBm) y el OSNR (dB) estén dentro de los umbrales de diseño. Guarde los resultados en la memoria interna del equipo.



## 3. Diagrama de Bloques de la Maqueta
El siguiente esquema representa la topología del enlace implementado entre los nodos A y B[cite: 1].

```mermaid
graph LR
    A[Nodo A - Transponders HT6000] <-->|Fibra Óptica 50 km| B[Nodo B - Transponders HT6000]
    C[NMU HT6000] --> A
    D[RXT-1200 + RXT-4510] -.-> A
    E[MTX150x] -.-> B
