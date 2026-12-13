# Revisión de viabilidad: Free Claude Code (FCC)

Registro de las conversaciones con Claude Code del 12-12-2026 y el 13-12-2026: preguntas, respuestas, hallazgos y cambios aplicados, primero en la copia local y después en el repositorio `Yoryis6/free-claude-code`.

---

## 1. Pregunta: "revisa este proyecto y valida su viabilidad"

### Qué es
Esta carpeta es una descarga en zip del repositorio público `Alishahryar1/free-claude-code`, con licencia AGPL‑3.0. Es un proxy local hecho con FastAPI. Recibe peticiones de clientes de programación como Claude Code, Codex, Aider o VS Code y las envía a más de 60 proveedores de modelos: gratuitos, de pago o locales (Ollama, LM Studio, llama.cpp).

También incluye:
- un panel de administración web (Admin UI);
- reintentos, límites de uso y cambio automático a otro modelo o clave si uno falla;
- bots de Discord y Telegram, con notas de voz;
- cuatro formatos de API: Anthropic Messages, OpenAI Chat Completions, OpenAI Responses y Gemini.

Tamaño: unos 72 000 líneas de código en `src/` (465 archivos) y unos 156 000 líneas de tests (523 archivos).

### Lo que se comprobó ejecutándolo
Se instalaron `uv` y Python 3.14.10 en una carpeta temporal aparte, sin tocar el sistema.

| Comprobación | Resultado |
|---|---|
| Instalar las dependencias con versiones fijas (`uv sync --locked`) | ✅ Correcto |
| Formato y lint con `ruff` (1097 archivos) | ✅ Sin errores |
| Tipos con `pyrefly` en modo estricto | ✅ 0 avisos |
| Tests (`pytest`) | ✅ 11 749 pasan, 34 se saltan, 17 fallan |

Los 17 fallos vienen del entorno, no de errores en el código:
- **12** fueron tiempos de espera agotados por ejecutar en paralelo. Repetidos uno a uno, pasan.
- **4** son tests de macOS que crean enlaces simbólicos. Windows no lo permite sin el "Modo de desarrollador".
- **1** necesita `git`, y esta copia no tiene carpeta `.git`.

No se arrancó el servidor real ni se conectó a ningún proveedor, porque eso requiere claves de API.

### Puntos a tener en cuenta
1. **Requisitos de instalación.** Exige exactamente Python 3.14.10 (el equipo tiene 3.13) y necesita `uv` (no estaba instalado). El instalador oficial resuelve las dos cosas. Si se ejecuta desde esta carpeta, que no tiene `.git`, el cálculo de la versión falla, salvo que se defina antes `SETUPTOOLS_SCM_PRETEND_VERSION=0.0.0`.
2. **🔴 Seguridad: el servidor queda expuesto en la red local por defecto.** Escuchaba en todas las interfaces de red (`HOST=0.0.0.0`). La contraseña del proxy venía desactivada (`PROXY_AUTH_ENABLED=false`), y su valor por defecto es `freecc`, que es público. Cualquiera en la misma red (wifi pública, oficina) podía usar las claves y suscripciones del usuario a través del puerto 8082. *En esta copia ya se corrigió el valor por defecto; ver sección 3.*
3. **Lo que está bien protegido.** El panel de administración y las sesiones de código en el navegador solo aceptan conexiones desde el propio equipo, y están protegidos contra ataques desde otras webs (DNS rebinding y CSRF). El código está en `src/free_claude_code/api/admin_security.py`. La conexión con Claude Desktop usa el modo de pasarela de terceros (*gateway*) que trae la propia app.
4. **Riesgo con los términos de uso.** Enviar a modelos de otros proveedores con Claude Code es un uso admitido. Usar la suscripción de ChatGPT o de GitHub Copilot, o los planes de programación de Kimi y Qwen, desde clientes distintos de los suyos puede ir contra sus condiciones. Lo que se arriesga es la cuenta. Lo de "gratis" depende de los niveles gratuitos de cada proveedor, que pueden cambiar.
5. **Mantenimiento.** El proyecto lo llevan dos personas y avanza muy rápido. Es fácil que una actualización cambie algo, y conviene actualizar con frecuencia.

**Veredicto:** se puede usar como herramienta personal, siempre que el servidor quede limitado al propio equipo o se active la contraseña del proxy. Si se modifica y se distribuye u ofrece como servicio, la licencia AGPL obliga a publicar el código fuente.

