# Analytics dashboard — landing page de servicios (salud y bienestar)
## Firebase Hosting · Google Analytics 4 · Informes por correo

![Firebase](https://img.shields.io/badge/Firebase-Hosting-orange)
![Google Analytics](https://img.shields.io/badge/Google%20Analytics-4-blue)
![Status](https://img.shields.io/badge/Status-Live-brightgreen)

---

## Descripción

Implementación de analítica web para un cliente del rubro salud y bienestar con sitio alojado en **Firebase Hosting**. El objetivo era entender si la estrategia de contenido generaba tráfico real y si los usuarios navegaban el sitio o se iban desde la página principal. La solución conecta **Google Analytics 4 (`gtag.js`)** al sitio sin modificar la lógica de negocio y permite enviar informes automatizados por correo electrónico al cliente para que consulte sus métricas sin necesidad de entrar a Firebase ni tener conocimientos técnicos.

---

## Contexto y problema

El sitio estaba en funcionamiento pero sin métricas consolidadas de uso. Se necesitaba saber si las acciones de difusión traían visitas reales, cómo se distribuía la navegación entre secciones y qué páginas concentraban la atención.

Las preguntas concretas que guiaron el proyecto:

- ¿Hay tráfico real o el sitio está inactivo?
- ¿Los usuarios interactúan con el sitio o abandonan rápido?
- ¿Qué páginas tienen más visitas y cuáles reciben poca tracción?
- ¿El tráfico es nuevo (adquisición) o recurrente (fidelización), y desde qué canales y ciudades llega?

---

## Stack

| Capa | Tecnología | Rol |
|------|------------|-----|
| Hosting | Firebase Hosting | Sirve el sitio estático y aplica cabeceras `no-cache` en `js`, `css` y `html` |
| Medición | Google Analytics 4 | Captura vistas, eventos, fuentes de tráfico y audiencia[cite:(dashboard-inicio.jpeg), 3] |
| Reportes | GA4 + Correo programado | Envío automático de informes por email al cliente |
| Código | HTML / CSS / JavaScript | Frontend del sitio y scripts modulares |

> El plan gratuito de Firebase (Spark) es suficiente para esta implementación.  
> BigQuery no es necesario: los informes nativos de GA4 y el envío programado por correo cubren el seguimiento sin costo adicional[cite: 2, 3].

---

## Métricas relevadas

### Tráfico — ¿hay movimiento?
- **Usuarios activos** y **usuarios nuevos** → indican el alcance y la proporción de visitantes que llegan por primera vez[cite: 2, 3].
- **Sesiones por fuente/medio** y **usuarios activos por ciudad** → muestran qué canales (como `ig / social`, `(direct) / (none)` o referidos) y ubicaciones aportan visitas[cite: 2, 3].

### Engagement — ¿se quedan o rebotan?
- **Tiempo de interacción medio por usuario** y **número de eventos** → ayudan a distinguir visitas con participación real de salidas rápidas.
- **Porcentaje de rebote** por página → complementa la lectura de permanencia en cada sección.

### Navegación — ¿qué funciona y qué no?
- **Vistas** y **usuarios activos** por título de página o pantalla → identifican qué secciones concentran más lecturas y cuáles tienen menor movimiento.
- **Usuarios nuevos vs. recurrentes** → permiten contrastar captación frente a recurrencia a lo largo del período.

---

## Primeras conclusiones

A partir de las capturas correspondientes al período del **31 de octubre al 27 de noviembre de 2026** (75 usuarios activos, 71 usuarios nuevos, 36 s de tiempo de interacción medio y 648 eventos):

- **Liderazgo de la página principal y secciones clave:** La página principal (*La Clave Fitness Club | Clases de Fitness Online...*) encabeza el movimiento con 100 vistas y 73 usuarios activos (18,7 % de rebote), seguida por *Legales* (42 vistas, 1 usuario activo), *Fit Zone* (19 vistas, 15 usuarios activos) y *Contacto* (12 vistas, 9 usuarios activos y 11,1 % de rebote)[cite: 2]. Secciones como *Fit Fest* y *Fit Studio* registran 7 vistas cada una y *Tienda Online* 5[cite: 2].
- **Origen social y predominio local:** El canal `ig / social` concentra la mayor parte del tráfico (50 usuarios activos y 52 sesiones), y **Córdoba** reúne la mayoría de los usuarios activos (44 de 75), con presencia menor en otras localidades[cite: 2, 3].
- **Margen para profundizar eventos clave:** Aunque se registran 648 eventos totales, el gráfico de *Eventos clave por Plataforma* aún no muestra conversiones marcadas como clave configuradas en este corte, por lo que conviene definir y marcar los eventos de mayor valor para el negocio[cite: 2, 3].

---

## Estructura del repositorio

```text
analytics-dashboard/
├── README.md
├── implementacion/
│   ├── gtag-snippet.html     # Snippet listo para pegar en el <head>
│   └── eventos-custom.js     # Ejemplos de eventos personalizados con gtag
└── capturas/
    ├── dashboard-resumen.png
    └── dashboard-navegacion.png

**Tecnologías:** Firebase · Google Analytics 4 · Looker Studio · HTML / CSS / JS  
**Tipo:** Proyecto freelance · Analítica web · Dashboard de cliente

---

[nvherreramartinez](https://github.com/nvherreramartinez)
