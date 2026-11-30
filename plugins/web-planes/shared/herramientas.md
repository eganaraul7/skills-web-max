# Herramientas (skills y plugins) por plan

Cada plan usa **todas las del anterior** y suma las suyas. Las herramientas mejoran a medida que sube el plan: **la diferencia entre un Básico, un Profesional y un Premium tiene que notarse a simple vista**, para que el cliente quiera pagar como mínimo un Profesional.

| | Básico | Profesional (suma) | Premium (suma) |
|---|---|---|---|
| **Proceso y calidad** | `superpowers:brainstorming`, `superpowers:writing-plans`, `superpowers:verification-before-completion`, **Ponytail** (solo en la lógica, ver abajo) | — | `superpowers:systematic-debugging` cuando algo falla |
| **Diseño** | `frontend-design`, `ui-ux-pro-max` (paletas, tipografías y estilos por rubro), `ui-styling` (patrones de estilo y modo oscuro), `unslop` (que no parezca hecho por IA) | `impeccable` (dirección y revisión), `taste-skill:design-taste-frontend`, `brand` (voz e identidad de marca), `design-system` (tokens y componentes) | `impeccable` completo (dirección, revisión final y sistema de diseño), `apple-design`, `canvas-design` (piezas gráficas a medida), `banner-design` (banners de la web, redes y anuncios del lanzamiento) |
| **Textos que venden** | `marketing-skills:copywriting`, `marketing-skills:copy-editing`, `humanizer` (que no suenen a IA) | `marketing-skills:marketing-psychology`, `marketing-skills:cro` (más contactos y ventas) | `marketing-skills:popups`, solo si aportan y nunca molestando |
| **SEO** | `marketing-skills:seo-audit` (lo básico) | `marketing-skills:site-architecture`, `marketing-skills:schema` | `marketing-skills:ai-seo` (aparecer en las búsquedas con IA), `marketing-skills:conversion-tracking` (medir contactos y ventas) |
| **Movimiento** | — | `emil-design-eng`, `animate` (animación moderada) | `choreograph`, `animation-performance`, `gestures`, `review-animations`, `improve-animations` |
| **Componentes** | — | **Cult UI** y `vercel-react-best-practices` (solo si el proyecto usa React) | Lo mismo, con más componentes a medida |
| **Pruebas y revisión** | `webapp-testing`, `web-design-guidelines`, **Playwright** (celular, tablet y computadora) y `shared/scripts/auditoria.py` | `design:accessibility-review` | `break-ui` (datos extremos), auditoría completa del sitio y velocidad medida antes y después |

- Playwright, `webapp-testing` y el script de auditoría van en los tres planes, porque el piso de calidad hay que **comprobarlo**, no suponerlo.
- **`slides` (UI UX Pro Max)** queda instalada para las presentaciones de Raúl (propuestas a clientes), pero no forma parte de los planes.

## Ponytail: solo en la lógica, nunca en el diseño

Ponytail sirve para **ahorrar tokens y código** en la parte técnica: backend, modelos, vistas, API, sistemas de gestión, scripts y lógica de JavaScript.

**No se aplica al diseño ni al frontend visual.** Nunca recorta:
- HTML, CSS, animaciones ni microinteracciones;
- secciones, fotos, vídeo ni detalles del diseño aprobado en Claude Design.

En el Premium la animación y los detalles **son el producto**: ahí no se simplifica nada.

**Lo que Ponytail tampoco recorta** (ya viene así de fábrica, y aquí es obligatorio):
- seguridad (`seguridad.md`);
- validaciones;
- accesibilidad;
- manejo de datos y dinero.

**Código entendible siempre.** Que el código sea corto no significa que sea críptico. Cualquiera que abra el proyecto tiene que entenderlo:
- **estructura clara y predecible:** carpetas por módulo y nombres que dicen lo que hacen;
- **comentarios en español** que explican el *porqué* en las partes no obvias: reglas de negocio, cálculos, seguridad, decisiones de diseño técnico;
- **encabezado corto** en cada archivo importante, que diga qué contiene;
- **README del proyecto** con cómo instalarlo, cómo está organizado y dónde está cada cosa.

## Paso de preparación (al empezar cada proyecto)

1. **Revisa qué skills y plugins hay disponibles** en la sesión (la lista de skills del sistema).
2. **Playwright ya viene con este plugin** (`.mcp.json`).
3. **Si falta alguna del plan, díselo a Raúl** con su origen y no sigas como si estuviera.

   | Skill o plugin | Origen |
   |---|---|
   | superpowers | Plugin oficial `superpowers` |
   | frontend-design | Plugin oficial `frontend-design` |
   | Ponytail | Plugin: `/plugin marketplace add DietrichGebert/ponytail` y `/plugin install ponytail@ponytail` |
   | Marketing Skills (`marketing-skills:*`) | Plugin: `/plugin marketplace add coreyhaines31/marketingskills` y `/plugin install marketing-skills@marketingskills` |
   | impeccable | `github.com/pbakaus/impeccable` |
   | emil-design-eng y las de animación | `github.com/emilkowalski/skills` |
   | taste-skill | `github.com/leonxlnx/taste-skill` |
   | ui-ux-pro-max, ui-styling, brand, design-system, banner-design, slides | `github.com/nextlevelbuilder/ui-ux-pro-max-skill` (carpeta `.claude/skills/`) |
   | webapp-testing, canvas-design | `github.com/anthropics/skills` |
   | unslop | `github.com/heydamir/unslop` |
   | humanizer | `github.com/blader/humanizer` |
   | vercel-react-best-practices y web-design-guidelines | `github.com/vercel-labs/agent-skills` |
   | Cult UI | Componentes React por proyecto, desde `cult-ui.com` (no es una skill) |

4. **Instalación:**
   - **Skills sueltas:** si Raúl aprueba instalar una, clona el repo en una carpeta temporal, **léela antes de instalarla** y cópiala a `~/.claude/skills/<nombre>/`. Las de UI UX Pro Max van juntas, como carpetas hermanas, porque se llaman entre ellas.
   - **Plugins:** se instalan con los comandos de la tabla.
   - No ejecutes scripts de un repo sin haberlos leído.
