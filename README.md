# Calculadora Angular (Prueba PW65)

Aplicación web de calculadora básica con historial de resultados almacenado en `localStorage`, realizada como prueba práctica de Programación y Plataformas Web (periodo 65, UPS).

## Tecnologías

- Angular 18 (`^18.2.0`)
- Angular CLI `^18.2.8`
- TypeScript `~5.5.2`
- RxJS `~7.8.0`

## Estructura

- `calculadora/src/app/components/home/`: vista de inicio.
- `calculadora/src/app/components/operaciones/`: componente con operaciones de suma, resta, multiplicación, división y listado de resultados.
- `calculadora/src/app/services/operacion.service.ts`: servicio para guardar, consultar y eliminar resultados en `localStorage`.
- `calculadora/src/app/app.routes.ts`: rutas `/home` y `/operaciones`.

## Cómo ejecutarlo

```bash
cd calculadora
npm install
npm start
```

La aplicación queda disponible en `http://localhost:4200/`.

## Estado / notas

Prueba académica sin mantenimiento.
