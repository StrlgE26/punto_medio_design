# Punto Medio — Dirección de diseño

> Documento rector de identidad visual, experiencia de usuario y criterios de interfaz de Punto Medio.

Punto Medio es una aplicación para coordinar encuentros entre personas. Ayuda a un grupo a decidir **cuándo reunirse, cómo llegará cada persona y dónde encontrarse**, proponiendo puntos y lugares que hagan que el encuentro sea conveniente para todos.

El mapa y la ubicación son herramientas de la experiencia; **el producto no es un navegador ni un rastreador de personas**.

---

## 1. Visión del producto

Diseñar una experiencia social, clara y contemporánea que reduzca la fricción de organizar un encuentro.

La aplicación debe sentirse:
- **Social:** las personas, los grupos y los planes son el centro de la experiencia.
- **Cercana:** lenguaje visual accesible, cálido y fácil de entender.
- **Inteligente:** la interfaz ayuda a comparar alternativas y tomar decisiones.
- **Cuidada:** cada pantalla tiene intención, jerarquía y detalles consistentes.
- **Confiable:** la ubicación y la privacidad se comunican con claridad y control.

### Principio rector

**Punto Medio ayuda a quedar; no sirve para vigilar dónde está todo el mundo.**

---

## 2. Posicionamiento visual

Buscamos una identidad propia dentro de las aplicaciones sociales y de descubrimiento de lugares. No queremos copiar literalmente ninguna referencia: tomamos patrones, soluciones y recursos visuales, y los adaptamos al propósito de Punto Medio.

La experiencia puede combinar:
- Una superficie cartográfica ligera y expresiva cuando el mapa sea útil.
- Componentes sociales para grupos, participantes y conversaciones.
- Exploración visual de lugares y actividades.
- Paneles y hojas inferiores para decisiones rápidas.
- Pantallas de contenido con composición editorial cuando la función lo requiera.

El resultado debe ser reconocible como Punto Medio incluso cuando el mapa no esté visible.

---

## 3. Referencias del repositorio

Las imágenes están organizadas por área funcional. Cada referencia es una fuente de exploración, no una especificación que deba copiarse al pie de la letra.

### `references/home/` — Inicio y mapa

Referencias de mapas de descubrimiento con lugares representados mediante iconos ilustrativos, una lectura visual más amigable y una presentación menos técnica que la cartografía convencional. También hay exploraciones de mapas sociales, contenido de comunidad y navegación inferior.

**Qué estudiar y adaptar:**
- Marcadores con personalidad y categorías reconocibles.
- Mapa como lienzo de exploración, no como interfaz completa.
- Integración de contenido social sin saturar el mapa.
- Navegación que permita cambiar de contexto con claridad.

La referencia de gamificación 3D es una exploración de personalidad y presentación; no implica que Punto Medio deba adoptar XP, retos, recompensas o una estética de videojuego.

### `references/chats/` — Grupos y conversaciones

Incluye listas de conversaciones, chats oscuros, interfaces sociales y ejemplos de contenido conversacional.

**Qué estudiar y adaptar:**
- Diferenciación clara entre mensajes propios y ajenos.
- Identidad de participantes mediante avatares y estados discretos.
- Composición legible, ritmo vertical y controles de escritura accesibles.
- Uso de imágenes y contenido compartido sin convertir el chat en un feed genérico.

Las referencias oscuras son una opción para estudiar contraste y personalidad en conversaciones; no establecen que toda la aplicación deba usar modo oscuro.

### `references/navigation/` — Navegación y contexto de trayectos

Contiene un widget de navegación y una referencia de experiencia de viaje.

**Qué estudiar y adaptar:**
- Jerarquía de origen, destino, tiempo y estado del trayecto.
- Información contextual en paneles compactos.
- Acciones principales evidentes y controles secundarios discretos.
- Representación de rutas sin llenar la pantalla de información operativa.

No convertir Punto Medio en una aplicación de navegación giro a giro.

### `references/notifications/` — Notificaciones y estados breves

Referencia de una notificación tipo actividad en vivo, compacta y de alto contraste.

**Qué estudiar y adaptar:**
- Mensajes de estado breves y accionables.
- Jerarquía entre estado, detalle y acción.
- Uso de superficies compactas para información temporal.

No copiar la estética de marca ni los colores de la referencia como identidad global.

### `references/onboarding/` — Bienvenida y configuración inicial

Incluye onboarding con ilustraciones, pantallas explicativas, selección de intereses y ejemplos de acceso.

