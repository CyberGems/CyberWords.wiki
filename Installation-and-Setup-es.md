[English](Installation-and-Setup) · **Español**

# Instalación y configuración

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 u 11 de 64 bits |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 1 GHz o equivalente |
| **Memoria** | 2 GB |
| **Espacio en disco** | ~100 MB |
| **Entorno de ejecución** | WebView2 Evergreen Runtime (incluido por defecto en Windows 10 y 11) |
| **Privilegios** | Usuario estándar |

## Descarga

Obtén `CyberWords_{version}_x64-setup.exe` o el ZIP portable desde la [lista de versiones](https://github.com/CyberGems/CyberWords/releases). CyberWords está en 0.x, así que todas las versiones se marcan como pre-release: el endpoint `releases/latest` de GitHub no las resuelve y devuelve 404. `SHA256SUMS.txt`, en la misma versión, contiene los checksums de ambos archivos.

## Instalar

1. Ejecuta el setup descargado.
2. Inicia CyberWords desde el menú Inicio. Se queda en la bandeja del sistema y no abre una ventana principal.
3. Pulsa `Alt+Shift+D` sobre una palabra para comprobar que la captura funciona.
4. Abre **Ajustes** para elegir idiomas y fuentes.

## Edición portable

Descomprime el ZIP en cualquier carpeta y ejecuta `CyberWords.exe`. El perfil vive en una carpeta `data` junto al ejecutable, así que la app se puede llevar en un USB. La versión portable nunca modifica el inicio automático de Windows y no descarga actualizaciones por sí sola: usa la acción **Página de la versión** en el aviso para obtener el ZIP nuevo.

## Windows SmartScreen

El instalador no está firmado con Authenticode, así que Windows puede mostrar el diálogo azul «Windows protegió tu PC» en el primer arranque. Es normal en un ejecutable sin firma. Pulsa **Más información** y después **Ejecutar de todos modos** para continuar. Puedes verificar el archivo antes comparando su SHA-256 con `SHA256SUMS.txt`, analizándolo en VirusTotal o compilándolo tú mismo. El código fuente es público.

## Primer arranque

En el primer inicio, CyberWords abre la configuración rápida de tres pasos:

1. **Bienvenida**: elige el idioma de la interfaz, el tema (CyberWords, Gris, Claro o Sistema) y el tinte de acento
2. **Idiomas y captura**: elige los idiomas de origen y destino de la traducción, revisa los atajos predeterminados de consulta y búsqueda rápida y activa opcionalmente la consulta con modificador + clic
3. **Listo**: consejos rápidos para consultar la palabra bajo el cursor, abrir la búsqueda rápida y usar el icono de la bandeja

Usa **Omitir** o `Esc` para terminar antes. Todas las opciones se pueden cambiar más adelante en Ajustes. Para volver a abrirla, usa **Mostrar configuración rápida** desde el menú de ayuda de la ventana principal o desde **Ajustes → Acerca de**.

Al terminar la configuración rápida, el aviso para fijar el icono en la bandeja se abre en su propia ventana pasiva sin quitar el foco a la aplicación activa; marca **No mostrar más** para omitirlo en los siguientes arranques.

## Compilar desde el código

```powershell
git clone https://github.com/CyberGems/CyberWords.git
cd CyberWords
npm install
npm run tauri dev        # desarrollo con recarga en caliente
npm run tauri build      # instalador NSIS y artefactos del actualizador
```

`npm run tauri build` firma los artefactos del actualizador, así que necesita la clave minisign: pon el contenido de `~/.tauri/cyberwords.key` en `TAURI_SIGNING_PRIVATE_KEY`. Sin ella la compilación se detiene en lugar de generar un instalador que el actualizador rechazaría.

Las comprobaciones que usa el workflow de versión son:

| Comando | Uso |
|---|---|
| `npm run format:check` | Formato con Prettier, tolerante con CRLF y LF |
| `npm run i18n:check` | Paridad de claves en los seis idiomas, familias plurales, claves muertas y las etiquetas de bandeja generadas para Rust |
| `node scripts/smoke.mjs` | Invariantes rápidos, sin la app |
| `cargo test --manifest-path src-tauri/Cargo.toml` | Pruebas unitarias de Rust |
| `cargo test --manifest-path src-tauri/Cargo.toml --test providers_live -- --ignored` | Proveedores en vivo |

Las pruebas de proveedores en vivo contactan con los servicios reales y están ignoradas por defecto.

## Desinstalar

Usa el menú de aplicaciones de Windows o el desinstalador del propio setup. Para borrar también tus datos, elimina la carpeta del perfil: `%APPDATA%\CyberWords` en la versión instalada, o la carpeta `data` junto al ejecutable en la portable. Consulta [Historial y caché](History-and-Cache-es).
