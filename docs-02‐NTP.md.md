# 02 - Implementación del Servicio NTP (Chrony)

## Objetivo

Implementar y configurar el servicio **Chrony** en CentOS Stream para sincronizar la fecha y hora del sistema con servidores NTP, garantizando un reloj preciso para el correcto funcionamiento de los servicios de red.

---

# 1. Introducción

La sincronización de la hora es un aspecto fundamental en la administración de servidores, ya que permite mantener registros (logs) consistentes, autenticar usuarios correctamente y evitar errores en aplicaciones y servicios que dependen del tiempo del sistema.

En esta práctica se utilizó **Chrony**, una herramienta moderna para sincronización horaria que reemplaza a NTP en muchas distribuciones Linux por su mayor precisión y rapidez de sincronización.

---

# 2. Arquitectura del servicio

```text
                Servidor NTP
                      │
                 UDP Puerto 123
                      │
               CentOS Stream
                 (Chronyd)
                      │
           Hora sincronizada
```

---

<img width="1536" height="1024" alt="38579436-fff6-4a2d-a1e2-1acaed7d0f3f" src="https://github.com/user-attachments/assets/9dc74692-8dd1-4c0e-8bab-eead6f0c562c" />

---

# 3. Requisitos

| Recurso | Descripción |
|----------|-------------|
| Sistema Operativo | CentOS Stream |
| Servicio | Chrony |
| Demonio | chronyd |
| Cliente | chronyc |
| Puerto | UDP 123 |

---

# 4. Instalación del servicio

Para instalar Chrony se ejecutó el siguiente comando:

```bash
sudo dnf install chrony -y
```

Una vez finalizada la instalación se habilitó el servicio para iniciar automáticamente junto con el sistema.

```bash
sudo systemctl enable --now chronyd
```

Posteriormente se verificó el estado del servicio.

```bash
sudo systemctl status chronyd
```

---
 
<img width="867" height="762" alt="21a" src="https://github.com/user-attachments/assets/6caa6454-2943-471d-afa4-757f38dffdf2" />


La imagen muestra la instalación del paquete Chrony desde los repositorios oficiales de CentOS Stream, permitiendo disponer del servicio de sincronización horaria.

---

# 5. Configuración del servicio

Después de iniciar el servicio se comprobó el estado de sincronización mediante la utilidad **chronyc**.

Para ello se ejecutó:

```bash
chronyc tracking
```

Este comando permite verificar la referencia utilizada para sincronizar el reloj del sistema, el desfase existente y otros parámetros relacionados con la precisión del tiempo.

---

La salida confirma que el servicio Chrony está sincronizando correctamente el reloj del sistema y muestra información como la referencia utilizada, el desfase y la frecuencia de actualización.

---

Posteriormente se consultaron las fuentes de sincronización configuradas.

```bash
chronyc sources
```

---

Esta evidencia presenta los servidores de tiempo utilizados por Chrony y el estado de cada uno, permitiendo verificar que la sincronización se realiza correctamente.

---

<img width="857" height="757" alt="20a" src="https://github.com/user-attachments/assets/630fa855-1173-46eb-aef8-95482a02fad9" />

---
# 6. Verificación del servicio

Para confirmar que el servicio permanecía activo se ejecutó:

```bash
systemctl is-active chronyd
```


<img width="828" height="172" alt="23" src="https://github.com/user-attachments/assets/278068b1-cf9e-455b-b7e3-fedf725659b7" />

Este comando demuestra que el servicio Chrony se encuentra activo y disponible para mantener sincronizada la fecha y hora del sistema.

---

Posteriormente se verificó la dirección IP asignada al servidor.

```bash
hostname -I
```

---

<img width="907" height="265" alt="30" src="https://github.com/user-attachments/assets/38fd4483-8a14-442a-90ed-87b53044481c" />

La dirección IP obtenida permite identificar el servidor dentro de la red local y verificar la conectividad con otros equipos durante las pruebas realizadas.

---

# 7. Seguridad

Chrony utiliza el puerto **UDP 123** para la sincronización de tiempo.

Durante la práctica se comprobó que el servicio permaneciera protegido mediante las políticas de seguridad del sistema, permitiendo únicamente las comunicaciones necesarias para la sincronización horaria.

El uso de Firewalld y SELinux contribuye a mantener el servicio seguro sin afectar su funcionamiento.

---

# 8. Validación del servicio

Se realizaron las siguientes comprobaciones para verificar el funcionamiento del servicio.

| Validación | Resultado |
|------------|-----------|
| Instalación completada | Correcto |
| Servicio iniciado | Correcto |
| Servicio habilitado | Correcto |
| Sincronización verificada | Correcto |
| Fuentes NTP detectadas | Correcto |

---

# 9. Problemas encontrados

| Problema | Posible causa | Solución |
|-----------|--------------|----------|
| Servicio detenido | Chronyd no iniciado | Iniciar el servicio con `systemctl start chronyd` |
| Sincronización incorrecta | Falta de conectividad | Verificar la conexión a la red |
| No aparecen servidores | Configuración incorrecta | Revisar el archivo `chrony.conf` |
| Hora incorrecta | Retraso inicial | Esperar unos minutos para completar la sincronización |

---

# 10. Conclusiones

La implementación del servicio Chrony permitió mantener sincronizada la fecha y hora del sistema operativo, garantizando un funcionamiento confiable de los servicios instalados.

Las pruebas realizadas confirmaron que el servicio se encontraba activo, correctamente configurado y sincronizando el reloj del sistema mediante servidores NTP disponibles.

---

# Referencias

Red Hat. (s.f.). *Configuring time synchronization using Chrony*. https://docs.redhat.com

The Chrony Project. (s.f.). *Chrony Documentation*. https://chrony.tuxfamily.org/