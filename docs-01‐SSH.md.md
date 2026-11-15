
# 01 - Implementación del Servicio SSH

## Objetivo

Implementar y configurar el servicio **OpenSSH Server** en CentOS Stream para permitir la administración remota segura del servidor desde un equipo cliente mediante el protocolo SSH, verificando su funcionamiento y aplicando las medidas básicas de seguridad.

---

# 1. Introducción

Secure Shell (SSH) es un protocolo de administración remota que permite establecer conexiones seguras entre un cliente y un servidor mediante el cifrado de la información transmitida. Gracias a este protocolo es posible ejecutar comandos, administrar servicios, transferir archivos y realizar tareas de mantenimiento sin necesidad de acceder físicamente al servidor.

Durante esta práctica se configuró el servicio OpenSSH sobre CentOS Stream, verificando su correcto funcionamiento desde un equipo cliente utilizando MobaXterm.

---

# 2. Arquitectura del servicio

El siguiente esquema representa la arquitectura utilizada durante la implementación del servicio SSH.

```text
Windows 11
      │
      │
 MobaXterm
      │
      │   Puerto TCP 22
      ▼
CentOS Stream
      │
 OpenSSH Server
```

---
<img width="1536" height="1024" alt="a01e083e-d7b2-43c3-b301-5911e8d11f90" src="https://github.com/user-attachments/assets/8f2dc5e3-671f-4f87-b83a-1c48b5766f71" />

---

# 3. Requisitos

Para la implementación del servicio se utilizaron los siguientes componentes.

| Recurso | Descripción |
|----------|-------------|
| Sistema Operativo Cliente | Windows 11 |
| Máquina Virtual | Oracle VM VirtualBox |
| Sistema Operativo Servidor | CentOS Stream |
| Cliente SSH | MobaXterm |
| Servicio | OpenSSH Server |
| Puerto | TCP 22 |

---

# 4. Instalación del servicio

El servicio OpenSSH Server fue instalado y habilitado para iniciar automáticamente junto con el sistema operativo.

Los comandos ejecutados fueron:

```bash
sudo dnf install openssh-server -y
```

```bash
sudo systemctl enable --now sshd
```

Posteriormente se verificó que el servicio se encontrara correctamente iniciado.

```bash
sudo systemctl status sshd
```

---

En evidencia demuestra que el servicio OpenSSH se encuentra activo y ejecutándose correctamente. Además, el servicio está configurado para iniciarse automáticamente durante el arranque del sistema operativo, garantizando la disponibilidad del acceso remoto.

---

# 5. Configuración del servicio

Una vez instalado el servicio se comprobó que el servidor estuviera escuchando conexiones entrantes sobre el puerto TCP 22.

El servicio SSH utiliza este puerto de manera predeterminada para aceptar conexiones remotas seguras.

Para validar el estado del servicio se utilizó:

```bash
sudo systemctl is-active sshd
```

---

En evidencia confirma que el servicio OpenSSH se encuentra completamente operativo y listo para aceptar conexiones remotas desde equipos autorizados.

---

# 6. Administración remota mediante MobaXterm

Una vez iniciado el servicio se estableció una conexión remota desde Windows utilizando MobaXterm.

Durante la autenticación el servidor verificó las credenciales del usuario y permitió el acceso mediante contraseña.

---

El registro del sistema confirma que la autenticación fue realizada correctamente y que el usuario pudo iniciar sesión mediante el protocolo SSH de forma segura.

---



En evidencia muestra que el servidor OpenSSH permanece escuchando solicitudes de conexión sobre las interfaces de red disponibles, permitiendo el acceso remoto desde otros equipos de la red.

---
EVIDENCIA

<img width="852" height="727" alt="28" src="https://github.com/user-attachments/assets/c1794c71-37cd-438c-aa97-8b41d1b9e550" />

---
# 7. Configuración de seguridad

El acceso remoto fue protegido utilizando las herramientas de seguridad incorporadas en CentOS Stream.

## Firewalld

Se verificó que el puerto TCP 22 estuviera habilitado para permitir conexiones SSH.

## SELinux

SELinux permaneció activo durante toda la práctica proporcionando una capa adicional de protección sobre los servicios del sistema.

Estas medidas permiten mantener un acceso remoto seguro sin comprometer la integridad del servidor.

---

# 8. Validación del servicio

Para comprobar el correcto funcionamiento del servicio se realizaron las siguientes verificaciones.

| Prueba | Resultado |
|----------|-----------|
| Servicio iniciado | Correcto |
| Servicio habilitado | Correcto |
| Puerto 22 disponible | Correcto |
| Inicio de sesión mediante SSH | Correcto |
| Administración remota | Correcto |

---

# 9. Problemas encontrados

Durante la implementación pueden presentarse los siguientes inconvenientes.

| Problema | Posible causa | Solución |
|-----------|--------------|----------|
| Connection refused | Servicio detenido | Iniciar sshd |
| Timeout | Puerto bloqueado | Configurar Firewalld |
| Permission denied | Credenciales incorrectas | Verificar usuario y contraseña |
| Host unreachable | Problemas de red | Revisar configuración Bridge |

---

# 10. Conclusiones

La implementación del servicio OpenSSH permitió habilitar la administración remota del servidor CentOS Stream mediante una conexión segura y cifrada. Las pruebas realizadas confirmaron que el servicio se encontraba activo, correctamente configurado y disponible para aceptar conexiones desde el equipo cliente.

El uso de Firewalld y SELinux proporcionó una capa adicional de seguridad, reduciendo el riesgo de accesos no autorizados y garantizando una administración remota confiable del sistema.

---

# Referencias

Red Hat. (s.f.). *Configuring basic system settings*. https://docs.redhat.com

OpenSSH Project. (s.f.). *OpenSSH Manual Pages*. https://www.openssh.com/manual.html
