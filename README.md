<p align="center">
  <img src="assets/icon.png" alt="Logo DUFF ATLAS" width="112" />
</p>

<h1 align="center">DUFF ATLAS</h1>

<p align="center">
  <strong>Overlay táctico transparente <em>always-on-top</em> sobre Star Citizen para la Organización Duff</strong><br />
  Minería OCR · Rutas UEX en vivo · Catálogo Compra/Venta · Planos · Marketplace · Hangares PvP · Alertas SOS
</p>

<p align="center">
  <a href="https://github.com/ruscuu/Duff-Atlas-Releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/ruscuu/Duff-Atlas-Releases?label=Última%20Versión&color=28a7c8&style=for-the-badge" alt="Última Versión" />
  </a>
  <img src="https://img.shields.io/badge/Plataforma-Windows%2010%2F11%20x64-0a121c?style=for-the-badge" alt="Windows x64" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/Licencia-MIT-f5b942?style=for-the-badge" alt="Licencia MIT" />
  </a>
</p>

---

## Descarga e Instalación

Descarga siempre la última versión desde [**Releases → Latest**](https://github.com/ruscuu/Duff-Atlas-Releases/releases/latest):

| Archivo | Formato | Recomendado para |
| :--- | :--- | :--- |
| **`DUFF ATLAS Setup X.Y.Z.exe`** | Instalador Windows (NSIS) | Uso habitual con accesos directos en Escritorio/Menú Inicio y lanzamiento rápido. |
| **`DUFF ATLAS.exe`** | Ejecutable Portable | Llevarlo en cualquier carpeta o USB sin instalar nada en Windows. |

### Requisitos recomendados
- **Sistema Operativo:** Windows 10 / Windows 11 (64 bits).
- **Modo de pantalla en Star Citizen:** **Borderless** (Ventana sin bordes) para permitir que el overlay flote encima del juego sin perder foco ni rendimiento.
- **Aviso de Windows SmartScreen:** Al ser un ejecutable sin certificado de firma de pago, la primera vez que lo abras Windows puede mostrar *"Windows protegió su PC"* → pulsa **Más información** → **Ejecutar de todas formas**.

---

## Seguridad frente a Anti-Cheat (EAC)

DUFF ATLAS está diseñado como una **herramienta externa pasiva**:
- **No inyecta código, DLLs ni hooks DirectX/Vulkan** en el proceso del juego.
- **No lee ni modifica la memoria RAM** de Star Citizen.
- Toda la telemetría del juego se obtiene leyendo únicamente el archivo de texto `Game.log` en modo solo lectura y mediante captura óptica OCR en pantalla cuando el piloto la solicita.

---

## ¿Qué hace DUFF ATLAS? (Módulos y Funciones)

### 1. Inicio & Telemetría en Vivo
- **Estado en tiempo real:** Muestra la conexión con la API interna Duff, la versión instalada de la app (con aviso automático cuando haya una nueva Release publicada), Shard detectado en `Game.log`, piloto, sistema/ubicación actual y estado del observador de logs.
- **Opacidad Dinámica:** Control deslizante instantáneo entre **15% y 100%** con presets rápidos (**25% Sigilo**, **65% Combate**, **88% Táctico**).
- **Caché Offline por Parche (UEX + SC Wiki):** Descarga y guarda en disco el catálogo completo de ítems, naves, precios y miniaturas para seguir trabajando sin cortes aunque caiga la conexión.

### 2. Minería & Escáner OCR (`Alt + 2` / `Alt + V`)
- **Escaneo OCR táctico o entrada manual:** Lee la composición de la roca escaneada, masa, resistencia e inestabilidad, calcula los **SCU estimados** y el **valor total en aUEC**.
- **Minerales Prioritarios Duff:** Resalta en dorado los minerales estratégicos configurados por el piloto (`Quantanium`, `Bexalite`, `Taranite`, `Gold`, `Riccite`, `Stileron`, editables directamente con el botón **Prioritarios Duff**).
- **Comparador de Refinerías:** Recomendación de mejores estaciones y métodos de refinado (**Dinyx Solventation**, **Ferron Exchange**, **Cormack Method**) en **Stanton** y **Pyro**.

### 3. Comercio UEX Corp & Calculadora ROI (`Alt + 3`)
- **Datos en tiempo real + Respaldo Persistente:** Consulta `/commodities_routes` y precios en vivo desde **UEX Corp API 2.0**, conservando una instantánea local en disco para no perder rutas si UEX queda temporalmente offline.
- **Catálogo completo de naves (236+ modelos):** Buscador integrado con configuraciones modulares exactas (incluyendo variantes reales como **RSI Galaxy** `64 / 656 / 720 SCU` y **Aegis Retaliator** `0 / 36 / 38 / 74 SCU`) además de ajuste manual de SCU.
- **Filtros y Seguimiento:** Filtra por sistema origen (**Stanton**, **Pyro**, **Nyx**), mercancía específica y ordena por beneficio neto, ROI % o puntuación UEX. Puedes marcar cualquier ruta para fijar su **Mini-Tracker** paso a paso mientras vuelas.

### 4. Buscador Instantáneo Compra / Venta (`Alt + 6`)
- **Catálogo completo del juego:** Unifica armas FPS, armaduras, mochilas, undersuits, componentes de nave, armas/misiles, equipamiento de minería/utilidad, mercancías y ropa/consumibles.
- **Tiendas y Precios en Vivo:** Cada ítem incluye miniatura cacheada en disco, fabricante/talla y botón para consultar en tiempo real en qué tiendas del verso se compra y a qué precio.

### 5. Marketplace (Interno Duff + Anuncios UEX)
- **Marketplace Duff:** Tablón privado para miembros de la organización (**Vendo**, **Compro**, **Intercambio**, **Favor / Escolta Org**) con sistema, precio y notas de entrega.
- **Anuncios UEX:** Vista rápida de ofertas públicas registradas en la red UEX Corp.

### 6. Chat Táctico Duff
- Canales operacionales en vivo (**`#General`**, **`#Comercio`**, **`#SOS / Operaciones`**) y mensajes directos internos sin tener que hacer `Alt+Tab` fuera de Star Citizen.

### 7. Recetas & Planos de Fabricación (`Planos`)
- Catálogo completo sincronizado con **Star Citizen Wiki API v2** y desbloqueos detectados automáticamente en `Game.log`.
- Filtrado por búsqueda, categoría (**Componentes de Nave**, **Armas FPS**, **Armaduras**, **Minería**) y selector de **Tier 1 a Tier 5**.
- Incluye materiales base en SCU, fotos cacheadas y **guías paso a paso interactivas** marcables con progreso guardado.

### 8. Misiones & Calculadora de Reputación
- Explorador de contratos filtrable por sistema (**Stanton**, **Pyro**, **Nyx**), facción y **multiplicador de rango actual** (`1.0x` a `1.85x`) para estimar ganancia de reputación y recompensa en aUEC.

### 9. Bitácora Táctica de Sesión (`Alt + 4` / `Alt + 5`)
- Lista interactiva de objetivos y compras enviables al **Mini-Tracker** (con atajos globales para completar o deshacer pasos sin abrir el panel) y cuaderno libre persistente para rutas, coordenadas o precios.

### 10. Hangares Ejecutivos PvP
- Temporizadores sincronizados por reloj **UTC** en tiempo real para controlar ciclos de apertura, luces activas y enfriamiento de hangares ejecutivos en **Pyro**.

### 11. Explorador Web Ligero & Ventanas Fijables
- Navegador integrado con sesión efímera (sin hinchar la caché del disco) y accesos directos a **Erkul**, **UEX Corp**, **SCMDB** y **Twitch Chat**.
- Permite **fijar sub-ventanas independientes** en pantalla con su propia posición y opacidad transparente.

### 12. Modo Mini-Tracker, HUD Cuántico, SOS Pirata y Actualizaciones Automáticas
- **Ventana Mini (`Mini`):** Reduce el overlay a una tarjeta compacta movible y redimensionable para seguir tu ruta comercial, plano o lista de bitácora mientras pilotas.
- **Modo Interactivo / Click-Through (`Alt + 0`):** Bloquea los clics sobre el overlay para manejar el ratón libremente en el juego y vuelve a desbloquearlo al instante con un atajo.
- **Escala UI Nativa (`75%`–`135%`):** Escalado real de ventana sin recortes visuales.
- **Minimizado a Bandeja:** Opción configurable para ocultar la ventana al System Tray de Windows al cerrarla.
- **QT Chrono (`Alt + 7`):** Cronómetro cuántico y estimador de velocidad activable/ocultable desde Config o con `✕`.
- **Botón SOS Pirata:** Emite una alerta prioritaria a toda la organización con tu ubicación exacta, sistema y shard.
- **Auto-aviso de Actualizaciones:** Al arrancar (y desde **Config → Actualizaciones**), DUFF ATLAS consulta este repositorio público y te muestra un banner si existe una nueva versión disponible, permitiéndote ver el changelog y descargar el nuevo `.exe` directamente.

---

## Atajos Globales por Defecto (Remapeables en Config)

| Atajo | Acción |
| :--- | :--- |
| `Alt + 1` | Colapsar / expandir barra táctica superior |
| `Alt + 2` | Abrir módulo **Minería** |
| `Alt + 3` | Abrir módulo **Comercio UEX** |
| `Alt + 4` | Marcar paso activo como completado en Mini-Tracker / Bitácora |
| `Alt + 5` | Deshacer último paso completado |
| `Alt + 6` | Abrir buscador **Compra / Venta** |
| `Alt + 7` | Mostrar / iniciar / pausar **QT Chrono** |
| `Alt + 0` | Alternar bloqueo de ratón (**Interactivo / Click-Through**) y recuperar ventana |
| `Alt + V` | Ejecutar captura **OCR de Minería** en pantalla |

---

## Registro de Cambios

### v1.0.1
- Simplificada la sección de tokens en **Configuración → General**: ahora solo muestra **UEX Corp App Token** con enlace directo **"Haz clic aquí para crear tu token ↗"** hacia `https://uexcorp.space/api/apps`.
- Eliminados los campos técnicos innecesarios (`UEX Secret Key` y `UEX X-Client-Version`) y movida la configuración de servidor privado de la org dentro de un desplegable colapsado opcional para evitar confusiones.

### v1.0.0
- Lanzamiento inicial completo de **DUFF ATLAS** para Windows x64 (**Setup NSIS** y **Portable**).
- Integración en tiempo real con **UEX Corp API 2.0** (rutas con respaldo local, 236+ naves con variantes modulares como RSI Galaxy `64 / 656 / 720 SCU`, catálogo unificado de armas/armaduras/componentes) y **Star Citizen Wiki API v2** (planos completos con fotos y pasos).
- Observador pasivo de `Game.log`, motor OCR con resaltado de **Prioritarios Duff**, **Mini-Tracker**, ventanas web fijables, bandeja del sistema, escala UI nativa y comprobador automático de actualizaciones vía GitHub Releases.

---

## Licencia

Distribuido bajo la [Licencia MIT](LICENSE).  
*DUFF ATLAS es una herramienta comunitaria creada por y para la Organización Duff y no está afiliada oficialmente con Cloud Imperium Games ni Roberts Space Industries.*
