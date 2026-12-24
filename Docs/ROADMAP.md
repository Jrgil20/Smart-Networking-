# Roadmap de Cierre — `Smart-Networking-`

Plan de trabajo para cerrar la deuda de seguridad, calidad y presentación de portafolio.

## Fase 1 — Seguridad y limpieza de historial (Prioridad crítica)
- [ ] Rotar/revocar la clave de API de Luma desde el panel oficial de Luma.
- [ ] Purgar `.env.local` del historial de commits (`git filter-repo --path .env.local --invert-paths`) y realizar force-push coordinado.
- [ ] Verificar en Vercel que las variables de entorno usen la nueva clave rotada.

## Fase 2 — Licencia, higiene y nombre
- [ ] Añadir archivo `LICENSE` en la raíz del repositorio.
- [ ] Evaluar en GitHub Settings renombrar `Smart-Networking-` a `Smart-Networking` (y actualizar enlaces en el portafolio si se cambia).
- [ ] Revisar si `.agents/` y `skills-lock.json` deben permanecer versionados en la raíz.

## Fase 3 — Pruebas y CI (sin GPU)
- [ ] Configurar Vitest para pruebas unitarias de utilidades/servicios clave del frontend (`src/`).
- [ ] Añadir `.github/workflows/ci.yml` ejecutando `npm ci`, `npm run lint`, `npx tsc --noEmit`, pruebas y `npm run build`.
- [ ] (Opcional) Añadir job de verificación de los contratos Anchor en `contracts/`.
