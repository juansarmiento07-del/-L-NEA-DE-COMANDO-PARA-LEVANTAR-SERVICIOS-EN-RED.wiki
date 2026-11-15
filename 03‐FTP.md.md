# 03 - Implementación del Servicio FTP (VSFTPD)

## Objetivo

Implementar y configurar un servidor FTP utilizando **VSFTPD** (Very Secure FTP Daemon) sobre CentOS Stream, permitiendo la transferencia segura de archivos mediante un usuario restringido, aplicando controles de acceso con Firewalld y políticas de seguridad mediante SELinux.

---

# 1. Introducción

El protocolo **FTP (File Transfer Protocol)** permite la transferencia de archivos entre un cliente y un servidor dentro de una red. Aunque es un protocolo ampliamente conocido, requiere una configuración adecuada para garantizar la seguridad del sistema.

En esta práctica se implementó el servicio **VSFTPD**, reconocido por su estabilidad y seguridad. Además, se configuró un usuario exclusivo para FTP, se habilitó el acceso mediante Firewalld y se aplicaron políticas de SELinux para controlar el acceso al directorio compartido.

---

# 2. Arquitectura del servicio

```text
                    Cliente FTP
                         │
                  Puerto TCP 21
                         │
                  +----------------+
                  |  Firewalld     |
                  +----------------+
                         │
                  +----------------+
                  |   VSFTPD       |
                  +----------------+
                         │
                  +----------------+
                  |    SELinux     |
                  +----------------+
                         │
                  Directorio FTP
```

---
<img width="1536" height="1024" alt="65709da8-c75e-4b26-8acc-17c48e556db5" src="https://github.com/user-attachments/assets/3ec4e802-5a47-484e-9058-b416ca1bade5" />

---

# 3. Requisitos

| Recurso | Descripción |
|----------|-------------|
| Sistema Operativo | CentOS Stream |
| Servicio | VSFTPD |
| Cliente | Curl |
| Firewall | Firewalld |
| Seguridad | SELinux |
| Puerto | TCP 21 |

---

# 4. Instalación del servicio VSFTPD

Para instalar el servidor FTP se utilizó el administrador de paquetes DNF.

```bash
sudo dnf install vsftpd -y
```

Finalizada la instalación, el servicio fue habilitado para ejecutarse automáticamente durante el inicio del sistema.

```bash
sudo systemctl enable --now vsftpd
```

Posteriormente se verificó su estado mediante:

```bash
sudo systemctl status vsftpd
```

La verificación permitió confirmar que el servicio se encontraba activo y listo para aceptar conexiones FTP.

---
<img width="1267" height="721" alt="4a" src="https://github.com/user-attachments/assets/b02b8d89-b64a-4935-95de-133e7d5b7794" />


Este comando evidencia la instalación exitosa del paquete **VSFTPD** desde los repositorios oficiales de CentOS Stream, incorporando el servicio FTP al sistema.

---

<img width="931" height="417" alt="5a" src="https://github.com/user-attachments/assets/623b2d1b-8d97-48f1-8db6-b70f8c6f6dd2" />

La evidencia confirma que el servicio fue iniciado correctamente y quedó configurado para ejecutarse automáticamente cada vez que el sistema operativo inicie.

---

# 5. Creación del usuario FTP

Por motivos de seguridad se creó un usuario exclusivo para acceder al servicio FTP.

El usuario fue configurado con una shell restringida para impedir el acceso interactivo al sistema operativo.

Los comandos utilizados fueron:

```bash
sudo useradd -m -s /sbin/nologin ftp_juan_adrian
```

```bash
sudo passwd ftp_juan_adrian
```

El uso de `/sbin/nologin` garantiza que el usuario solo pueda utilizar el servicio FTP y no iniciar sesión directamente en el sistema.

---

 El comando hace la creación del usuario dedicado al servicio FTP, separando el acceso a los archivos del resto de usuarios del sistema.

---

En esta evidencia se asigna una contraseña segura al usuario FTP, requisito indispensable para permitir la autenticación durante las conexiones al servidor.

---
<img width="1296" height="425" alt="6a" src="https://github.com/user-attachments/assets/7a935179-455b-4450-bd65-ae4bbebea0fb" />


La configuración de la shell restringida impide que el usuario pueda acceder mediante una sesión interactiva en el sistema operativo, aumentando la seguridad del servidor y limitando su uso exclusivamente al servicio FTP.

---

# 6. Configuración inicial del directorio FTP

Una vez creado el usuario, se preparó el directorio donde se almacenarán los archivos compartidos mediante el servicio FTP.

En las siguientes secciones se configurará el archivo **vsftpd.conf**, las reglas de Firewalld y las políticas de SELinux para permitir el acceso seguro a dicho directorio.

---

# 7. Configuración del servidor VSFTPD

Después de instalar el servicio fue necesario modificar el archivo principal de configuración para permitir el acceso de los usuarios locales y definir el comportamiento del servidor FTP.

