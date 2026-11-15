# 04 - Implementación del Servicio HTTP (Apache)

## Objetivo

Implementar y configurar el servidor web Apache HTTP Server sobre CentOS Stream, personalizando la página principal del sitio web con información del estudiante y verificando su correcto funcionamiento mediante diferentes pruebas de acceso.

---

# 1. Introducción

Apache HTTP Server es uno de los servidores web más utilizados en el mundo debido a su estabilidad, seguridad y facilidad de configuración. Permite publicar sitios web y aplicaciones para que puedan ser consultados desde otros equipos conectados a la red.

En esta práctica se instaló Apache HTTP Server en CentOS Stream, se personalizó el archivo **index.html** y se verificó el funcionamiento del servicio utilizando diferentes herramientas de validación.

---

# 2. Arquitectura del servicio

```text
                Cliente Web
                     │
             Puerto TCP 80
                     │
             +---------------+
             |  Firewalld    |
             +---------------+
                     │
             +---------------+
             | Apache HTTPD  |
             +---------------+
                     │
             +---------------+
             |   SELinux     |
             +---------------+
                     │
           /var/www/html/index.html
```

---

<img width="1536" height="1024" alt="886b8de4-8e5f-4057-9370-8aa18e8c9aeb" src="https://github.com/user-attachments/assets/df6d866f-82d3-46fa-a873-858d1f9587e1" />

---

# 3. Requisitos

| Recurso | Descripción |
|----------|-------------|
| Sistema Operativo | CentOS Stream |
| Servidor Web | Apache HTTP Server |
| Documento principal | index.html |
| Firewall | Firewalld |
| Seguridad | SELinux |
| Puerto | TCP 80 |

---

# 4. Instalación del servidor Apache

Para instalar el servidor web se utilizó el gestor de paquetes DNF.

```bash
sudo dnf install httpd -y
```

Posteriormente se habilitó el servicio para iniciar automáticamente con el sistema.

```bash
sudo systemctl enable --now httpd
```

Finalmente se comprobó que el servicio estuviera ejecutándose correctamente.

```bash
sudo systemctl status httpd
```

---
<img width="882" height="782" alt="17a" src="https://github.com/user-attachments/assets/9958535a-ea9f-4c86-9a2b-48503ee91cfa" />

La imagen muestra la instalación del servidor Apache HTTP Server desde los repositorios oficiales de CentOS Stream.

---

Se confirma que el servicio Apache fue iniciado correctamente y quedó habilitado para ejecutarse automáticamente durante el arranque del sistema.

---

# 5. Personalización de la página web

Una vez instalado el servidor, se editó el archivo principal del sitio web.

```bash
sudo nano /var/www/html/index.html
```

En este archivo se reemplazó el contenido predeterminado por una página personalizada que incluye el nombre del estudiante y una imagen representativa, cumpliendo con los requisitos establecidos para la práctica.

---

<img width="877" height="767" alt="18a" src="https://github.com/user-attachments/assets/bcab09d2-33e0-401b-885a-e1f64e107922" />


La evidencia muestra la modificación del archivo principal del sitio web, donde se incorporó contenido personalizado para reemplazar la página predeterminada de Apache.

---

# 6. Incorporación de recursos gráficos

Como parte de la personalización del sitio se agregó una imagen almacenada dentro del directorio web.

La imagen fue referenciada desde el código HTML para que pudiera visualizarse correctamente al acceder al servidor.

---

Evidencia la incorporación del recurso gráfico dentro del sitio web, mejorando la presentación de la página desarrollada.

---

# 7. Configuración de seguridad

Para permitir el acceso al servidor web se verificó la configuración del Firewall y las políticas de SELinux.

Firewalld permitió las conexiones HTTP mediante el puerto TCP 80, mientras que SELinux protegió el contenido del directorio web aplicando los contextos de seguridad correspondientes.

Estas configuraciones garantizan que el servicio pueda responder a las solicitudes sin comprometer la seguridad del sistema.

---

# 8. Validación del servicio

Para comprobar el funcionamiento del servidor web se realizaron diferentes pruebas.

La primera consistió en consultar el contenido del servidor mediante el comando:

```bash
curl http://localhost
```

---
<img width="835" height="805" alt="19a" src="https://github.com/user-attachments/assets/8babe519-97d9-4ffd-99ca-150ef8fbce6c" />


La salida obtenida confirma que Apache entrega correctamente el contenido almacenado en el archivo **index.html**, demostrando que el servidor responde a las solicitudes HTTP.

---

Posteriormente se verificó la respuesta del servidor.

---

<img width="841" height="273" alt="25" src="https://github.com/user-attachments/assets/4b2211e6-8606-4827-935e-2ba4b923d2ec" />

El código de estado **200 OK** indica que la solicitud fue procesada correctamente y que el servidor respondió de forma satisfactoria al cliente.

---

<img width="915" height="902" alt="26" src="https://github.com/user-attachments/assets/c307248d-6bb0-486b-8a65-2e719f355fe3" />

<img width="1113" height="747" alt="27" src="https://github.com/user-attachments/assets/798aad27-e6a6-4720-b2c7-444c3872236b" />


La evidencia demuestra que el sitio web desarrollado fue publicado correctamente y puede ser visualizado desde el navegador, cumpliendo con los requisitos establecidos para la práctica.

---

# 9. Resultados obtenidos

| Actividad | Resultado |
|-----------|-----------|
| Instalación de Apache | Correcta |
| Configuración del servicio | Correcta |
| Edición de index.html | Correcta |
| Publicación del sitio | Correcta |
| Validación mediante curl | Correcta |
| Acceso desde navegador | Correcto |

---

# 10. Troubleshooting

| Problema | Posible causa | Solución |
|-----------|--------------|----------|
| Página no disponible | Servicio detenido | Iniciar Apache con `systemctl start httpd` |
| Error 403 Forbidden | Restricciones de SELinux | Restaurar el contexto con `restorecon` |
| No responde el puerto 80 | Firewalld bloquea el servicio | Habilitar HTTP en Firewalld y recargar la configuración |
| Error al cargar imágenes | Ruta incorrecta | Verificar la ubicación del archivo dentro de `/var/www/html` |

---

# 11. Conclusiones

La implementación del servidor Apache HTTP permitió publicar una página web personalizada sobre CentOS Stream, verificando su correcto funcionamiento mediante diferentes pruebas de acceso.

Las validaciones realizadas demostraron que el servicio se encontraba correctamente instalado, habilitado y disponible para atender solicitudes HTTP. Además, la configuración de Firewalld y SELinux permitió mantener el servidor protegido sin afectar su funcionamiento.

La personalización del archivo **index.html** y la incorporación de recursos gráficos permitieron cumplir con los objetivos planteados para la práctica y evidenciar el funcionamiento del servidor web.

---

# Referencias

Apache Software Foundation. (s.f.). *Apache HTTP Server Documentation*. https://httpd.apache.org/docs/

Red Hat. (s.f.). *Managing Web Servers in Red Hat Enterprise Linux*. https://docs.redhat.com