# 📜 Registro de Cambios (Changelog)

Todos los cambios técnicos realizados en el árbol de dispositivos para el **Moto E5 Play Go (pettyl)** se listan aquí.

---

## [14-03-2026] - Limpieza de Vendor y Configuración
* **Limpieza de Binarios:** Se excluyeron los binarios `make_f2fs`, `tinymix` y `tinyplay` de la imagen vendor para optimizar espacio.
* **Optimización ADSP:** Se deshabilitaron librerías ADSP (`libapps_mem_heap`, `libdspCV_skel`, etc.) en `proprietary-files.txt` para evitar conflictos en el empaquetado.
* **Actualización de Build System:** Múltiples ajustes en `BoardConfig.mk` y `systemimg.yml` para mejorar la estabilidad de la compilación en GitHub Actions.
* **Corrección de Rutas:** Se simplificó el mapeo de archivos de Motorola en `pettyl-vendor.mk`.

## [06-03-2026] - Mantenimiento
* **Limpieza de archivos:** Eliminado `Tweaks.7z` y archivos de prueba innecesarios del repositorio.

## [01-03-2026] - Ajustes de Particiones
* **BoardConfig:** Actualizaciones constantes para definir correctamente el tamaño de las particiones y el sistema de archivos.

## [28-02-2026] - Inicio del Proyecto Lineage 17.1
* **Soporte 32 bits:** Creación de configuraciones experimentales para modo de 32 bits (arquitectura original del dispositivo).
* **Build Fixes:** Corrección de errores de Ninja y sincronización de ramas.
* **README:** Configuración inicial del repositorio y documentación básica.

---
> **Nota:** Este changelog se actualiza conforme se realizan merges importantes en la rama `lineage-17.1`.