[README.md](https://github.com/user-attachments/files/30144852/README.md)
# Interceptor global de errores HTTP — Guía de integración

⚠️ Importante: no tuve acceso a tu proyecto real (solo al PDF de la
actividad y a la captura del árbol de carpetas), así que estos archivos son
una implementación **completa y funcional de ejemplo**, siguiendo la
estructura exacta que se ve en tu captura (`src/app/...`, `countries.module.ts`,
`app.module.ts`, etc). Debes copiar/fusionar estos archivos con tu proyecto real.

## Archivos incluidos y qué hacer con cada uno

```
src/app/
├── shared/
│   ├── interceptors/
│   │   └── error.interceptor.ts        👈 NUEVO: cópialo tal cual a tu proyecto
│   └── services/
│       └── notification.service.ts     👈 NUEVO: cópialo tal cual
├── countries/
│   ├── services/
│   │   └── countries.service.ts        👈 EJEMPLO: usa esto como referencia
│   │       para quitar el catchError() de TU servicio real (mismo patrón)
│   └── pages/
│       └── by-capital-page/
│           └── by-capital-page.component.ts  👈 EJEMPLO de cómo queda un
│               componente consumiendo el servicio sin manejar el mensaje
│               de error manualmente
├── app.module.ts        👈 MODIFICAR: agrega el import y el provideHttpClient
├── app.component.ts     👈 MODIFICAR: inyecta el NotificationService
├── app.component.html   👈 MODIFICAR: agrega el bloque del banner de error
└── app.component.css    👈 MODIFICAR: agrega los estilos del banner
```

## Pasos para integrarlo en TU proyecto (VS Code)

1. **Copia las 2 carpetas nuevas** dentro de tu `src/app/shared/`:
   - `interceptors/error.interceptor.ts`
   - `services/notification.service.ts`

   (si ya tienes una carpeta `shared`, solo agrega las subcarpetas que falten)

2. **Abre tu `app.module.ts` real** y:
   - Importa `errorInterceptor`:
     ```ts
     import { errorInterceptor } from './shared/interceptors/error.interceptor';
     import { provideHttpClient, withInterceptors } from '@angular/common/http';
     ```
   - Si tienes `HttpClientModule` en el arreglo `imports`, **elimínalo**.
   - Agrega en `providers`:
     ```ts
     providers: [
       provideHttpClient(withInterceptors([errorInterceptor])),
     ],
     ```

3. **Abre tu `countries.service.ts` real** (o el servicio que uses) y:
   - Elimina el `.pipe(catchError(...))` de cada método.
   - Deja solo el `return this.http.get<...>(url);`

4. **Abre tu `app.component.ts`** e inyecta el servicio de notificaciones:
   ```ts
   constructor(public notificationService: NotificationService) {}
   ```

5. **Abre tu `app.component.html`** y agrega el bloque del banner de error
   (ver `app.component.html` de este zip) justo arriba de tu `<router-outlet>`.

6. **Agrega los estilos** de `app.component.css` a tu archivo real (o
   fusiónalos si ya tienes estilos).

7. **Prueba el funcionamiento** (para las capturas de evidencia):
   - Prueba una URL que dé 404, por ejemplo cambia temporalmente el endpoint
     a algo inexistente: `https://restcountries.com/v3.1/capital/xyzxyzxyz123`
   - Verás el banner rojo con el mensaje "Recurso no encontrado." aparecer.
   - Revisa la consola del navegador: verás el log técnico del interceptor.

## Comandos útiles

```bash
npm install
ng serve -o
```

## Checklist de evidencias pedidas en el PDF

- [x] Documento de investigación → `RESPUESTAS-INVESTIGACION.md`
      (puedes pasarlo a Word fácilmente, o pídeme el .docx)
- [ ] Captura del código del interceptor (`error.interceptor.ts`)
- [ ] Captura del registro en `app.module.ts`
- [ ] Captura del servicio sin `catchError()`
- [ ] Captura de la app mostrando el mensaje de error
- [ ] Enlace al repositorio de GitHub actualizado
