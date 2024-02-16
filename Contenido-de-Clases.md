# Wiki de Seguridad Informática

## Fecha de la clase: 20/01/2024

### Tarea #995 - Conceptos Básicos de Seguridad

#### Triada CIA

1. **Confidencialidad:** Garantiza que la información es accesible solo para aquellos autorizados a verla. Se protege mediante contraseñas, cifrado, y control de acceso.
2. **Integridad:** Asegura que la información sea precisa y completa, y que no ha sido modificada de manera no autorizada.
3. **Disponibilidad:** Se refiere a que la información esté disponible y accesible para los usuarios autorizados cuando la necesiten.

<p align="center">
    <img src="https://github.com/2Biliouscard9/Seguridad-de-Datos/assets/79061389/d828b636-c71b-4443-94f2-7aa8641e0730" width="300" height="300">
</p>

---

- **Riesgo:** Probabilidad de que una amenaza explote una vulnerabilidad causando daño.
- **MFA (Autenticación Multifactor):** Método de seguridad que requiere múltiples formas de verificación.
- **Vulnerabilidad:** Debilidad en un sistema que puede ser explotada por una amenaza.
- **Amenaza:** Potencial de daño a un sistema o información.
- **Impacto:** El daño potencial o real causado por una amenaza.

<p align="center">
    <img src="https://github.com/2Biliouscard9/Seguridad-de-Datos/assets/79061389/7d807b0a-574c-4e47-bc9f-9aae6199c9f0" width="300" height="300">
</p>

---

### Tipos de Hackers

- **Black Hats:** Hackers con intenciones maliciosas, violan la seguridad por beneficio personal o daño.
- **White Hats:** Hackers éticos que buscan mejorar la seguridad.
- **Gray Hats:** Operan entre el bien y el mal, a menudo sin malicia pero sin permiso explícito.
- **Suicide Hackers:** Realizan ataques sin miedo a las consecuencias legales.
- **Script Kiddies:** Individuos con poco conocimiento, utilizan herramientas desarrolladas por otros.
- **Spy Hackers:** Espías que roban información.
- **Cyber Terrorists:** Buscan causar daño o miedo por motivos políticos o ideológicos.
- **State Sponsored Hackers:** Hackers apoyados por gobiernos para realizar espionaje o ciberataques.

<p align="center">
    <img src="https://github.com/2Biliouscard9/Seguridad-de-Datos/assets/79061389/08a72dea-6650-4d8f-838b-3c78b0b5e440" width="300" height="300">
</p>

## Fecha de la clase: 23/01/2024

- **Hack Value (Valor del Hackeo):** Es la noción entre los hackers de que algo vale la pena hacer o es interesante.
- **Target of Evaluation (Objetivo de Evaluación):** Un sistema de TI, producto o componente que es identificado/sometido a una evaluación de seguridad requerida.
- **Exploit (Explotación):** Una manera definida de violar la seguridad de un sistema de TI a través de una vulnerabilidad.
- **Zero-Day Attack (Ataque de Día Cero):** Un ataque que explota vulnerabilidades de aplicaciones informáticas antes de que el desarrollador de software lance un parche para la vulnerabilidad.
- **Vulnerability (Vulnerabilidad):** Existencia de una debilidad, diseño o error de implementación que puede llevar a un evento inesperado e indeseable comprometiendo la seguridad del sistema.
- **Daisy Chaining (Encadenamiento de Margaritas):** Hackers que logran robar bases de datos suelen completar su tarea y luego retroceder para cubrir sus huellas destruyendo registros, etc.
- **Builtwith:** Página para ver información detallada de ciertas direcciones de red.

### Conceptos Adicionales

- **SIEMS (Sistema de Información de Eventos y Gestión de Seguridad):** Herramientas que proporcionan una visión en tiempo real de la actividad de seguridad de una organización.
- **IDS (Sistema de Detección de Intrusos) VS IPS (Sistema de Prevención de Intrusos):**
  - **IDS:** Monitorea el tráfico de red buscando actividades sospechosas.
  - **IPS:** Actúa para prevenir o bloquear esas actividades sospechosas.

#### Línea de tiempo

Confidencialidad > Integridad > Disponibilidad > Autenticidad > No Repudio > Sujeto.

---

## Fecha de la clase: 06/02/2024

### Modelo OSI

- **Aplicación:** HTML, SMTP, FTP
- **Presentación:** XML, JSON, XLS, TXT
- **Sesión:** Maneja las sesiones
- **Transporte:** Ports
- **Red:** IP, Routers
- **Enlace de Datos:** MAC Address, Switches
- **Física:** Medio, NIC, HUB

#### 3 Tipos de Tráfico

- **Unicast:** 1 a 1
- **Broadcast:** 1 a varios
- **Multicast:** 1 a muchos

#### Herramientas y Técnicas

- **Mac Spoofing:** Técnica donde se cambia la dirección MAC de una interfaz de red.
- **Benchmarx:** Herramienta para comparar y evaluar el rendimiento de diferentes sistemas o dispositivos.
- **NetStat:** Herramienta de línea de comandos para monitorear conexiones de red.
  - `netstat -a -n -p TCP`
  - `netstat -hpn`

---

# Vectores de Ataque

Son aquellos orígenes o escenarios en donde tu sistema está expuesto.

- **Sistema de Información**
  - Amenazas de Red
  - Amenazas de Host
  - Amenazas de Aplicación

- **Fork Bomb:** Un tipo de ataque que consume los recursos del sistema al crear un gran número de procesos muy rápidamente.
- **Caja Negra:** Método de prueba en el que el evaluador no tiene conocimiento interno del sistema.
- **Caja Blanca:** Método de prueba en el que el evaluador tiene conocimiento completo del sistema.
- **Caja Gris:** Método de prueba que es una combinación de Caja Negra y Caja Blanca.

---
# 16/02/2024

Stack de stp y modelo OSI:

En la capa física tenemos las NIC que son las capas network


netstat: código para verificar o saber mis puertos abiertos o expuestos en mi equipo de forma local.
nmap: nos permite conocer de forma remota saber los puertos abiertos de un equipo de forma remota

nmap 127.0.0.1 -> va a escanear los puertos mas bajitos (0 - 1024)
nmap -p hostname -> va a escanear todos los puertos

scanme.map.org

## Las fases del Pentesting (Offensive Security)
- BlackBox
- WhiteBox
- GrayBox
- Internal
- External

Reconocimiento (Footprinting)
Escaneo (nmap) (Vulnerability Management)
- LUA 
- Instalar metasploitable2
- The Hacker PlayBook 2 (THP2)
- pkg install nmap

-sv
nmap scanme.nmap.org
ssh22 6.6
http80 apache 2.4
->9929

Ganar Acceso
Preservar Acceso
Cubrir tus huellas

Cómo tener una contraseña segura
- A_Z
- a_z
- Caracteres Especiales
- Longitud de 13
- Historial

Password Manager
shodan.io
OSINT TOOLS

Herramientas para Reconocimiento
- crawlers
- demo