El archivo de configuración utilizado fue:

```bash
sudo nano /etc/vsftpd/vsftpd.conf
```

En este archivo se configuraron las opciones necesarias para permitir la autenticación de usuarios locales, habilitar la escritura sobre el directorio autorizado y establecer un entorno seguro para la transferencia de archivos.

---

Se observa la modificación del archivo principal de configuración de VSFTPD. Aquí se establecen los parámetros que controlan el funcionamiento del servicio FTP y las políticas de acceso para los usuarios autorizados.

---

Una vez finalizada la configuración se reinició el servicio para aplicar los cambios realizados.

```bash
sudo systemctl restart vsftpd
```

Posteriormente se verificó nuevamente el estado del servicio.

```bash
sudo systemctl status vsftpd
```

---

<img width="1227" height="442" alt="7a" src="https://github.com/user-attachments/assets/7aac806d-01a5-4d4f-be3c-988bcde4b028" />


La evidencia confirma que la nueva configuración fue aplicada correctamente y que el servicio continúa ejecutándose sin errores.

---

# 8. Configuración del Firewall (Firewalld)

Para permitir las conexiones FTP fue necesario habilitar el servicio correspondiente en Firewalld.

Se ejecutaron los siguientes comandos:

```bash
sudo firewall-cmd --permanent --add-service=ftp
```

```bash
sudo firewall-cmd --reload
```

Finalmente se verificó la configuración activa del firewall.

```bash
sudo firewall-cmd --list-services
```

El objetivo fue permitir el tráfico por el puerto TCP 21 sin comprometer la seguridad del servidor.

---

<img width="1567" height="520" alt="8a" src="https://github.com/user-attachments/assets/751dd426-f4ea-45c7-867e-85939b8c9257" />


La imagen muestra la habilitación permanente del servicio FTP en Firewalld y la recarga de la configuración para aplicar los cambios.

---

# 9. Configuración de SELinux

SELinux proporciona una capa adicional de seguridad controlando el acceso de los procesos a los recursos del sistema.

Para permitir que VSFTPD pudiera escribir sobre el directorio compartido fue necesario consultar y modificar determinadas políticas.

Primero se verificó el estado de los booleanos relacionados con FTP.

```bash
getsebool -a | grep ftp
```

---

<img width="862" height="330" alt="9a" src="https://github.com/user-attachments/assets/8bed09c0-18b1-4966-80b8-0ee895c75d2b" />

Esta evidencia muestra el estado de los booleanos de SELinux relacionados con el servicio FTP, permitiendo conocer qué operaciones están autorizadas antes de realizar modificaciones.

---

Posteriormente se habilitaron los permisos necesarios para permitir la escritura en el directorio compartido.

```bash
sudo setsebool -P ftpd_full_access on
```

> **Nota:** Si en tu práctica utilizaste otro booleano (por ejemplo `allow_ftpd_anon_write`), deja exactamente el comando que aparece en tus capturas.

---

<img width="796" height="62" alt="10a" src="https://github.com/user-attachments/assets/10006a77-724d-4cb7-88a6-a351d28fba5c" />

La modificación del booleano correspondiente permitió que el servicio FTP pudiera acceder al directorio autorizado respetando las políticas de seguridad definidas por SELinux.

---

# 10. Contexto de seguridad del directorio

Además de modificar los booleanos fue necesario asignar el contexto de seguridad correcto al directorio utilizado por el servicio FTP.

Para ello se ejecutó:

```bash
sudo semanage fcontext
```

Posteriormente se aplicó el nuevo contexto mediante:

```bash
sudo restorecon
```

Estas acciones garantizan que SELinux reconozca el directorio como un recurso autorizado para el servicio FTP.

---

Se raliza la asignación del contexto de seguridad adecuado al directorio utilizado por VSFTPD, permitiendo el acceso controlado según las políticas de SELinux.

---

<img width="965" height="363" alt="14a" src="https://github.com/user-attachments/assets/0b405619-b01f-4491-96ad-72d188a030c5" />

La aplicación de `restorecon` actualiza las etiquetas de seguridad del directorio para que coincidan con la política definida en SELinux, asegurando el correcto funcionamiento del servicio FTP.

---

# 11. Verificación de permisos

Finalmente se verificaron los permisos y el contexto de seguridad del directorio compartido mediante comandos de inspección.

Estas comprobaciones permiten confirmar que el servidor cuenta con los permisos necesarios para realizar operaciones de lectura y escritura sin vulnerar las políticas de seguridad establecidas.

---

<img width="911" height="167" alt="11a" src="https://github.com/user-attachments/assets/5ae2c033-3df3-4c05-a3be-6fe944fd6b01" />

La evidencia muestra los permisos del directorio y el contexto de seguridad asignado por SELinux, confirmando que el recurso se encuentra correctamente preparado para ser utilizado por el servicio FTP.

---

# 12. Pruebas de aceptación del servicio