---

## 2. Pregunta: "¿hay alguna manera de subsanar esa brecha de seguridad?"

Sí, se puede cerrar sin tocar el código. Lo mejor es combinar estas medidas:

### a) Que el servidor solo escuche en tu equipo (la más importante)
En **Admin UI → Runtime**, pon **Server Host** en `127.0.0.1` y reinicia FCC. También se puede poner a mano en `%USERPROFILE%\.fcc\.env`, que es donde FCC guarda su configuración:
```
HOST=127.0.0.1
```
Los lanzadores (`fcc-claude`, `fcc-codex`…) siguen funcionando porque ya se conectan a `127.0.0.1`.

### b) Activar la contraseña del proxy, con un valor propio
En **Admin UI → Runtime**:
- activa **Require API Authentication** (`PROXY_AUTH_ENABLED=true`);
- cambia **API/CLI Auth Token** (`ANTHROPIC_AUTH_TOKEN`). El valor por defecto, `freecc`, es público y sin cambiarlo la contraseña no protege nada.

Para generar un valor aleatorio en PowerShell:
```powershell
[Convert]::ToBase64String((1..32 | % { [byte](Get-Random -Max 256) }))
```
FCC pasa este valor automáticamente a sus lanzadores. Los clientes que se conecten a mano (curl, SDKs, otras apps) tendrán que enviarlo como clave de API o en la cabecera `Authorization: Bearer …`.

### c) Opcional: bloquearlo también en el firewall de Windows
Sirve por si algún día el valor de `HOST` vuelve a `0.0.0.0`. Se ejecuta en PowerShell como administrador:
```powershell
New-NetFirewallRule -DisplayName "FCC 8082 bloquear entrante" -Direction Inbound -Protocol TCP -LocalPort 8082 -Action Block
```
Las conexiones desde el propio equipo siguen funcionando, porque el firewall no filtra el tráfico local.

### Importante: código frente a configuración
El instalador oficial instala FCC desde PyPI, no desde esta carpeta. Un cambio en el código solo tiene efecto si FCC se ejecuta desde aquí (`uv run fcc-server`) o desde tu propio repositorio, y cada `fcc-update` lo deshace. La configuración de los puntos a y b, en cambio, se guarda en `~/.fcc/.env` y se mantiene entre actualizaciones. Lo ideal es hacer ambas cosas y además avisar a los autores en sus issues de GitHub.

En el momento de la revisión FCC no estaba instalado en el equipo: no existía `~/.fcc/.env`. Cuando se instale, conviene aplicar los puntos a y b antes de añadir ninguna clave de API.

---

## 3. Cambio aplicado en esta copia local

### Qué se cambió
- `src/free_claude_code/config/settings.py`: el valor por defecto de `HOST` pasa de `0.0.0.0` a `127.0.0.1`. Quien necesite exponerlo en la red puede seguir haciéndolo poniendo `HOST=0.0.0.0` de forma explícita, mejor junto con `PROXY_AUTH_ENABLED=true`.
- `tests/config/test_config.py`: dos tests nuevos.
  - `test_server_binds_loopback_by_default` comprueba que el valor por defecto es `127.0.0.1`.
  - `test_server_host_can_still_be_exposed_explicitly` comprueba que se puede seguir configurando `0.0.0.0`.

### Qué NO se cambió, y por qué
No se activó la contraseña del proxy por defecto. Su valor por defecto, `freecc`, es público, así que activarla tal cual no aportaría seguridad real. Para que sirviera habría que generar un token aleatorio en la primera ejecución y repartirlo a todas las integraciones (Claude Desktop, VS Code, Codex, JetBrains…). Es un cambio mucho más invasivo y con más riesgo de romper cosas. El cambio de `HOST` ya cierra el acceso desde la red. La contraseña se puede activar por configuración (punto 2b).

### Verificación después del cambio
- `ruff format --check`: 1097 archivos correctos.
- `ruff check`: sin errores.
- `pyrefly check`: 0 avisos.
- `pytest`: solo fallan los 5 tests que ya fallaban antes por el entorno (4 de macOS por los enlaces simbólicos y 1 que necesita `.git`). Ningún fallo nuevo.

---

## 4. Pregunta: "tengo el repositorio en GitHub; si lo sincronizo, ¿lo que hacemos localmente sobrescribe lo que hay en GitHub?"

