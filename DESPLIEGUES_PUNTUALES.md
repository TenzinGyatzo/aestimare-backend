# Despliegues puntuales

Cambios que se despliegan por separado, **sin aumento de versión**. No forman parte de ninguna versión de [CHANGELOG.md](CHANGELOG.md).

- **Quickfixes:** correcciones rápidas de fallos detectados internamente o señalados por usuarios.
- **Ajustes puntuales:** mejoras hechas por iniciativa propia; no atienden una falla.

Cada entrada lleva la fecha, la descripción en lenguaje de usuario, el ticket de Jira (espacio Aestimare, `AES-n`), los commits relacionados (hash completo, por repositorio) y la línea «Aceptación»: quién acepta, la fecha y el resultado de las pruebas locales. Aestimare no tiene staging ni huella del paquete (PRO-001, Tabla 3). Las entradas más recientes van arriba.

Formato de una entrada:

```
- **Descripción breve del cambio.** Qué cambia para el usuario. (AES-n)
  - Fecha: AAAA-MM-DD · Desplegado el AAAA-MM-DD
  - Commits — Backend: `<hash>` · Frontend: `<hash>`
  - Aceptación: <nombre>, AAAA-MM-DD, tras pruebas locales de lo tocado (<resultado>).
```

---

## Quickfixes

Sin entradas.

## Ajustes puntuales

Sin entradas.