**Qué estudiar y adaptar:**
- Explicar el valor del producto en pocos pasos.
- Una idea principal por pantalla.
- Ilustración o recurso visual con propósito, no decoración gratuita.
- Selecciones fáciles de entender y estados elegidos evidentes.
- Progreso y acción principal claramente identificables.

Las referencias muestran direcciones visuales distintas (claras, oscuras, cálidas y coloridas). Deben evaluarse por su composición y claridad, no mezclarse todas en una sola pantalla.

### `references/settings/` — Perfil y ajustes

Referencias de ajustes y perfil con agrupaciones, iconografía sencilla, filas consistentes y separación por secciones.

**Qué estudiar y adaptar:**
- Agrupar opciones por temas.
- Filas fáciles de escanear.
- Iconos sobrios y alineación consistente.
- Separar acciones habituales de acciones sensibles.
- Dar jerarquía al perfil sin convertir los ajustes en un dashboard financiero.

### `evitar/` — Referencias negativas

Contiene una referencia de Life360 que funciona como contraste deliberado.

Se utiliza para identificar patrones que Punto Medio no debe reproducir como lenguaje de producto: mapa centrado en vigilar personas, avatares distribuidos como localizadores permanentes, controles de check-in/SOS como foco de la experiencia y una narrativa de seguridad familiar o supervisión continua.

La presencia de esta imagen no significa que todas sus decisiones sean incorrectas en cualquier contexto; significa que **ese posicionamiento y esa gramática visual no corresponden a Punto Medio**.

### `screenshots/current/` — Estado actual

Capturas de la aplicación existente. Sirven para comparar la interfaz actual con los renders y detectar qué componentes deben rediseñarse, conservarse o reorganizarse.

---

## 4. Qué queremos evitar

### No parecer Google Maps ni un mapa genérico

- No usar la cartografía estándar como identidad visual completa.
- No llenar el mapa de controles, etiquetas y botones técnicos.
- No convertir la pantalla principal en un buscador de direcciones tradicional.
- No dejar que el mapa opaque el propósito social del encuentro.
- No replicar sin criterio los patrones visuales de Google Maps, Apple Maps u otros navegadores.

El mapa puede ser claro, familiar y funcional, pero debe integrarse a una experiencia propia.

### No parecer Life360 ni una aplicación de rastreo

- No presentar a los amigos como puntos que deben vigilarse continuamente.
- No usar la ubicación permanente de los miembros como contenido principal.
- No convertir el inicio en un panel de seguridad familiar.
- No priorizar check-ins, alertas de vigilancia, batería o supervisión.
- No transmitir que compartir ubicación es obligatorio o ilimitado.

La ubicación compartida debe responder a una finalidad concreta del encuentro, con estados y permisos comprensibles. El diseño debe respetar la decisión de compartir y dejar claro cuándo está activa la visibilidad.

### No caer en una plantilla genérica

- No repetir tarjetas blancas redondeadas en todas las pantallas por inercia.
- No usar el mismo patrón de título + subtítulo + tarjeta + botón en cada flujo.
- No abusar de sombras, blur, glassmorphism, gradientes o bordes tipo píldora.
- No usar iconos de estilos distintos en una misma interfaz.
- No introducir ilustraciones, emojis o 3D si no ayudan a comprender o reconocer una función.
- No llenar espacios con elementos decorativos sin jerarquía.

### No sacrificar UX por estética

- No esconder acciones importantes.
- No reducir demasiado textos, controles o áreas táctiles.
- No depender únicamente del color para comunicar estados.
- No diseñar solo para una captura estática: contemplar carga, vacío, error, selección y confirmación.
- No resolver Android e iOS como dos productos visualmente inconexos.

---

## 5. Principios de interfaz

### Jerarquía

Cada pantalla debe tener:
1. Un propósito principal reconocible.
2. Una acción primaria clara cuando corresponda.
3. Información secundaria subordinada.
4. Estados y controles con comportamiento predecible.

### Composición

- Usar el espacio en blanco para separar grupos y dar respiración.
- Definir márgenes y alineaciones consistentes.
- Evitar que todos los elementos compitan por atención.
- Elegir la estructura según la tarea: mapa, lista, conversación, formulario, detalle o panel.

### Componentes

Los componentes reutilizables deben compartir reglas, pero no forzar la misma composición en todas las pantallas.

Componentes a normalizar durante el trabajo:
- Botones primarios, secundarios y destructivos.
- Campos de texto y búsqueda.
- Chips y filtros.
- Avatares y grupos de participantes.
- Filas de lista y tarjetas de lugar.
- Hojas inferiores y diálogos.
- Estados vacíos, carga, error y confirmación.
- Mensajes, reacciones y controles de chat.

