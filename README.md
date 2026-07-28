# VELTOR — Brief de Desarrollo | Landing Page

Este documento es el informe base para construir la landing page institucional de **VELTOR**. Toda la información aquí contenida fue extraída y analizada directamente de los archivos entregados por el cliente en la carpeta `imagenes/` (logotipos, mockups de referencia, PDF de instrucciones y archivo de textos exactos).

El desarrollador trabajará sobre una **plantilla base HTML ya existente**, para la cual ya se entregó por separado un prompt inicial de adaptación. **Este README no define ni sugiere la estructura de secciones de la página** — esa estructura ya está resuelta por la plantilla base y el prompt inicial. Este documento cubre negocio, marca, estilo, efectos y assets.

---

## 1. Sobre el negocio

**Nombre:** VELTOR
**Eslogan:** "Conexiones que generan resultados" (siempre como texto independiente, nunca integrado al logotipo)

**Qué es:** VELTOR es una organización institucional dedicada a desarrollar **comunidades empresariales** en distintas ciudades de la República Mexicana, donde empresarios, emprendedores y profesionales construyen relaciones de confianza, colaboración y crecimiento.

**Qué NO es:** Esta landing **no es una página de ventas**. No vende afiliaciones, no invita a desayunos o encuentros, no promete ingresos, resultados, exclusividad territorial ni aceptación automática.

**Objetivo de la landing:** Despertar en personas de cualquier parte de México el interés por conocer el proceso para desarrollar una Comunidad VELTOR como **Coordinador Oficial**. El criterio de éxito es que el visitante piense: *"Me interesa desarrollar VELTOR en mi ciudad. ¿Cómo puedo conocer el proceso?"*

**Programa / "servicio" central:** El rol de **Coordinador Oficial VELTOR** — quien convoca, organiza, acompaña y comunica una comunidad empresarial en su ciudad, bajo lineamientos institucionales y en comunicación con Dirección General.

**Alcance geográfico:** Nacional (República Mexicana). No está atado a una sola ciudad o estado — evitar cualquier referencia técnica o de contenido que sugiera lo contrario.

**Dirección física / horarios:** No aplican. VELTOR opera como organización nacional sin sede única publicada.

**Contacto oficial:**
| Canal | Dato |
|---|---|
| WhatsApp | 77 1761 9510 |
| Correo electrónico | veltor911@gmail.com |
| Facebook | Veltor |

---

## 2. Fuente de contenido (copy)

Los textos de la landing **no deben redactarse ni parafrasearse** — ya están aprobados por el cliente. Usa como fuente única y literal:

- `imagenes/Textos_Exactos_Landing_VELTOR.txt` — copy exacto de cada módulo, menú, botones, formulario y footer.
- `imagenes/VELTOR_Instrucciones_Implementacion_Landing.pdf` — instrucciones de implementación, composición visual y reglas por módulo (mismo contenido que `Landing page Veltor.pdf`, es un archivo duplicado).

Todos los textos deben implementarse **mediante HTML/CSS real** (no como texto incrustado en imágenes). Los mockups de referencia (`01_Hero_Referencia.png` a `07_Footer_Referencia.png`) son guías de composición visual, tono y jerarquía — no archivos para exportar o publicar tal cual.

---

## 3. Identidad de marca (branding)

### Paleta de colores

Extraída directamente de los archivos oficiales de logotipo (`Logotipo_VELTOR_Horizontal_OFICIAL.png` / `Logotipo_VELTOR_Vertical_OFICIAL.png`) mediante muestreo de color:

| Color | HEX | Uso |
|---|---|---|
| Blanco profundo | `#FFFFFF` | Fondo principal |
| Azul marino VELTOR | `#04255C` | Texto principal, franjas, botones, navegación |
| Verde turquesa VELTOR | `#039A7F` | Acentos de marca, detalles del logotipo, énfasis tipográfico |
| Plata azulado (fondo alterno) | `#EDF1F8` | Fondos sutiles alternos entre módulos (ver mockup de referencia "Modelo VELTOR") |

**Reglas de color (no negociables):**
- Mantener siempre blanco profundo, azul marino y verde turquesa como base.
- Evitar grises tristes, beige, crema, amarillo, texturas o geometría dominante.
- Tintes más claros/oscuros del verde turquesa pueden usarse para estados hover o detalles de íconos, siempre partiendo del HEX base.

### Tipografía sugerida

Los mockups de referencia muestran consistentemente una combinación de dos familias:

- **Encabezados / titulares grandes:** una serif elegante y editorial (ej. *Playfair Display*, *Lora* o *Fraunces*) — aporta el carácter premium e institucional visto en los módulos "Identidad" y "Coordinadores Oficiales".
- **Cuerpo de texto, menú, botones y etiquetas:** una sans-serif geométrica y limpia (ej. *Poppins*, *Manrope* o *Montserrat*) — coherente con el trazo geométrico del wordmark "VELTOR" del logotipo.

