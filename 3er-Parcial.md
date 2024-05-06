## Pasos para aprovecharnos sobre la vulnerabilidad en un servicio (Puerto 5900) de Metasploitable2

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


## Wazuh
![Wazuh practica](https://github.com/2Biliouscard9/Seguridad-de-Datos/assets/79061389/e628686f-0122-4545-8d83-b43e1a838c0e)

## Utilización de un UTM (Unified Threat Management) para la creación de reglas sobre los servicios del Metasploitable


