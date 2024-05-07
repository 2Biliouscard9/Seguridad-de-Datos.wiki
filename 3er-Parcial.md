# Pasos para aprovecharnos sobre la vulnerabilidad en un servicio (Puerto 5900) de Metasploitable2

*Paso 1: Identificar la dirección IP de Metasploitable*

- Ejecutas el comando ifconfig en Metasploitable para obtener su dirección IP. En este caso, la dirección IP de Metasploitable es 192.168.50.128.

*Paso 2: Uso de Metasploit en Kali Linux*

- Inicias Metasploit con el comando msfconsole.
- Realizas una búsqueda de módulos relacionados con la autenticación VNC usando el comando search vnc_login.
- Seleccionas un módulo específico para explotar la vulnerabilidad con el comando use seguido del número del módulo.
- Revisas las opciones disponibles para el módulo utilizando el comando show options.
- Configuras la dirección IP del objetivo con el comando set rhosts.
- Configuras el nombre de usuario con el comando set USERNAME (en este caso, lo estableces como 'root').
- Ejecutas el exploit con el comando run.

*Paso 3: Conectar con VNC*

- Abres otra terminal y ejecutas el comando vncviewer seguido de la dirección IP de Metasploitable para iniciar la conexión VNC.
- Ingresas la contraseña predeterminada o cualquier otra contraseña que hayas configurado previamente.
- Si la explotación tiene éxito, deberías obtener acceso al sistema Metasploitable como usuario root y poder ejecutar comandos como ls.


# Wazuh
![Wazuh practica](https://github.com/2Biliouscard9/Seguridad-de-Datos/assets/79061389/e628686f-0122-4545-8d83-b43e1a838c0e)

# Guía para Configurar un UTM con Metasploitable 2

## Paso 1: Elegir un UTM

Los **UTM** (Unified Threat Management) son dispositivos que unifican varias funciones de seguridad en un solo dispositivo. Algunos ejemplos populares de UTM son:

1. **pfSense**
2. **OPNsense**
3. **Sophos UTM**
4. **Untangle NG Firewall**
5. **Fortinet FortiGate**

Para fines de esta actividad, **pfSense** es una opción gratuita y ampliamente utilizada, por lo que la usaremos para la guía.

## Paso 2: Descargar e Instalar pfSense

### 2.1 Descargar

Ve al sitio web de pfSense ([pfsense.org/download](https://www.pfsense.org/download/)) y descarga el archivo `.iso` de la versión más reciente. Asegúrate de seleccionar la arquitectura correcta (probablemente **AMD64**) y el formato adecuado (**CD** o **USB**).

### 2.2 Instalar

Para instalar pfSense, sigue las instrucciones en [la guía de instalación oficial](https://docs.netgate.com/pfsense/en/latest/install/install.html). Si estás usando una máquina virtual, asigna al menos **512 MB** de RAM y un disco duro de **4 GB**.

## Paso 3: Configurar pfSense

### 3.1 Configuración Inicial

1. Una vez que pfSense esté instalado, se te pedirá configurar la interfaz **WAN** y **LAN**.
2. Conecta tu red a la interfaz **WAN** y usa la interfaz **LAN** para conectarte a pfSense a través de una computadora.

### 3.2 Acceder a la Interfaz Web

1. Abre un navegador web y accede a la interfaz de pfSense a través de la dirección IP asignada a la interfaz **LAN**.
2. El nombre de usuario predeterminado es `admin` y la contraseña es `pfsense`.

### 3.3 Configurar el Cortafuegos

Vamos a configurar las reglas del cortafuegos en el siguiente paso.

## Paso 4: Configurar Reglas de Firewall para Metasploitable 2

### 4.1 Identificar los Servicios en Metasploitable 2

1. Metasploitable 2 es una máquina virtual vulnerable utilizada para pruebas de seguridad.
2. Los servicios principales incluyen: **FTP** (port 21), **SSH** (port 22), **Telnet** (port 23), **SMTP** (port 25), **HTTP** (port 80), **RPC** (port 111), **MySQL** (port 3306), entre otros.
3. Puedes encontrar una lista detallada de los servicios y puertos ejecutando `nmap` en Metasploitable 2 o revisando la documentación.

### 4.2 Crear las Reglas de Firewall

1. En la interfaz web de pfSense, ve a **Firewall > Rules** y selecciona la pestaña **LAN**.
2. Haz clic en **Add** para añadir una nueva regla.
3. Configura la regla para **permitir** el tráfico en cada uno de los puertos de Metasploitable 2.
4. Por ejemplo:
   - **Action**: `Pass`
   - **Interface**: `LAN`
   - **Address Family**: `IPv4`
   - **Protocol**: `TCP`
   - **Source**: `any`
   - **Destination**: `Metasploitable IP`
   - **Destination Port Range**: `21` (FTP)
   - **Description**: `Allow FTP`
5. Repite este proceso para cada puerto que desees permitir.

## Paso 5: Probar las Reglas

### 5.1 Probar las Conexiones

1. Intenta conectarte a cada uno de los servicios desde una máquina en la red **LAN**.
2. Por ejemplo, usa `telnet` para conectar al puerto 23 (Telnet) en Metasploitable.

### 5.2 Verificar los Registros

1. Puedes revisar los registros de tráfico en pfSense y verificar si las reglas están funcionando correctamente.
2. Ve a **Status > System Logs > Firewall**.
---
![UTM2](https://github.com/2Biliouscard9/Seguridad-de-Datos/assets/79061389/64125ee3-1cd8-4b99-ae0f-5ee599ee051f)

![UTM Definitivo](https://github.com/2Biliouscard9/Seguridad-de-Datos/assets/79061389/92095888-717b-407e-83be-91b300419bb0)


## Resumen

En esta guía, se hizo lo siguiente:

1. Seleccionado un UTM.
2. Instalado y configurado pfSense.
3. Creando reglas de firewall para los servicios de Metasploitable 2.
4. Probado y verificación de las reglas.

Espero que esta guía te sea útil. Si necesitas más detalles o si deseas explorar otros UTM, estaré aquí para ayudar.
