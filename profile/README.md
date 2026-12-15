<p align="center">
  <img src="https://raw.githubusercontent.com/Open-Cosmic-Project/.github/HEAD/profile/assets/banner.svg" alt="CosmicOS · Open Cosmic Project" width="100%">
</p>

<p align="center">
  <b>Un sistema operativo móvil libre, con kernel Linux y gestor de paquetes propio.</b><br>
  Sin APKs, sin servicios de Google y con todo el código abierto.
</p>

<p align="center">
  <a href="https://github.com/Open-Cosmic-Project/Cosmic-Manifest">Descargar el árbol</a> ·
  <a href="https://github.com/Open-Cosmic-Project/Docs">Documentación</a> ·
  <a href="https://github.com/Open-Cosmic-Project/Kernel">Kernel</a> ·
  <a href="https://github.com/Open-Cosmic-Project/Pkg">SPS</a>
</p>

> **Estado: experimental.** Todo el desarrollo está en la rama `eventhorizon`. Todavía no hay dispositivos soportados ni imágenes para instalar.


<h2 align="center">🌌 ¿Qué es CosmicOS?</h2>

&nbsp;

CosmicOS es una alternativa a Android e iOS pensada primero para el **móvil** y después para el escritorio. Parte de una idea: lo que corre en tu teléfono debería ser auditable, y el usuario debería poder desbloquearlo, cambiarlo y volver a bloquearlo.

| Principio | Qué significa |
|---|---|
| **Kernel mínimo** | Linux 6.18 LTS podado a `arm64` y `riscv`, con parámetros fijos en la compilación |
| **Paquetes nativos** | Paquetes `.sps`: un binario nativo más un `Manifest.json` con permisos y bibliotecas mínimas |
| **Aislamiento por defecto** | Cada app y cada demonio en su propio sandbox, con SELinux, namespaces y Landlock |
| **Sin Google** | Sin GMS ni APKs; notificaciones push propias y autoalojables; casi nada sale del teléfono |
| **Tuyo de verdad** | Bootloader desbloqueable y relockable, sin eFUSE que impida bajar de versión |
| **Código abierto** | Copyleft (GPL, AGPL) donde protege la apertura del sistema y licencias más permisivas en la configuración |


<h2 align="center">🧱 Arquitectura</h2>

&nbsp;

<p align="center">
  <img src="https://raw.githubusercontent.com/Open-Cosmic-Project/.github/HEAD/profile/assets/arquitectura.svg" alt="Capas de CosmicOS: apps, interfaz, demonios, núcleo, kernel y hardware" width="100%">
</p>

- **`cinitd`** es el init (PID 1), escrito en Rust y sin systemd.
- **`kernel.root`** es un supervisor de solo lectura: reinicia en su sandbox los procesos que se cuelgan, y no se puede matar ni siendo root (salvo en modo Desarrollador).
- **`clauncher`** aplica la política del manifiesto de cada app y hace `exec`.
- Los **demonios** (`c<nombre>d`) son procesos pequeños y aislados: logging, notificaciones, permisos, energía, ajustes, actualizaciones, push y firewall.


<h2 align="center">🛰️ Canales de publicación</h2>

&nbsp;

<p align="center">
  <img src="https://raw.githubusercontent.com/Open-Cosmic-Project/.github/HEAD/profile/assets/canales.svg" alt="Canales: EventHorizon, Quasar, Pulsar, Nebula y Singularity" width="100%">
</p>

La rama del manifest es el canal. Hoy todo vive en `eventhorizon`; cuando el sistema madure, la rama por defecto pasará a `quasar`.

| Canal | Para qué |
|---|---|
| `eventhorizon` | Ultraexperimental. De aquí pueden salir cambios que luego suben de canal |
| `quasar` | Rolling: cada commit es una actualización |
| `pulsar` | Beta |
| `nebula` | Estable |
| `singularity` | LTS |


<h2 align="center">📦 Repositorios</h2>

&nbsp;

Cada carpeta del árbol es un repositorio.

