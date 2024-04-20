# Exposiciones

* [Presentación sobre AWS Inspector](https://www.canva.com/design/DAF970tmXxg/kLnM3ttMzcYdSQXpNUIRHA/view?utm_content=DAF970tmXxg&utm_campaign=designshare&utm_medium=link&utm_source=editor)

* [Presentación sobre Spokeo - OSINT](https://www.canva.com/design/DAF970tmXxg/kLnM3ttMzcYdSQXpNUIRHA/view?utm_content=DAF970tmXxg&utm_campaign=designshare&utm_medium=link&utm_source=editor)

----
# Bandit Overwhire
frank@frank-GF63-Thin-10SC:~/Desktop$ ssh bandit1@bandit.labs.overthewire.org -p 2220
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

bandit1@bandit.labs.overthewire.org's password: 

      ,----..            ,----,          .---.
     /   /   \         ,/   .`|         /. ./|
    /   .     :      ,`   .'  :     .--'.  ' ;
   .   /   ;.  \   ;    ;     /    /__./ \ : |
  .   ;   /  ` ; .'___,/    ,' .--'.  '   \' .
  ;   |  ; \ ; | |    :     | /___/ \ |    ' '
  |   :  | ; | ' ;    |.';  ; ;   \  \;      :
  .   |  ' ' ' : `----'  |  |  \   ;  `      |
  '   ;  \; /  |     '   :  ;   .   \    .\  ;
   \   \  ',  /      |   |  '    \   \   ' \ |
    ;   :    /       '   :  |     :   '  |--"
     \   \ .'        ;   |.'       \   \ ;
  www. `---` ver     '---' he       '---" ire.org


Welcome to OverTheWire!

If you find any problems, please report them to the #wargames channel on
discord or IRC.

--[ Playing the games ]--

  This machine might hold several wargames.
  If you are playing "somegame", then:

    * USERNAMES are somegame0, somegame1, ...
    * Most LEVELS are stored in /somegame/.
    * PASSWORDS for each level are stored in /etc/somegame_pass/.

  Write-access to homedirectories is disabled. It is advised to create a
  working directory with a hard-to-guess name in /tmp/.  You can use the
  command "mktemp -d" in order to generate a random and hard to guess
  directory in /tmp/.  Read-access to both /tmp/ is disabled and to /proc
  restricted so that users cannot snoop on eachother. Files and directories
  with easily guessable or short names will be periodically deleted! The /tmp
  directory is regularly wiped.
  Please play nice:

    * don't leave orphan processes running
    * don't leave exploit-files laying around
    * don't annoy other players
    * don't post passwords or spoilers
    * again, DONT POST SPOILERS!
      This includes writeups of your solution on your blog or website!

--[ Tips ]--

  This machine has a 64bit processor and many security-features enabled
  by default, although ASLR has been switched off.  The following
  compiler flags might be interesting:

    -m32                    compile for 32bit
    -fno-stack-protector    disable ProPolice
    -Wl,-z,norelro          disable relro

  In addition, the execstack tool can be used to flag the stack as
  executable on ELF binaries.

  Finally, network-access is limited for most levels by a local
  firewall.

--[ Tools ]--

 For your convenience we have installed a few useful tools which you can find
 in the following locations:

    * gef (https://github.com/hugsy/gef) in /opt/gef/
    * pwndbg (https://github.com/pwndbg/pwndbg) in /opt/pwndbg/
    * peda (https://github.com/longld/peda.git) in /opt/peda/
    * gdbinit (https://github.com/gdbinit/Gdbinit) in /opt/gdbinit/
    * pwntools (https://github.com/Gallopsled/pwntools)
    * radare2 (http://www.radare.org/)

--[ More information ]--

  For more information regarding individual wargames, visit
  http://www.overthewire.org/wargames/

  For support, questions or comments, contact us on discord or IRC.

  Enjoy your stay!


BANDIT 0
---------------------------------------------------------------------------------

bandit0@bandit:~$ ls -alph
total 24K
drwxr-xr-x  2 root    root    4.0K Oct  5 06:19 ./
drwxr-xr-x 70 root    root    4.0K Oct  5 06:20 ../
-rw-r--r--  1 root    root     220 Jan  6  2022 .bash_logout
-rw-r--r--  1 root    root    3.7K Jan  6  2022 .bashrc
-rw-r--r--  1 root    root     807 Jan  6  2022 .profile
-rw-r-----  1 bandit1 bandit0   33 Oct  5 06:19 readme
bandit0@bandit:~$ cat readme
NH2SXQwcBdpmTEzi3bvBHMM9H66vVXjL
bandit0@bandit:~$ exit
logout
Connection to bandit.labs.overthewire.org closed.
frank@frank-GF63-Thin-10SC:~/Desktop$ ssh bandit1@bandit.labs.overthewire.org -p 2220


BANDIT 1
---------------------------------------------------------------------------------

frank@frank-GF63-Thin-10SC:~/Desktop$ ssh bandit1@bandit.labs.overthewire.org -p 2220
bandit1@bandit.labs.overthewire.org's password: 
bandit1@bandit:~$ ls -alph
total 24K
-rw-r-----  1 bandit2 bandit1   33 Oct  5 06:19 -
drwxr-xr-x  2 root    root    4.0K Oct  5 06:19 ./
drwxr-xr-x 70 root    root    4.0K Oct  5 06:20 ../
-rw-r--r--  1 root    root     220 Jan  6  2022 .bash_logout
-rw-r--r--  1 root    root    3.7K Jan  6  2022 .bashrc
-rw-r--r--  1 root    root     807 Jan  6  2022 .profile
bandit1@bandit:~$ cat ./.
cat: ./.: Is a directory
bandit1@bandit:~$ cat ./-
rRGizSaX8Mk1RTb1CNQoXTcYZWU6lgzi
bandit1@bandit:~$ exit
logout
Connection to bandit.labs.overthewire.org closed.



BANDIT 2
---------------------------------------------------------------------------------

frank@frank-GF63-Thin-10SC:~/Desktop$ ssh bandit2@bandit.labs.overthewire.org -p 2220
bandit2@bandit.labs.overthewire.org's password: 
bandit2@bandit:~$ ls
spaces in this filename
bandit2@bandit:~$ ls -l
total 4
-rw-r----- 1 bandit3 bandit2 33 Oct  5 06:19 spaces in this filename
bandit2@bandit:~$ cat spaces in this filename
cat: spaces: No such file or directory
cat: in: No such file or directory
cat: this: No such file or directory
cat: filename: No such file or directory
bandit2@bandit:~$ cat "spaces in this filename"
aBZ0W5EmUfAf7kHTQeOwd8bauFJ2lAiG
bandit2@bandit:~$ exit
logout
Connection to bandit.labs.overthewire.org closed.


BANDIT 3
---------------------------------------------------------------------------------

frank@frank-GF63-Thin-10SC:~/Desktop$ ssh bandit3@bandit.labs.overthewire.org -p 2220
bandit3@bandit.labs.overthewire.org's password: 
bandit3@bandit:~$ ls
inhere
bandit3@bandit:~$ ls -a
.  ..  .bash_logout  .bashrc  inhere  .profile
bandit3@bandit:~$ cat .hidden
cat: .hidden: No such file or directory
bandit3@bandit:~$ cd inhere
bandit3@bandit:~/inhere$ ls
bandit3@bandit:~/inhere$ ls -a
.  ..  .hidden
bandit3@bandit:~/inhere$ cat .hidden
2EW7BBsr6aMMoJ2HjW067dm8EgX26xNe
bandit3@bandit:~/inhere$ exit
logout
Connection to bandit.labs.overthewire.org closed.


BANDIT 4
---------------------------------------------------------------------------------

frank@frank-GF63-Thin-10SC:~/Desktop$ ssh bandit4@bandit.labs.overthewire.org -p 2220
bandit4@bandit.labs.overthewire.org's password: 
bandit4@bandit:~$ ls -alph
total 24K
drwxr-xr-x  3 root root 4.0K Oct  5 06:19 ./
drwxr-xr-x 70 root root 4.0K Oct  5 06:20 ../
-rw-r--r--  1 root root  220 Jan  6  2022 .bash_logout
-rw-r--r--  1 root root 3.7K Jan  6  2022 .bashrc
drwxr-xr-x  2 root root 4.0K Oct  5 06:19 inhere/
-rw-r--r--  1 root root  807 Jan  6  2022 .profile
bandit4@bandit:~$ cd inhere/
bandit4@bandit:~/inhere$ ls
-file00  -file01  -file02  -file03  -file04  -file05  -file06  -file07  -file08  -file09
bandit4@bandit:~/inhere$ file ./*
./-file00: data
./-file01: data
./-file02: data
./-file03: data
./-file04: data
./-file05: data
./-file06: data
./-file07: ASCII text
./-file08: data
./-file09: data
bandit4@bandit:~/inhere$ cat ./-file07
lrIWWI6bB37kxfiCQZqUdOIYfr6eEeqR
bandit4@bandit:~/inhere$ exit
logout
Connection to bandit.labs.overthewire.org closed.

BANDIT 5
---------------------------------------------------------------------------------

frank@frank-GF63-Thin-10SC:~/Desktop$ ssh bandit5@bandit.labs.overthewire.org -p 2220
bandit5@bandit.labs.overthewire.org's password:
bandit5@bandit:~$ ls
inhere
bandit5@bandit:~$ cd inhere/
bandit5@bandit:~/inhere$ ls -l
total 80
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere00
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere01
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere02
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere03
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere04
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere05
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere06
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere07
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere08
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere09
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere10
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere11
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere12
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere13
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere14
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere15
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere16
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere17
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere18
drwxr-x--- 2 root bandit5 4096 Oct  5 06:19 maybehere19
bandit5@bandit:~/inhere$ find !  -executable -size 1033c
./maybehere07/.file2
bandit5@bandit:~/inhere$ file ./maybehere07/.file2
./maybehere07/.file2: ASCII text, with very long lines (1000)
bandit5@bandit:~/inhere$ cat ./maybehere07/.file2
P4L4vucdmLnm8I7Vl7jG1ApGSfjYKqJU
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        bandit5@bandit:~/inhere$ find !  -exit
Command 'xit' not found, did you mean:
  command 'xt' from snap xt (0+git.99c6ce0)
  command 'xwit' from deb xwit (3.4-16)
  command 'xir' from deb libxir-utils (1.4-2ubuntu1)
  command 'vit' from deb vit (2.1.0-2)
  command 'git' from deb git (1:2.34.1-1ubuntu1.10)
  command 'wit' from deb wit (3.01a-4)
See 'snap info <snapname>' for additional versions.
bandit5@bandit:~/inhere$ exit
logout
Connection to bandit.labs.overthewire.org closed. 


----
# Clase de 27/02/2024

## Definición de informática en la nube

- La informática en la nube es la entrega bajo demanda de potencia de cómputo,

## Infraestructura como Software

- La informatica en la nube permite dejar de considerar la infrestructura como hardware y, en cambio, verla (y usarla) como software

## Modelo de informatica tradicional

### Infrestructura como hardware
- Soluciones de hardware
- Requieren espacio, personal, seguridad física, planificación e inversión de capital
Tienen un ciclo largo de adquisición de hardware
- Le exigen aprovisionar capacidad mediante la predicción de los picos.

### Infrestructura como software
- Soluciones de software:
- Son fleibles
- Pueden cambiar de forma más rápida, sencilla, y rentable que las soluciones de hardware.
- Eliminan las tareas pesadas innecesarias.

1. IaaS (infraestructura como servicio)
2. PaaS (plataforma como servicio)
3. SaaS (software como servicio)

Mas control sobre los recursos de TI ---------> Menos control sobre los recursos de TI

## Pizza as a Service 2.0

![image](https://github.com/2Biliouscard9/Seguridad-de-Datos/assets/79061389/3f3f1c98-860a-4468-822c-ebc84d547abe)

Dependerá del nivel de madurez de la empresa cual es el que mejor se adapta.


### Similitudes entre AWS y la TI Tradicional

## Sección 2

### Cambiar sus gastos de capital por gastos variables
- Inversión en centros de datos según la previsiones (bolsa de oro)
- Pague solo por la cantidad que consuma (reloj)

### Economias de escala masivas

Debido al uso acumulado por parte de todos los clientes, AWS puede lograr mayores economías de escala y transferir ahorros a los clientes.

Economías de escala -> Ahorros -> Factura

### Evitar asumir estimaciones sobre capacidad
- Capacidad del servidor sobrestimada
- Capacidad del servidor subestimada
- Ajuste de escala bajo demanda

### Aumentar la velocidad y la agilidad
- Semanas entre la obtención de recursos y la disponibilidad de recursos
- Minutos entre la obtención

### Dejar de gastar dinero en la ejecución y el mantenimiento de centros de datos
- Ejecución de centros de datos <----Inversión----> Empresa y clientes
# Conceptos Claves
- Escalabilidad: que tu sistema puede crecer como tu lo configures
- Elasticidad: lo mismo que escalabilidad, pero puede modificar si usar mas recursos o menos,

----
## Security design principles

1er principio: El de menor privilegio
2do principio: Habilitar la tracibilidad
3er principio: Asegura todas las capas
4to principio: Seguridad automatizada
5to principio: Proteger los datos en transito y en descanso
6to principio: Prepararte para eventos de Seguridad
7mo principio: Minimizar la oleada de ataque

----
## Modelo de responsabilidad compartida

La responsabilidad del clientes es la seguridad en la nube
La responsabilidad de AWS es la seguridad de la nube

---
# Clase del 19/03/2024

## Conceptos

1. Deauth: Un ataque de deautenticación Wi-Fi es un tipo de ataque de denegación de servicio que tiene como objetivo la comunicación entre un usuario y un punto de acceso inalámbrico Wi-Fi.

2. IDS/IPS:

3. WIPS:

https://github.com/mmMikeKn/ESP32-WiFi-tool