### Hojas inferiores y overlays

Las hojas inferiores son parte importante de la navegación actual. Deben:
- Mostrar claramente su relación con la pantalla de fondo.
- Tener alturas adecuadas al contenido.
- Mantener una jerarquía clara entre título, opciones y acción.
- Evitar encadenar paneles innecesarios.
- Respetar áreas seguras y gestos del sistema.

### Iconografía

- Mantener una familia visual coherente.
- Priorizar legibilidad y reconocimiento.
- Evitar mezclar iconos outline, sólidos, 3D y emojis sin una regla.
- Reservar los iconos ilustrativos o personalizados para categorías y puntos donde aporten identidad.

### Color y tipografía

Las referencias contienen varias paletas y modos de color. **No se declara todavía una paleta definitiva ni una tipografía oficial.** Se decidirán después de comparar las referencias completas y probarlas en pantallas reales.

Criterios:
- Contraste suficiente.
- Color de acento reservado para acciones y estados relevantes.
- Neutrales que sostengan la lectura.
- Escala tipográfica limitada y consistente.
- Tamaños legibles en dispositivos reales.

---

## 6. Arquitectura de experiencia considerada

La estructura funcional actual sirve como mapa de alcance para el rediseño:

- **Arranque:** acceso y registro.
- **Inicio:** mapa principal, selector de grupo, notificaciones, categorías y acción «Reunirse».
- **Reunirse:** fecha y transporte.
- **Resultado:** propuesta de punto medio o alternativas.
- **Lugares:** búsqueda y exploración de destinos.
- **Avisos:** notificaciones.
- **Grupos:** crear, unirse y administrar.
- **Detalle de grupo:** información, participantes y chat.
- **Reportar y bloqueados:** seguridad y moderación.

El diseño debe cubrir también estados de confirmación, errores, salidas de grupo, eliminación de mensajes y demás diálogos definidos por la lógica de la aplicación.

---

## 7. Privacidad expresada en la interfaz

La privacidad no debe quedar escondida en términos y condiciones. Debe ser comprensible desde los controles y estados visuales.

- La ubicación compartida tiene un propósito concreto y contextual.
- No sugerir que los miembros están visibles permanentemente.
- Comunicar quién puede ver la ubicación y cuándo.
- Diferenciar ubicación de encuentro, ubicación propia y ubicación compartida.
- Diseñar estados de espera, activación, pausa y finalización con claridad.
- No mostrar información de ubicación a miembros que no tengan permiso.

La interfaz debe reflejar el comportamiento real implementado; nunca prometer controles de privacidad que el sistema no respalde.

---

## 8. Diseño multiplataforma

Punto Medio se diseña para Android e iOS.

- Mantener la misma identidad, estructura, jerarquía y lenguaje visual.
- Adaptar navegación, áreas seguras, gestos y controles a las convenciones de cada sistema.
- No copiar literalmente componentes nativos si rompen la consistencia.
- No forzar patrones de iOS en Android ni viceversa.
- Verificar tamaños, densidad, teclado, scroll y hojas inferiores en ambos sistemas.

La equivalencia multiplataforma significa una experiencia coherente, no píxeles idénticos en sistemas diferentes.

---

## 9. Flujo de trabajo de diseño

Trabajaremos una pantalla a la vez:

1. Revisar la pantalla actual y su función real.
2. Identificar las referencias relevantes del repositorio.
3. Separar qué se toma, qué se adapta y qué se descarta.
4. Proponer estructura, jerarquía y comportamiento.
5. Crear el render de alta fidelidad.
6. Iterar hasta aprobar composición y detalles.
7. Documentar componentes, medidas, estilos y estados.
8. Implementar y comparar contra el render en Android y iOS.

No se debe generar una pantalla antes de entender su función y sus estados.

---

## 10. Criterios de aprobación

Una pantalla está lista cuando:

- Su propósito se entiende rápidamente.
- La acción principal es evidente.
- La composición tiene jerarquía y equilibrio.
- Los componentes siguen el sistema visual acordado.
- La tipografía y el contraste son legibles.
- Los estados interactivos están definidos.
- No parece una plantilla genérica.
- No comunica rastreo permanente ni vigilancia.
- Funciona en Android y iOS.
- El render coincide con la implementación aprobada.

---

## 11. Regla de oro

**Diseñar para el momento de encontrarse, no para observar el mapa.**

Punto Medio debe ayudar a que las personas pasen de «¿dónde nos vemos?» a un plan concreto, compartido y conveniente. Cada decisión visual debe reforzar esa experiencia.
