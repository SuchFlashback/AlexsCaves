# Cambios de la comunidad en el port de Alex's Caves

Los parches anteriores están en el historial de git, con mensajes «Community patch: …» (`git log --oneline`; el
instalado como `-comunidad` es `lab10`, commit `632135f`). Desde el 10/12, cada cambio va marcado en el código con
`// comunidad:` y se apunta aquí.

## lab11 (10/12): encantamientos con fallos de código

Los tres fallos son **de origen**: el código de `main` (1.20.1) de AlexModGuy/AlexsCaves es igual. Sin commit todavía.
Jar: `ports/dist/alexscaves-2.0.2-comunidad-lab11-neoforge-1.21.1.jar`. Detalle, cifras y plan de prueba:
`neo/guia/encantamientos/arreglos.md`.

- **Llamada trazada** (`MagicConchItem.releaseUsing`): `nextInt(max(nivel − 2, 0))` y `nextInt(max(nivel − 3, 0))`
  llegaban a `nextInt(0)`, que lanza una excepción: con los niveles I–III la caracola no invocaba a nadie. Ahora un
  límite 0 suma 0 (`nextIntOrZero`). El nivel IV no cambia.
- **Bramido exigente** (mismo método): `setDamageValue(Math.min(0, daño − 1))` dejaba la caracola como nueva. Quitado:
  usarla no la gasta ni la repara.
- **Agua-paración** (`SeaStaffItem.inventoryTick`): el mismo `Math.min` reparaba el bastón entero de golpe. Ahora
  `Math.max`: 1 punto cada vez.
- **Respiro a la sombra** (`DreadbowItem`): sin cambios. Hace falta 1 flecha para tensar, como Infinidad en vanilla.

Los tres cambios mandan en el servidor (la invocación y el bastón solo corren allí; la durabilidad de la caracola la
corrige el servidor). La versión del mod sigue siendo 2.0.2, así que los clientes con el jar viejo pueden entrar: basta
con ponerlo en el servidor, y en el modpack en la siguiente versión, para que todos tengan el mismo.
