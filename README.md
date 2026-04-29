# PawStudio — Landing Page para Peluquería de Mascotas

> Proyecto real para una peluquería canina en Ciudad Lineal, Madrid.
> El reto fue crear una experiencia visual memorable con CSS puro,
> sin librerías de animación ni frameworks.

🔗 **Demo en vivo:** https://stanvanger.github.io/pawstudioo/

---

## ¿Qué problema resuelve este proyecto?

La peluquería no tenía web. Los clientes llegaban por recomendación o Instagram,
pero no había ningún sitio donde ver los servicios, los precios o reservar cita.

**El objetivo:** una landing page que transmitiera confianza y calidez,
con sistema de reservas online integrado — sin que el cliente tuviera que
instalar nada ni aprender a usar una plataforma nueva.

---

## Problemas técnicos que resolví y por qué importan

### 1. Intro de carga sin librerías externas
**Problema:** quería una pantalla de carga con animación atractiva,
pero librerías como Three.js añadían demasiado peso y causaban
fallos de carga en conexiones lentas (lo aprendí a las malas
en iteraciones anteriores del proyecto).

**Solución:** construí el intro completamente con CSS animations.
40 partículas en forma de rectángulos de colores corporativos
que suben desde abajo, un logo flotante y una barra de progreso.
Todo con `@keyframes`, sin JavaScript más allá de un setTimeout.

**Impacto:** la página carga rápido porque no hay ninguna dependencia externa
bloqueante. Aprendí que CSS puede hacer cosas que normalmente delegamos en JS.

```css
@keyframes particleFloat {
  0%   { opacity: 0; transform: translateY(0) rotate(0deg); }
  10%  { opacity: .7; }
  100% { opacity: 0; transform: translateY(-100vh) rotate(720deg); }
}
```

---

### 2. Menú de navegación con scroll que no fallaba
**Problema:** los botones del nav hacían scroll a la sección correcta en local
pero fallaban al subir a GitHub Pages. Después de mucho depurar, encontré
que el problema era el orden de ejecución del JavaScript.

**Solución:** en lugar de usar `addEventListener` que dependía del orden
de carga del DOM, puse `onclick` directamente en el HTML con una función
global `navGo()`. Hice una versión de prueba mínima primero para aislar
el problema antes de aplicarlo al proyecto completo.

**Impacto:** aprendí a depurar de forma metódica — aislar el problema,
probar la solución mínima y luego integrar. Ese proceso me enseñó más
que haber encontrado la solución a la primera.

```html
<!-- onclick directo en HTML — más fiable en GitHub Pages que addEventListener -->
<a onclick="navGo('servicios')">Servicios</a>
```

```javascript
function navGo(id) {
  var el = document.getElementById(id);
  var navH = document.getElementById('navbar').offsetHeight;
  window.scrollTo({ top: el.getBoundingClientRect().top + window.pageYOffset - navH, behavior: 'smooth' });
}
```

---

### 3. Reservas online sin backend
**Problema:** integrar un sistema de reservas propio requiere backend,
base de datos y gestión de disponibilidad — demasiado para una peluquería pequeña
que necesita algo que funcione hoy.

**Solución:** integré Google Calendar como sistema de reservas.
El cliente ve la disponibilidad real, elige su hueco y recibe
confirmación automática por email. Todo sin que la dueña del negocio
tenga que aprender nada nuevo — ya usa Google Calendar a diario.

**Impacto:** solución práctica y gratuita que el cliente entiende y gestiona
sin ayuda técnica. Aprendí que la mejor solución técnica no siempre
es la más compleja.

---

### 4. Hero responsivo que funciona en todos los tamaños
**Problema:** el hero con el perro flotante y los pills de servicios
quedaba descolocado en pantallas pequeñas y la órbita central
se salía de la pantalla.

**Solución:** usé `clamp()` para tamaños fluidos y oculté la parte
visual del hero en móvil con `display: none`, dejando solo el copy.
En pantallas grandes se muestra la composición completa.

**Impacto:** la experiencia es correcta en todos los dispositivos
sin sacrificar el diseño en desktop.

```css
.orbit-scene {
  width: clamp(280px, 36vw, 480px);
  height: clamp(280px, 36vw, 480px);
}

@media (max-width: 900px) {
  .hero-visual { display: none; }
}
```

---

### 5. SEO local para negocio de mascotas
**Problema:** "peluquería canina Madrid" es una búsqueda muy competida.
Necesitaba afinar el SEO para Ciudad Lineal específicamente.

**Solución:** Schema.org tipo `LocalBusiness` con `areaServed` Ciudad Lineal,
`aggregateRating` real (4.9 sobre 5), `FAQPage` con preguntas reales
y el calendario de reservas enlazado en el Schema como `makesOffer`.

**Impacto:** el negocio aparece en búsquedas locales con datos enriquecidos
y la posibilidad de reservar directamente desde los resultados.

---

## Stack técnico

| Tecnología | Uso |
|---|---|
| HTML5 semántico | Estructura con secciones, roles ARIA y landmarks |
| CSS3 vanilla | Animaciones puras, Flexbox, Grid, clamp(), custom properties |
| JavaScript ES6 | Navegación, menú móvil, FAQ acordeón |
| Google Calendar | Sistema de reservas integrado |
| Schema.org LocalBusiness | SEO estructurado local |
| ARIA | Accesibilidad completa |
| AOS | Animaciones al hacer scroll |
| GitHub Pages | Despliegue estático |

---

## Estructura del proyecto

```
pawstudioo/
├── index.html     ← HTML, CSS y JS en un único archivo
└── README.md
```

> Todo el proyecto está en un único archivo HTML porque es una landing
> page simple. Separar CSS y JS en archivos externos tiene sentido
> cuando el proyecto crece — aquí no añadía valor.

---

## Lo que aprendí construyendo esto

- Que depurar metódicamente (aislar → probar mínimo → integrar)
  es más eficiente que probar cambios al azar
- Que el problema de los botones del nav me enseñó la diferencia entre
  `addEventListener` y `onclick` en el contexto de GitHub Pages
- Que a veces la mejor solución técnica es la que el cliente ya sabe usar
  (Google Calendar en lugar de un sistema de reservas a medida)
- Que CSS puede reemplazar librerías enteras si entiendes bien `@keyframes`

---

## Otros proyectos

| Proyecto | Descripción | Demo |
|---|---|---|
| Gasomotores | Taller mecánico con calculadora de mantenimiento | [Ver](https://stanvanger.github.io/gasomotores/) |
| Zaira Masala | Restaurante indio con menú dinámico desde JSON | [Ver](https://stanvanger.github.io/demo-zaira-masala/) |
| Blog Desierto | Blog de ejercicio con JS vanilla | [Ver](https://stanvanger.github.io/blog-desierto/) |

---

## Sobre mí

Soy **Carolina Quintero**, diseñadora publicitaria reconvertida en desarrolladora frontend.
Aprendo construyendo proyectos reales para clientes reales.

📧 kinterocarolina0@gmail.com
📱 +34 655 607 610
🔗 github.com/Stanvanger
