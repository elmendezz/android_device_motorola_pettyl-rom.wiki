# ❓ Preguntas Frecuentes (FAQ)

Aquí respondemos a las dudas más comunes sobre la ROM para el **Moto E5 Play Go (pettyl)**.

---

### 📱 Sobre el Dispositivo
#### ¿Esta ROM sirve para otros modelos de Moto E5?
No. Solo ha sido probada y desarrollada para el modelo **pettyl** (E5 Play Go). Si intentas instalarla en `james` o `aljeter`, podrías causar un brick.

#### Mi dispositivo tiene 1GB de RAM, ¿la ROM irá fluida?
Estamos trabajando específicamente en optimizaciones para dispositivos de 1GB. Sin embargo, no esperes milagros; te recomendamos no instalar redes sociales pesadas y usar versiones **Lite** o **Go Edition**.

---

### 🛠️ Sobre la Instalación
#### ¿Es necesario desbloquear el bootloader?
Sí, al 100%. Sin el bootloader desbloqueado no puedes flashear el recovery ni la ROM.

#### ¿Puedo usar cualquier TWRP?
Se recomienda usar una versión compatible con la arquitectura de 32 bits o la que publiquemos específicamente en este repositorio para evitar errores de montaje de particiones.

#### Me sale "Error 7" al instalar, ¿qué hago?
Generalmente es un problema de actualización del recovery o que el script de instalación no reconoce tu modelo. Asegúrate de estar usando el recovery recomendado.

---

### ⚙️ Rendimiento y Apps
#### ¿Qué GApps debo instalar?
Debido a la memoria RAM limitada, **RECOMENDAMOS ENFÁTICAMENTE** usar:
* BitGApps (versión Omni/Core)
* MindTheGapps (versión Go)
* OpenGApps (versión Pico)

#### ¿La ROM incluye Root?
No, la ROM viene limpia. Si quieres root, debes flashear el zip de **Magisk** después de instalar la ROM.

#### ¿Funciona la cámara de Motorola original?
Normalmente usamos cámaras basadas en AOSP o GCam Go, ya que la app de Motorola depende de muchas librerías de stock que pueden no ser compatibles.

---

### 🐛 Errores y Soporte
#### Encontré un bug, ¿cómo lo reporto?
No digas solo "no funciona". Por favor, abre un **Issue** en GitHub o envía un mensaje en el grupo con un `logcat` tomado desde tu PC.

#### ¿Cuándo saldrá la próxima actualización?
**ETA (Estimated Time of Arrival):** No damos fechas. Actualizamos cuando el código es estable y tenemos tiempo libre. Recuerda que esto es un proyecto hecho por hobby.

#### ¿Puedo usar esta ROM para "uso diario" (Daily Driver)?
Hasta que no salgamos de la fase "Coming Soon" y el Status esté en verde, te recomendamos tener un respaldo de tus datos, ya que podrían ocurrir cierres inesperados.

---
> **¿Aún tienes dudas?** Únete a nuestro canal de soporte para charlar con otros usuarios.