### Logotipo

- Versión horizontal: para header/menú.
- Versión vertical: para footer (colocado sobre franja azul marino, sin modificar).
- **No rediseñar, recortar, reconstruir ni alterar** colores, proporciones, cortes, letras o espaciado del logotipo bajo ninguna circunstancia (única edición permitida: remoción de fondo, ver sección 6).

---

## 4. Estilo visual obligatorio

El proyecto debe transmitir un estándar **premium, enterprise y corporativo de marca**, con una ejecución **nivel big tech**: elegante, sobria y minimalista. Espacios amplios, tipografía cuidada, transiciones suaves y ausencia de elementos recargados o "genéricos de plantilla".

---

## 5. Efectos y animaciones requeridos

- **Animaciones de scroll:** efectos de entrada y transición al hacer scroll a lo largo de toda la página (fade-in, desplazamientos suaves, reveal progresivo de contenido).
- **Pantalla de carga (preloader):** spinner de carga junto con el logotipo del negocio, mostrado antes de renderizar el sitio.
- **Animación del título en el Hero:** aplicar efecto tipográfico al titular principal — máquina de escribir (typewriter), cambio de color progresivo en las letras, u otro efecto tipográfico equivalente que refuerce la sensación premium/big tech.

---

## 6. Instrucciones sobre assets

- **El logotipo viene con fondo:** todos los archivos de logotipo entregados (`Logotipo_VELTOR_Horizontal_OFICIAL.png`, `Logotipo_VELTOR_Vertical_OFICIAL.png`, `logo.jpeg`, `logo-horizontal.jpeg`) tienen fondo blanco sólido. **Debes removerle el fondo** (exportar a PNG/SVG transparente) antes de integrarlo en el sitio. No alterar el logotipo en ningún otro aspecto durante ese proceso.
- **Fondo del Hero:** usar `01_Hero_Fondo_Con_Degradado_USAR.png` completo, tal cual, como fondo de la sección de inicio. No recortar el área blanca ni sustituir el degradado ni superponerlo como tarjeta o bloque rectangular.
- **Mockups de referencia** (`01_Hero_Referencia.png` a `07_Footer_Referencia.png`): úsalos únicamente como guía de composición, proporción y estilo visual — no son archivos finales ni contienen el copy definitivo.
- **`Landing page Veltor.pdf`** y **`VELTOR_Instrucciones_Implementacion_Landing.pdf`** son el mismo archivo duplicado; basta con consultar uno.
- No agregar ícono, logotipo ni botón flotante de WhatsApp en ningún punto del sitio.
- Los únicos botones/CTA autorizados en todo el sitio son: **DESCUBRE VELTOR**, **CONOCER EL PROCESO** y **SOLICITAR INFORMACIÓN**. No agregar botones o llamadas a la acción adicionales.
- No agregar estadísticas, precios, compensaciones ni testimonios — no existen en el material entregado y no deben inventarse.

---

## 7. Nota para el desarrollador

Este brief es el punto de partida, no el resultado final. Puedes (y debes) **iterar sobre el proyecto usando Claude Code**, dándole instrucciones las veces que sea necesario — ajustando estilos, animaciones, textos o comportamiento — hasta lograr que el resultado final cumpla con todo lo descrito en este documento.

---

## 8. Checklist de desarrollo

- [ ] Remover el fondo del logotipo (versión horizontal y vertical) y exportar en PNG/SVG transparente, sin alterar colores ni proporciones.
- [ ] Implementar la paleta de colores oficial (`#FFFFFF`, `#04255C`, `#039A7F`, `#EDF1F8`).
- [ ] Aplicar la tipografía sugerida (serif editorial en titulares + sans-serif geométrica en cuerpo/UI) o una equivalente.
- [ ] Construir el preloader con spinner + logotipo del negocio.
- [ ] Implementar la animación tipográfica del titular del Hero (typewriter, cambio de color u otro efecto).
- [ ] Implementar animaciones/efectos de scroll en toda la página.
- [ ] Cargar todos los textos desde `Textos_Exactos_Landing_VELTOR.txt`, implementados en código (no en imágenes).
- [ ] Usar `01_Hero_Fondo_Con_Degradado_USAR.png` como fondo completo del Hero, sin recortes ni superposiciones.
- [ ] Verificar que solo existan los tres botones autorizados (DESCUBRE VELTOR, CONOCER EL PROCESO, SOLICITAR INFORMACIÓN) y que dirijan a los módulos correctos.
- [ ] Confirmar que no haya ícono/botón flotante de WhatsApp, estadísticas, precios ni testimonios.
- [ ] Conectar el formulario de contacto para enviar los datos al WhatsApp oficial (77 1761 9510) o al mecanismo autorizado.
- [ ] Revisar la vista responsive/móvil (jerarquía, márgenes, sin texto sobre fotografías).
- [ ] Iterar con Claude Code sobre el resultado hasta que coincida con este brief.