| Repositorio | Contenido | Lenguajes | Licencia |
|---|---|---|---|
| [**Core**](https://github.com/Open-Cosmic-Project/Core) | `cinitd`, `kernel.root`, `clauncher`, `cdevd`, `corchd` | Rust, Go | GPL-3.0 |
| [**ToolChain**](https://github.com/Open-Cosmic-Project/ToolChain) | sysroots (arm64, risc-v64), scripts de pre compilacipón, ETC | C, Shell(Bash/Zsh) | GPL-3.0 |
| [**Daemons**](https://github.com/Open-Cosmic-Project/Daemons) | Demonios del sistema | Rust | AGPL-3.0 |
| [**UI**](https://github.com/Open-Cosmic-Project/UI) | PhanteonWM, CreationDE, teclado, pantalla de arranque | Rust, C++ | GPL-3.0 |
| [**Pkg**](https://github.com/Open-Cosmic-Project/Pkg) | SPS, el gestor de paquetes | Rust | GPL-3.0 |
| [**Tools**](https://github.com/Open-Cosmic-Project/Tools) | `cosmic-build`, `cosmic-repo`, `cosmic-flash`, `fastboot`, `cad` | Go, Rust, C++ | GPL-3.0 |
| [**Kernel**](https://github.com/Open-Cosmic-Project/Kernel) | Linux 6.18 LTS purgado, configuraciones y scripts | C | GPL-2.0 y GPL-3.0 |
| [**Libs**](https://github.com/Open-Cosmic-Project/Libs) | `cosmic-core`, `cosmic-usb` | Rust, C | LGPL-2.1 |
| [**Sdk**](https://github.com/Open-Cosmic-Project/Sdk) | SDK para desarrollar apps | Rust | LGPL-2.1 |
| [**Patches**](https://github.com/Open-Cosmic-Project/Patches) | Parches de Chromium y Qt | — | LGPL-2.1 |
| [**Device**](https://github.com/Open-Cosmic-Project/Device) | Firmware y paquetes por dispositivo | — | MIT |
| [**Cosmic-Workspace**](https://github.com/Open-Cosmic-Project/Cosmic-Workspace) | `Cargo.toml` y configuración de Rust de la raíz | — | MIT |
| [**Cosmic-Manifest**](https://github.com/Open-Cosmic-Project/Cosmic-Manifest) | Manifest de `repo` para bajar todo el árbol | — | BSD-3-Clause |
| [**Docs**](https://github.com/Open-Cosmic-Project/Docs) | Especificación y guías | — | CC0 |

El kernel lleva GPL-2.0 (obligatoria) y el resto del repositorio `Kernel`, GPL-3.0. Los demonios van con AGPL-3.0, y las bibliotecas y el SDK con LGPL-2.1 para que las apps de terceros puedan usarlos. La configuración (`Cosmic-Workspace`, `Device`) es MIT y el manifiesto, BSD-3-Clause.


<h2 align="center">⬇️ Descargar y compilar</h2>

&nbsp;

Necesitas [`repo`](https://gerrit.googlesource.com/git-repo), Rust y Go.

```sh
mkdir cosmicos && cd cosmicos
repo init -u https://github.com/Open-Cosmic-Project/Cosmic-Manifest.git -b eventhorizon -g desktop-dev
repo sync -j4

cargo check                  # el hito 1
./cosmic-build milestone1    # compila el hito 1
```

`desktop-dev` trae todos los crates de Rust. El kernel (≈1,6 GB) viene en el repo `Kernel`.


<h2 align="center">🚧 Estado del proyecto</h2>

&nbsp;

| Estado | Qué |
|---|---|
| ✅ Compila | `cinitd`, `kernel.root`, `clauncher`, `sps`, `cosmic-core`, `cosmic-repo` (hito 1) y el sistema de construcción `cosmic-build` |
| ✅ Descargable | El árbol completo con `repo`, incluido el kernel |
| ✅ - Más no la UI | Compilación cruzada a arm64 y riscv64, imagen única con instalador gráfico, demonios y UI |
| ❗ Parcialmente usable - No provado en dispositivos reales | `fastboot` y `cad` (herramientas USB), `cosmic-flash` |
| 🔭 Por llegar | Primer dispositivo (Motorola o Pixel), canales `quasar` y `pulsar` |


<details>
<summary><b>📡 Actividad reciente</b></summary>

&nbsp;

Se actualiza sola cada semana con la API de GitHub.

<!-- REPOS:START -->
| Repositorio | Descripción | Lenguaje principal | Último push |
|---|---|---|---|
| [Tools](https://github.com/Open-Cosmic-Project/Tools) | Herramientas que trae el ecosistema de ComsicOS | Shell | 2026-12-13 |
| [Pkg](https://github.com/Open-Cosmic-Project/Pkg) | Repositorio del gestor de paquetes SPS (Secure-Package-System) | Rust | 2026-12-13 |
| [Patches](https://github.com/Open-Cosmic-Project/Patches) | Componentes del SDK y Chromium/WebView de CosmicOS | Rust | 2026-12-13 |
| [Cosmic-Workspace](https://github.com/Open-Cosmic-Project/Cosmic-Workspace) | Archivos que van en la raiz del proyecto | — | 2026-12-13 |
| [UI](https://github.com/Open-Cosmic-Project/UI) | Componentes de la interfaz grafica de CosmicOS | Rust | 2026-12-13 |
| [ToolChain](https://github.com/Open-Cosmic-Project/ToolChain) | herramientas de compilación para CosmicOS | C | 2026-12-11 |
| [Device](https://github.com/Open-Cosmic-Project/Device) | Repositorio de firmwares para CosmicOS | — | 2026-12-10 |
| [Docs](https://github.com/Open-Cosmic-Project/Docs) | Repositorio de documentación general de CosmicOS | — | 2026-12-10 |
| [Cosmic-Discussions](https://github.com/Open-Cosmic-Project/Cosmic-Discussions) | — | 2026-12-08T23:55:40Z |  |
| [Daemons](https://github.com/Open-Cosmic-Project/Daemons) | Repositorio de demonios (procesos y protocolos) generales de CosmicOS | Rust | 2026-12-08 |
| [Core](https://github.com/Open-Cosmic-Project/Core) | repositorio los protocolos base de CosmicOS | C | 2026-12-08 |
| [Libs](https://github.com/Open-Cosmic-Project/Libs) | Librerías internas de de CosmicOS | Rust | 2026-12-03 |
| [Kernel](https://github.com/Open-Cosmic-Project/Kernel) | Repositorio del kernel linux personalizado que usa CosmciOS | C | 2026-12-03 |
| [Sdk](https://github.com/Open-Cosmic-Project/Sdk) | Repositorio del SDK oficial de CosmicOS (todo modulo de Qt6 que sea de código abierto bajo GPL o LGPL) | Rust | 2026-11-30 |
| [Cosmic-Manifest](https://github.com/Open-Cosmic-Project/Cosmic-Manifest) | Repositorio del default.xml para clonación completa del arbol de desarrollo con la herramienta repo | — | 2026-11-28 |
| [Open-Cosmic-Project.github.io](https://github.com/Open-Cosmic-Project/Open-Cosmic-Project.github.io) | Web Page of OpenCosmicProject :D | TypeScript | 2026-11-11 |
<!-- REPOS:END -->

</details>


<h2 align="center">🤝 Participar</h2>

&nbsp;

El proyecto es muy joven. Lo más útil ahora mismo:

- Abrir un *issue* en el repositorio que corresponda con lo que veas roto o confuso (hay formularios para fallos y propuestas).
- Leer la especificación en [Docs](https://github.com/Open-Cosmic-Project/Docs) y señalar lo que no cierre.
- Probar `repo sync` y `./cosmic-build` en tu máquina y contar qué falla.

Las reglas están en [CONTRIBUTING](https://github.com/Open-Cosmic-Project/.github/blob/HEAD/CONTRIBUTING.md). La documentación está en español; el inglés llegará más adelante.


<p align="center"><sub>CosmicOS · Open Cosmic Project</sub></p>