**No, no ocurre nada automáticamente.** Esta carpeta no es un repositorio git (no tiene `.git`); es una descarga en zip. No está conectada a GitHub y nada de lo que se haga aquí se sube solo.

Aunque estuviera conectada, git tampoco sobrescribe sin avisar:
- `git push` solo sube los commits que tú creas.
- Si en GitHub hay cambios que tú no tienes en local, `git push` se rechaza y primero tienes que traerlos (`git pull`) y combinarlos.
- Solo `git push --force` reemplaza lo que hay en GitHub. Evítalo.

### Forma recomendada de llevar este cambio a tu repositorio
1. Clona tu repositorio de GitHub en una carpeta nueva (no en esta):
   ```powershell
   git clone https://github.com/<tu-usuario>/<tu-repo>.git
   cd <tu-repo>
   git switch -c seguridad/host-loopback
   ```
2. Copia los dos archivos modificados de esta carpeta a la nueva:
   - `src/free_claude_code/config/settings.py`
   - `tests/config/test_config.py`

   Si tu repositorio está en otra versión del proyecto, es más seguro aplicar a mano el cambio de una línea en `settings.py` (y añadir los dos tests) que copiar el archivo entero.
3. Revisa con `git diff` que solo cambian esas líneas, y después:
   ```powershell
   git add src/free_claude_code/config/settings.py tests/config/test_config.py
   git commit -m "patch: bind server to loopback by default"
   git push -u origin seguridad/host-loopback
   ```
4. En GitHub, abre un Pull Request desde esa rama y combínalo cuando lo hayas revisado. Así `main` no se toca hasta que tú lo decidas.

Si tu repositorio es un fork del original, ese mismo Pull Request se puede proponer al proyecto original. Según su `CONTRIBUTING.md`, el título debe empezar por `patch: `.

---

## 5. Cambio preparado en tu repositorio (github.com/Yoryis6/free-claude-code)

- Se clonó en una carpeta nueva: `H:\PROYECTOS\free-claude-code`. Esta carpeta, la del zip, no se tocó.
- El repositorio era idéntico al zip salvo por el cambio de la sección 3. Solo difieren los finales de línea (CRLF/LF), que no afectan.
- Se creó la rama `seguridad/host-loopback` con un único commit (`f81fa402`, "patch: Bind the server to loopback by default"). Modifica solo `settings.py` (una línea más un comentario) y `test_config.py` (2 tests).
- Verificación en el clon: `ruff` sin errores y 3479 tests de `config`, `api` y `scripts` pasando, incluido el que necesitaba `.git`.
- `main` no se modificó, ni en local ni en GitHub.

---

## 6. Pregunta: "sí [súbela], y documenta todo en el archivo"

### Rama subida a GitHub
Se ejecutó, con tu confirmación:
```powershell
cd H:\PROYECTOS\free-claude-code
git push -u origin seguridad/host-loopback
```
Resultado:
- En GitHub existe ahora la rama `seguridad/host-loopback`, en el commit `f81fa402`.
- `main` en GitHub sigue exactamente igual que antes, en el commit `c75de5ae` ("patch: Key provider settings by provider (#2619)").
- No se usó `--force` ni se tocó ninguna otra rama.

### Pendiente: lo decides tú
1. **Abrir el Pull Request.** Entra en
   https://github.com/Yoryis6/free-claude-code/pull/new/seguridad/host-loopback
   y crea el PR hacia `main`. Revisa que en la pestaña "Files changed" solo aparezcan `settings.py` y `test_config.py`.
2. **Combinarlo (Merge).** Cuando lo hayas revisado, pulsa "Merge pull request". Solo entonces el cambio llega a `main`.
3. **Opcional: proponerlo al proyecto original.** Si tu repositorio es un fork de `Alishahryar1/free-claude-code`, puedes abrir un PR hacia el original con el mismo título (`patch: Bind the server to loopback by default`).
4. **Si usas el instalador oficial**, este cambio no te llega, porque el instalador descarga el programa desde PyPI. En ese caso pon `HOST=127.0.0.1` en la configuración (sección 2a).

---

## 6b. Sesión del 13-12-2026: abrir y combinar el Pull Request

