
README.md

# Práctica 3 - Implementación de Servicios en Red sobre CentOS Stream

## Sistemas Operativos I (Linux)

**Estudiantes:** Juan Diego Sarmiento Tacuri, Tito Adrian Bueno Lucero

**Docente:** Ing. Jonnathan F. Nivicela A.

**Carrera:** Tecnologías de la Información

**Periodo:** Septiembre 2026 - Febrero 2027

---

# Descripción

En esta práctica se implementaron diferentes servicios de red sobre una máquina virtual con CentOS Stream, utilizando VirtualBox en modo Bridge. Durante el desarrollo se configuraron y validaron los servicios SSH, FTP, HTTP y NTP, aplicando además mecanismos de seguridad mediante Firewalld y SELinux.

La documentación presentada sigue el formato de un Runbook Técnico, permitiendo describir el procedimiento de instalación, configuración, validación y solución de problemas de cada servicio implementado.

---

# Objetivo General

Implementar y configurar servicios de red corporativos sobre CentOS Stream mediante un entorno virtualizado, garantizando su correcto funcionamiento mediante políticas de seguridad y procedimientos de validación.

---

# Objetivos Específicos

- Implementar un servidor SSH para administración remota.
- Configurar un servidor FTP mediante VSFTPD con un usuario restringido.
- Implementar un servidor web Apache HTTP.
- Configurar el servicio de sincronización horaria mediante Chrony.
- Aplicar reglas de Firewalld para proteger los servicios.
- Implementar políticas de seguridad utilizando SELinux.
- Validar el correcto funcionamiento de cada servicio mediante pruebas reales.

---

# Arquitectura de la solución

```text
                         Windows 11
                              │
                   VirtualBox (Bridge)
                              │
         ┌────────────────────┴────────────────────┐
         │                                         │
    MobaXterm                               Navegador Web
         │                                         │
         └────────────────────┬────────────────────┘
                              │
                      CentOS Stream
                              │
     ┌─────────────┬─────────────┬─────────────┬─────────────┐
     │             │             │             │
    SSH           FTP          HTTP          Chrony
 Puerto 22      Puerto 21     Puerto 80      UDP 123
```

---

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/b60bad23-b109-4cd8-a10c-e2cd09493c7f" />

**El diagrama de arquitectura se realizo en Draw.io.**
---

# Servicios implementados

| Servicio | Estado |
|----------|--------|
| SSH | Implementado |
| FTP (VSFTPD) | Implementado |
| HTTP (Apache) | Implementado |
| NTP (Chrony) | Implementado |
| Firewalld | Configurado |
| SELinux | Configurado |

---

# Matriz de Puertos

| Servicio | Puerto | Protocolo | Función |
|-----------|---------|-----------|----------|
| SSH | 22 | TCP | Administración remota |
| FTP | 21 | TCP | Transferencia de archivos |
| HTTP | 80 | TCP | Servidor Web |
| NTP | 123 | UDP | Sincronización horaria |

---

# Herramientas utilizadas

- Oracle VM VirtualBox
- CentOS Stream
- MobaXterm
- Apache HTTP Server
- VSFTPD
- Chrony
- Firewalld
- SELinux

---

# Organización del repositorio

```
Practica3-SistemasOperativosI

README.md

docs/

├── 01-SSH.md
├── 02-NTP.md
├── 03-FTP.md
└── 04-HTTP.md

imagenes/

├── ssh/
├── ftp/
├── http/
└── ntp/
```

---

# Evidencias

Las evidencias de cada implementación se encuentran organizadas dentro de cada documento correspondiente al servicio implementado.

Cada captura posee una explicación técnica indicando el objetivo de la prueba realizada.

---

# Conclusiones

- Se implementaron correctamente los servicios de red solicitados en la guía de laboratorio.
- Firewalld permitió controlar el acceso a los diferentes servicios mediante reglas específicas.
- SELinux agregó una capa adicional de seguridad restringiendo el acceso de los servicios únicamente a los recursos autorizados.
- Las pruebas de validación demostraron el correcto funcionamiento de SSH, FTP, HTTP y Chrony.
- La documentación elaborada facilita futuras tareas de administración, mantenimiento y solución de problemas.

---

# Bibliografía

Hidalgo Guijarro, J. V., Arcos Ponce, G. G., & Naranjo Cedeño, J. A. (2022). *Configuración y administración avanzada sobre el Sistema Operativo CentOS 7.0*. Universidad Politécnica Estatal del Carchi.

Red Hat. (s.f.). *Red Hat Enterprise Linux Documentation*.

Apache Software Foundation. (s.f.). *Apache HTTP Server Documentation*.

The Chrony Project. (s.f.). *Chrony Documentation*.

The OpenSSH Project. (s.f.). *OpenSSH Manual Pages*.