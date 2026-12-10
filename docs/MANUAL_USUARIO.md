# Manual de usuario — ProtectorPDF

**Versión vigente:** `v0.1.0` (Windows 64 bits)  
**Descarga directa del instalador:** [ProtectorPDF-Setup-win64.exe](https://github.com/cormuval/ProtectorPDF/releases/latest/download/ProtectorPDF-Setup-win64.exe)  
**Otras descargas (versión portable ZIP y `SHA256SUMS.txt`):** [GitHub Releases](https://github.com/cormuval/ProtectorPDF/releases/latest)

---

## 1. ¿Qué es ProtectorPDF?

**ProtectorPDF** es una aplicación de escritorio gratuita de Cormuval que permite **unir uno o varios documentos PDF** en el orden que elijas y guardar una **copia nueva protegida con contraseña y cifrado AES-256**.

- **No modifica tus archivos originales.**
- **Funciona 100% en tu computador**, sin conexión a internet y sin subir documentos a servicios externos.
- **No requiere permisos de administrador** ni cuenta de GitHub para descargarla o instalarla.

---

## 2. Descarga e instalación en Windows

### Opción recomendada: Instalador (sin permisos de administrador)

1. Haz clic en el enlace de descarga directa:  
   **[Descargar ProtectorPDF-Setup-win64.exe](https://github.com/cormuval/ProtectorPDF/releases/latest/download/ProtectorPDF-Setup-win64.exe)**
2. Abre la carpeta **Descargas** y haz doble clic en `ProtectorPDF-Setup-win64.exe`.
3. **Aviso de Windows SmartScreen:** como esta versión no cuenta con firma digital comercial, Windows puede mostrar una pantalla azul diciendo *"Windows protegió su PC"*:
   - Haz clic en **Más información**:

     ![Aviso de Windows SmartScreen: hacer clic en Más información](images/01-smartscreen-mas-informacion.png)

   - Luego haz clic en **Ejecutar de todas formas**:

     ![Aviso de Windows SmartScreen: hacer clic en Ejecutar de todas formas](images/02-smartscreen-ejecutar.png)

4. Sigue el asistente en español (**Siguiente → Instalar → Finalizar**).
   - No pedirá clave de administrador.
   - Instala ProtectorPDF en tu usuario y crea el acceso directo en el **Menú Inicio** (y opcionalmente en el **Escritorio**).

> **Alternativa sin instalar (versión portable ZIP):** descarga `ProtectorPDF-vX.Y.Z-win64.zip` desde [GitHub Releases](https://github.com/cormuval/ProtectorPDF/releases/latest), descomprime la carpeta `ProtectorPDF` completa en tu computador y ejecuta `ProtectorPDF.exe`. **No muevas solo el `.exe` fuera de su carpeta**, porque necesita la subcarpeta `_internal`.

---

## 3. Cómo proteger uno o varios PDF (paso a paso)

Abre **ProtectorPDF** desde el Menú Inicio o el Escritorio. Verás la ventana principal:

![Ventana principal inicial de ProtectorPDF](images/03-ventana-inicial.png)

### Paso 1 — Seleccionar y ordenar los archivos PDF

1. Pulsa **Agregar PDF** y elige uno o más archivos `.pdf` desde tu computador.
   - Los archivos deben estar **sin contraseña** y sin daños. Si un PDF ya está protegido o dañado, la aplicación avisará y no lo agregará.
2. Si agregaste varios archivos, revisa el orden en la lista:
   - Usa **Subir**, **Bajar** o **Quitar** hasta dejar el orden exacto que quieres en el documento final.

### Paso 2 — Definir la contraseña de apertura

1. Escribe la contraseña en **Contraseña** y repítela exactamente igual en **Confirmar contraseña**.
   - Puedes usar el botón de mostrar/ocultar si necesitas verificar lo que escribiste.
   - Se respetan mayúsculas, minúsculas, espacios y caracteres especiales tal cual los escribes.
2. **Importante:**
   - **No existe recuperación de contraseña.** Si la olvidas, nadie (ni el equipo de TI) podrá abrir el archivo.
   - **Envía la contraseña por un canal distinto** al usado para enviar el PDF (por ejemplo, si mandas el PDF por correo, envía la clave por mensaje o teléfono).

### Paso 3 — Permisos orientativos (opcional)

Puedes marcar o desmarcar:
- **Permitir imprimir**
- **Permitir copiar texto**
- **Permitir editar / anotar**

*(Estas restricciones son orientativas para lectores PDF estándar; no impiden capturas de pantalla).*

![Ventana de ProtectorPDF lista para proteger dos documentos de ejemplo](images/04-ventana-con-archivos.png)

### Paso 4 — Guardar la copia cifrada

1. Pulsa **Crear PDF protegido**.
2. Elige la carpeta y el nombre del nuevo archivo `.pdf` y pulsa **Guardar**.
   - **Recomendación:** guarda primero en una carpeta local (como **Documentos** o **Escritorio**). Si eliges una carpeta sincronizada (OneDrive, SharePoint, Google Drive o red), la aplicación mostrará una advertencia orientativa.
   - Si alguno de los PDF tiene **firmas digitales**, la aplicación te advertirá antes de continuar, ya que combinar o cifrar nuevamente un documento invalida sus firmas.
3. Espera unos segundos mientras ProtectorPDF genera y verifica el cifrado AES-256. Al terminar, verás el aviso de confirmación:

![Confirmación de PDF protegido creado](images/05-pdf-creado.png)

4. Puedes pulsar **Abrir carpeta** para ir directo al archivo protegido recién creado. Tus archivos originales quedarán intactos.

---

## 4. Verificación con un PDF de prueba (sin datos reales)

Antes de usar ProtectorPDF con documentos reales o sensibles, te recomendamos hacer esta prueba rápida de 1 minuto:

1. **Prepara un PDF de prueba sin datos reales** (por ejemplo, guarda un documento de Word en blanco o con el texto *"Documento de prueba"* como `prueba.pdf`).
2. **Cífralo con ProtectorPDF** siguiendo los pasos de la sección 3, usando una contraseña de prueba (por ejemplo `Prueba2026!`) y guárdalo como `prueba_protegido.pdf`.
3. **Comprueba que bloquea claves incorrectas:** abre `prueba_protegido.pdf` en tu lector de PDF (Edge, Chrome o Adobe Acrobat), escribe una contraseña equivocada y confirma que **no permite abrirlo**.
4. **Comprueba que abre con la clave correcta:** escribe `Prueba2026!` y verifica que el contenido se visualiza correctamente.
5. Verifica que el archivo original `prueba.pdf` sigue abriéndose sin contraseña (sin haber sido modificado).

---

## 5. Preguntas frecuentes y solución de problemas

- **«Me dice que el archivo ya está protegido o está dañado»**  
  ProtectorPDF solo acepta archivos PDF sin contraseña previa. Si el documento ya tenía clave, primero debes obtener una copia sin protección o usar el archivo original.
- **«Olvidé la contraseña del PDF protegido»**  
  Por seguridad, el cifrado AES-256 no tiene clave maestra ni recuperación. Deberás volver a generar el archivo protegido a partir de los PDF originales.
- **«¿Cómo actualizo a una versión más nueva?»**  
  Descarga el nuevo instalador desde el mismo enlace directo y ejecútalo; actualizará tu instalación anterior conservando el acceso directo.
- **«¿Cómo desinstalo ProtectorPDF?»**  
  Abre **Configuración de Windows → Aplicaciones → Aplicaciones instaladas**, busca **ProtectorPDF** y selecciona **Desinstalar**.