### Estado al empezar
- `main` en GitHub seguía en `c75de5ae`, sin cambios.
- La rama `seguridad/host-loopback` seguía en `f81fa402`.
- No había ningún PR abierto.
- **Tu repositorio es un fork de `Alishahryar1/free-claude-code`** (comprobado con la API pública de GitHub). Por eso GitHub propone por defecto el proyecto original como destino del PR.

### Pasos para crear y combinar el PR (desde la web de GitHub)
1. Abrir https://github.com/Yoryis6/free-claude-code/compare/main...seguridad/host-loopback
2. En la barra superior hay cuatro desplegables: base repository, base, head repository y compare.
3. ⚠️ En **base repository** elegir **`Yoryis6/free-claude-code`**, no `Alishahryar1/...`. Comprobar que **base** sea `main`, que **compare** sea `seguridad/host-loopback` y que aparezca "✓ Able to merge".
4. Revisar que solo cambian 2 archivos: `settings.py` y `test_config.py`.
5. Pulsar "Create pull request". Título: `patch: Bind the server to loopback by default`. Descripción:
   ```
   Cambia el HOST por defecto de 0.0.0.0 a 127.0.0.1.

   Antes, la API del proxy escuchaba en todas las interfaces de red con la
   autenticación desactivada, así que cualquiera en la misma red podía usar
   las claves y suscripciones configuradas. Quien necesite exponerlo puede
   seguir poniendo HOST=0.0.0.0 de forma explícita, mejor junto con
   PROXY_AUTH_ENABLED=true.

   - settings.py: nuevo valor por defecto de HOST.
   - test_config.py: 2 tests (valor por defecto y exposición explícita).
   - Verificado: ruff y pyrefly sin errores; 3479 tests de config/api/scripts pasan.
   ```
   Pulsar "Create pull request" otra vez.
6. En el PR: "Merge pull request", después "Confirm merge" y, opcionalmente, "Delete branch".
7. Avisar a Claude para actualizar el `main` local y verificar el resultado.

---

## 7. Registro cronológico de todo lo que se hizo

| # | Acción | Dónde | ¿Cambia algo fuera? |
|---|---|---|---|
| 1 | Lectura de `README.md`, `pyproject.toml`, `CONTRIBUTING.md`, `MAINTAINERS.md` y la estructura del proyecto | Carpeta del zip | No |
| 2 | Comprobación de herramientas del equipo: Python 3.13, git, node y claude instalados; `uv` no | Tu equipo | No |
| 3 | Revisión de seguridad del código: `admin_security.py`, `dependencies.py`, `settings.py`, integración con Claude Desktop | Carpeta del zip | No |
| 4 | Instalación de `uv` 0.13.15 con `pip install --target`, solo en la carpeta temporal | Scratchpad | No (no toca tu Python ni el PATH) |
| 5 | `uv sync --locked`: descarga Python 3.14.10 y las dependencias, en la carpeta temporal | Scratchpad | No |
| 6 | `ruff format --check`, `ruff check`, `pyrefly check` y `pytest` (11 749 pasan, 17 fallan por el entorno) | Carpeta del zip | No |
| 7 | Repetición en serie de los 17 tests fallidos: 12 eran tiempos de espera agotados por la carga; quedaron 5 por el entorno (enlaces simbólicos de macOS y falta de `.git`) | Carpeta del zip | No |
| 8 | Comprobación de que no existía `~/.fcc/.env`, así que FCC no está instalado | Tu equipo | No |
| 9 | Cambio de `HOST` por defecto a `127.0.0.1` en `settings.py` y 2 tests nuevos en `test_config.py` | Carpeta del zip | No |
| 10 | Lint, tipos y tests completos otra vez: sin fallos nuevos | Carpeta del zip | No |
| 11 | Creación de este documento, `REVISION_VIABILIDAD.md` | Carpeta del zip | No |
| 12 | `git clone` de `Yoryis6/free-claude-code` | `H:\PROYECTOS\free-claude-code` | No (solo descarga) |
| 13 | Comparación del clon con el zip: idénticos salvo el cambio y los finales de línea | Ambas carpetas | No |
| 14 | Rama `seguridad/host-loopback`, mismo cambio, tests (3479 pasan) y commit `f81fa402` firmado con tu configuración de git | Clon local | No |
| 15 | `git push -u origin seguridad/host-loopback` | **GitHub** | **Sí: crea la rama nueva. `main` no se toca** |
| 16 | *(13-12)* `git fetch` y revisión del estado: nada cambió desde ayer y no hay PR | Clon local | No |
| 17 | *(13-12)* Consulta a la API pública de GitHub: el repositorio es un fork de `Alishahryar1/free-claude-code` | GitHub (solo lectura) | No |
| 18 | *(13-12)* Pasos para crear y combinar el PR, explicados al usuario (sección 6b) | — | No |
| 19 | *(13-12)* El usuario crea el **PR #1** en su propio repositorio (`main` ← `seguridad/host-loopback`): 1 commit, 2 archivos, +13 −1, sin conflictos, 0 checks (normal en un fork). La pantalla no mostró el desplegable "base repository", así que el destino ya era su repositorio | **GitHub** | Sí: abre el PR; `main` todavía sin cambios |
| 20 | *(13-12)* El usuario combina el PR #1 ("Confirm merge"): commit de merge `a2de1305` en `main`. Borra la rama `seguridad/host-loopback` en GitHub | **GitHub** | **Sí: el cambio llega a `main`** |
| 21 | *(13-12)* En el clon: `git switch main`, `git pull --ff-only`, `git fetch --prune` y borrado de la rama local ya combinada. Comprobado: `main` local = `origin/main` = `a2de1305`, y `settings.py` tiene `default="127.0.0.1"` | Clon local | No |
| 22 | *(13-12)* Revisión de datos personales en el documento antes de publicarlo: se quitan el nombre completo y la ruta del usuario de Windows | Documento | No |
| 23 | *(13-12)* Copia del documento al clon, rama `docs/revision-viabilidad`, commit y `git push` (sección 6c) | **GitHub** | **Sí: crea la rama nueva. `main` no se toca** |
| 24 | *(13-12)* Crear y combinar el PR del documento | **GitHub** | Pendiente (lo hace el usuario) |

