# Errores conocidos

Fallos concretos **sin corregir**. Al corregir uno, se borra de aquí y se apunta en el [CHANGELOG](../CHANGELOG.md). Lo que funciona pero está mal resuelto va en [DEUDA_TECNICA.md](DEUDA_TECNICA.md).

**Gravedad:** 🔴 pierde dinero o datos · 🟠 comportamiento incorrecto · 🟢 detalle.

| ID | Error | Área | Gravedad | Falta |
|---|---|---|---|---|
| E-01 | `npm run build` falla en `tsc`: los ejercicios declaran variables que no usan | Compilación | 🟢 | Usarlas o relajar `noUnusedLocals` en `tsconfig.json` |
