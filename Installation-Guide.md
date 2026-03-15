# 🚀 Guía de Instalación (Installation Guide)

Sigue estos pasos cuidadosamente para instalar la ROM en tu **Moto E5 Play Go**.

---

## 🛑 Requisitos Previos
* **Bootloader Desbloqueado** (Obligatorio).
* Drivers de Motorola y ADB/Fastboot instalados en tu PC.
* Tener el archivo `.zip` de la ROM y el Recovery (`.img`) a mano.

---

## 🛠️ Paso 1: Modo Fastboot y Recovery
1. Apaga el dispositivo completamente.
2. Mantén presionados **Bajar Volumen + Botón de Encendido** hasta que veas el modo Bootloader (el robot de Android).
3. Conecta el teléfono a la PC.
4. Abre una terminal en tu PC y escribe para verificar la conexión:
   `fastboot devices`
5. Flashea el recovery con el siguiente comando:
   `fastboot flash recovery nombre_del_recovery.img`
6. En el teléfono, usa las teclas de volumen para seleccionar **"Recovery Mode"** y presiona Power para entrar.

---

## 🧼 Paso 2: Limpieza (Wipes)
Una vez dentro del recovery (TWRP/OrangeFox):
1. Ve a **Wipe** > **Advanced Wipe**.
2. Selecciona: `Dalvik / Art Cache`, `System`, `Data` y `Cache`.
3. Desliza para confirmar.
4. **Opcional pero recomendado:** Ve a `Wipe` > `Format Data`, escribe `yes` y confirma (esto borrará toda tu memoria interna).

---

## 📦 Paso 3: Instalación de la ROM
1. Ve al menú principal y selecciona **Install**.
2. Busca el archivo `.zip` de la ROM en tu memoria interna o MicroSD.
3. Desliza para confirmar el flash.
4. *(Opcional)* Si vas a instalar **GApps** o **Magisk**, hazlo justo después de la ROM, sin reiniciar.
5. Al terminar, presiona en **Reboot System**.

---

## 💡 Notas Importantes
* **Primer Inicio:** El primer arranque puede tardar entre 5 y 10 minutos. No te desesperes.
* **Cifrado:** Si el recovery te pide contraseña y no la sabes, deberás hacer el `Format Data` mencionado en el Paso 2.