### Resultado del punto 1 (13-12-2026): ✅ completado
- PR #1 combinado en `main` de `Yoryis6/free-claude-code`, commit `a2de1305`.
- Historial de `main`: `c75de5ae` → `f81fa402` (el cambio) → `a2de1305` (el merge).
- La rama `seguridad/host-loopback` está borrada en GitHub y en local. Si hiciera falta, GitHub permite recuperarla con "Restore branch" en el PR, y el cambio se puede deshacer con el botón "Revert".
- El clon local `H:\PROYECTOS\free-claude-code` está en `main`, sincronizado con GitHub.

### Carpetas y archivos resultantes
- `H:\PROYECTOS\free-claude-code-main`: el zip original con el cambio de `HOST`, los 2 tests y este documento. No es un repositorio git.
- `H:\PROYECTOS\free-claude-code`: el clon de tu repositorio, en la rama `main`, ya con el cambio combinado (desde el 13-12). Es la carpeta para seguir trabajando con git.
- Carpeta temporal de Claude Code (scratchpad, dentro de `%LOCALAPPDATA%\Temp\claude\`): `uv`, Python 3.14.10 y los entornos virtuales usados para las pruebas. Se puede borrar.

### Recomendación para seguir
Trabaja desde ahora en `H:\PROYECTOS\free-claude-code`, el clon con git. Desde el 13-12 este documento también está guardado en el repositorio (sección 6c), así que la carpeta del zip ya no hace falta.

---

## 6c. Sesión del 13-12-2026: guardar este documento en el repositorio

- Antes de subirlo, como el repositorio es **público**, se quitaron del documento el nombre completo del usuario y la ruta de su carpeta de Windows. No hacían falta y no conviene publicarlos.
- El documento se copió a `H:\PROYECTOS\free-claude-code\REVISION_VIABILIDAD.md`, en una rama nueva (`docs/revision-viabilidad`), con su commit, y se subió a GitHub para abrir un PR hacia `main`, igual que con el PR #1.
- El título del PR no lleva prefijo `patch:`, porque según `CONTRIBUTING.md` ese prefijo es solo para cambios de código (`src/`, `scripts/`, `assets/`…).
- A partir de ahora, la copia que se mantiene al día es la del clon (`H:\PROYECTOS\free-claude-code`).

---

## Limpieza
La copia de Python, `uv` y las dependencias usada para las pruebas está en la carpeta temporal (scratchpad) de Claude Code, dentro de `%LOCALAPPDATA%\Temp\claude\`. Se puede borrar sin problema.
