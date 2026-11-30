# Barber Studio 💈

**App web para barberías:** cada cliente tiene su ficha con datos, historial de cortes y fotos, para que el barbero sepa exactamente qué le hizo la última vez.

> El código fuente es privado. Este repositorio muestra qué hace y cómo está construido.

---

## Qué hace

- **Ficha de cliente:** datos de contacto y todo el historial de visitas.
- **Historial de cortes:** cada visita guarda fecha, descripción del corte y fotos.
- **Fotos desde el celular:** el botón *Sacar foto* abre la cámara del teléfono.
- **Repetir:** copia la descripción del último corte a una visita nueva con un toque.
- **Búsqueda y filtros** de clientes.
- **Multi-dispositivo:** se usa desde la computadora o el celular con la misma cuenta.
- **Modo sin conexión a backend:** si no hay Supabase configurado, funciona guardando en el navegador.

## Cómo está construido

| Capa | Tecnologías |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS |
| Backend | Supabase: PostgreSQL, Auth y Storage |
| Seguridad | Row Level Security: cada cuenta ve solo sus clientes, visitas y fotos |
| Fotos | Bucket privado, solo JPEG de hasta 10 MB |
| Deploy | Vercel |

---

Desarrollado por **Santiago De Leonardi** · [GitHub](https://github.com/santideleonardi-blip) · [LinkedIn](https://www.linkedin.com/in/santiago-de-leonardi-131132241/)