Una vez finalizada la configuración del servidor FTP se realizaron diferentes pruebas para comprobar el correcto funcionamiento del servicio y verificar que el usuario autorizado pudiera acceder al directorio compartido.

Las pruebas consistieron en establecer una conexión con el servidor, listar el contenido del directorio y realizar la transferencia de archivos.

---

## 12.1 Verificación de conexión

Se comprobó que el servidor respondiera correctamente a las solicitudes realizadas desde el cliente.

Para ello se utilizó el comando:

```bash
curl ftp://localhost
```

Esta prueba permitió verificar que el servicio VSFTPD se encontraba disponible y aceptaba conexiones.

---

<img width="850" height="250" alt="16a" src="https://github.com/user-attachments/assets/58cf62c8-e553-4f30-95d6-f1d63768b7b0" />

La evidencia confirma que el servidor FTP responde correctamente a las solicitudes realizadas por el cliente, indicando que el servicio está disponible y funcionando.

---

## 12.2 Transferencia de archivos

Posteriormente se realizó la carga de un archivo de prueba hacia el servidor FTP utilizando el usuario configurado durante la práctica.

El objetivo fue comprobar que el usuario tuviera permisos de escritura sobre el directorio compartido.

---

Demuestra que el usuario autenticado pudo cargar correctamente el archivo al servidor FTP, confirmando que los permisos de escritura fueron configurados adecuadamente.

---

## 12.3 Verificación del contenido

Finalmente se verificó que el archivo transferido estuviera disponible dentro del directorio compartido.

Esta comprobación confirma que el proceso de transferencia se realizó correctamente y que el servidor almacena los archivos recibidos.

---

<img width="852" height="727" alt="28" src="https://github.com/user-attachments/assets/423d1d24-d3b2-4f30-a33a-0146c17861f3" />


La evidencia confirma que el archivo fue almacenado correctamente dentro del servidor FTP y puede ser consultado por los usuarios autorizados.

---

# 13. Resultados obtenidos

Durante la implementación del servicio FTP se alcanzaron los siguientes resultados.

| Actividad | Resultado |
|-----------|-----------|
| Instalación de VSFTPD | Correcta |
| Creación del usuario FTP | Correcta |
| Configuración del servicio | Correcta |
| Configuración de Firewalld | Correcta |
| Configuración de SELinux | Correcta |
| Acceso mediante FTP | Correcto |
| Transferencia de archivos | Correcta |
| Verificación del directorio | Correcta |

---

# 14. Troubleshooting

Durante la implementación de un servidor FTP pueden presentarse diferentes inconvenientes. En la siguiente tabla se describen algunos problemas comunes y sus posibles soluciones.

| Problema | Posible causa | Solución |
|-----------|--------------|----------|
| No es posible conectarse al servidor FTP | El servicio VSFTPD no está iniciado | Iniciar el servicio con `systemctl start vsftpd` |
| Error de autenticación | Usuario o contraseña incorrectos | Verificar las credenciales del usuario FTP |
| Acceso denegado al directorio | Restricciones de SELinux | Revisar los contextos de seguridad y aplicar `restorecon` |
| No se permite la escritura | Booleanos de SELinux deshabilitados | Configurar el booleano correspondiente con `setsebool` |
| El puerto 21 no responde | Firewalld bloquea el servicio | Habilitar el servicio FTP y recargar Firewalld |

---

# 15. Buenas prácticas implementadas

Durante la práctica se aplicaron diferentes medidas para fortalecer la seguridad del servidor FTP.

- Se creó un usuario exclusivo para el servicio FTP.
- Se restringió el acceso interactivo mediante `/sbin/nologin`.
- Se utilizaron las políticas de seguridad de SELinux.
- Se habilitó únicamente el servicio FTP en Firewalld.
- Se verificó el contexto de seguridad del directorio compartido.
- Se comprobó el correcto funcionamiento del servicio mediante pruebas de transferencia.

Estas prácticas permiten reducir los riesgos de seguridad y garantizan una administración más controlada del servicio.

---

# 16. Conclusiones

La implementación del servidor FTP mediante VSFTPD permitió habilitar un mecanismo seguro para la transferencia de archivos dentro de la red.

Las pruebas realizadas demostraron que el servicio fue instalado correctamente, el usuario pudo autenticarse sin inconvenientes y la transferencia de archivos se efectuó satisfactoriamente.

La aplicación de Firewalld y SELinux proporcionó un nivel adicional de protección, permitiendo controlar el acceso al servicio y restringir las operaciones únicamente a los recursos autorizados.

Finalmente, la validación de cada etapa permitió comprobar el correcto funcionamiento del servidor FTP y el cumplimiento de los objetivos planteados para la práctica.

---

# Referencias

Red Hat. (s.f.). *Managing file transfer services*. https://docs.redhat.com

Red Hat. (s.f.). *SELinux User Guide*. https://docs.redhat.com

The VSFTPD Project. (s.f.). *VSFTPD Documentation*. https://security.appspot.com/vsftpd.html