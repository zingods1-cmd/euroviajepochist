# Europochis · Itinerario

Herramienta web interactiva para visualizar el itinerario del viaje por España e Italia (25 de julio al 28 de agosto). Pensada para compartir por link con la familia — se abre desde cualquier navegador, sin login ni base de datos.

## Qué incluye

- Vista día por día con ciudad, plan del día, hospedaje y traslados.
- Tres relojes en vivo con la hora actual de Argentina, España e Italia.
- Conversión automática de horarios entre las tres zonas.
- Fotos de las principales ciudades del recorrido.
- Navegación por flechas, swipe, o selector de fecha.

## Estructura

```
.
├── index.html      ← la app entera (HTML + CSS + JS + imágenes en base64)
├── vercel.json     ← configuración mínima de Vercel
├── .gitignore
└── README.md
```

Todo está en un solo archivo (`index.html`), incluidas las imágenes embebidas en base64. No hay dependencias ni build step.

## Deploy en Vercel

### Opción A · desde GitHub (recomendada)

1. Subir este repo a GitHub (ver más abajo).
2. Entrar a [vercel.com](https://vercel.com) y loguearse con la cuenta de GitHub.
3. New Project → Import Git Repository → elegir el repo.
4. Deploy (no requiere configurar nada más).

Cada `git push` a la rama principal actualiza el sitio automáticamente.

### Opción B · Vercel CLI

```bash
npm install -g vercel
cd europochis-repo
vercel
```

Seguir los prompts. La primera vez pide login y crea el proyecto.

### Opción C · drag & drop

Entrar a [vercel.com/new](https://vercel.com/new), arrastrar la carpeta al navegador y listo.

## Subir a GitHub

Desde la carpeta del proyecto:

```bash
git init
git add .
git commit -m "primer commit"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/europochis.git
git push -u origin main
```

Antes hay que crear el repo vacío en github.com (sin README ni licencia para evitar conflictos).

## Nota sobre privacidad

**Recomendación fuerte: hacer el repo privado en GitHub.**

El archivo contiene información sensible: fechas exactas de viaje, direcciones de hospedajes, nombres de familiares. Si el repo es público:

- Cualquiera puede saber que la casa va a estar vacía por 34 días.
- Las direcciones y datos quedan indexados por buscadores.
- El código fuente completo queda disponible.

El deploy en Vercel funciona igual con repos privados. La URL pública de Vercel (tipo `europochis.vercel.app`) no queda indexada mientras no se linkee desde ningún lado público, así que se puede compartir solo por WhatsApp con la familia.

Si se busca más protección, Vercel ofrece protección con contraseña en planes pagos.
