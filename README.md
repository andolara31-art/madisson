# Baby shower de Madison

Invitación digital con música opcional, cuenta regresiva, itinerario, ubicación y confirmación de asistencia por WhatsApp.

[Abrir demo](https://madisson.vercel.app) · [Vista de escritorio](docs/preview/desktop.jpg)

<img src="docs/preview/mobile.jpg" alt="Vista de Baby shower de Madison" width="320">

## Calendario y fecha del evento

[CalendarButton.tsx](src/components/CalendarButton.tsx) genera un archivo de calendario en el navegador y abre Google Calendar en Android. La descarga manual del archivo `.ics` permanece disponible como alternativa.

La invitación conserva la fecha original del evento, por lo que el contador muestra ceros una vez pasada la celebración. Para reutilizarla, revisá tanto `EVENT_INFO` en el componente de calendario como la fecha del contador y los textos de [App.tsx](src/App.tsx). Las fotos y la pista de audio dependen de servicios externos.

**Tecnologías** · React, TypeScript, Vite, Tailwind CSS y Motion.

## Desarrollo local

Con Node.js 24 y npm, ejecutá estos comandos desde la raíz del repositorio.

```sh
npm ci
npm run dev
```

## Verificación

Probá la descarga de calendario y verificá el nombre, la fecha y el lugar antes de importar el evento.

```sh
npm run lint
npm run build
npm run preview
```
