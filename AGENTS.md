# AGENTS.md

Repositorio público de Cloud Native Santo Domingo, comunidad oficial de la CNCF en la República Dominicana. Guarda los manuales de eventos y recibe las propuestas de charlas como issues. No hay código que compilar ni pruebas que correr.

## Qué hay aquí

- `README.md`: portada e índice de los manuales.
- `manual_de_eventos.md`: manual general. Resume los demás y enlaza a cada uno.
- `eventos/`: un manual por rol: staff, voluntarios, ponentes y proveedores de comida.
- `.github/ISSUE_TEMPLATE/propuesta-de-charla.yml`: formulario para proponer una charla.
- `.github/workflows/auto-triage-proposals.yml`: pone etiquetas, milestone y responsable a cada propuesta. Responde a `/triage`, `/labels`, `/milestones` y `/assign <usuario>` en los comentarios.
- `OWNERS`, `OWNERS_ALIASES` y `.github/CODEOWNERS`: quién revisa y aprueba.

El código del sitio web está en [cloudnativesdq/website](https://github.com/cloudnativesdq/website).

## Reglas

- Escribe en español, claro e inclusivo. Explica las siglas y los términos en inglés la primera vez.
- Los enlaces entre archivos son relativos al archivo que los contiene: `eventos/staff-handbook.md` desde la raíz, `staff-handbook.md` o `../manual_de_eventos.md` desde `eventos/`. Nunca uses `file://` ni rutas de tu computadora.
- Varias reglas se repiten en el manual general y en el manual del rol, por ejemplo la reserva de comida con una semana de antelación o los distintivos rojos de "No Fotos". Si cambias una, búscala en todos los archivos y cámbiala en todos.
- Si cambias un título de `manual_de_eventos.md`, actualiza también su índice.
- No inventes fechas, sedes, patrocinadores, ponentes, precios ni cantidades. Si falta un dato, pregunta.
- No cambies el sentido de las reglas de seguridad, privacidad de fotos, alérgenos o Código de Conducta sin que lo pida el equipo organizador.
- El repositorio es público: no agregues correos, teléfonos ni otros datos personales.
- El workflow lee el texto del formulario (`Workshop`, `Session`, `Virtual`, `Onsite`, `Q1` a `Q4`, `Periodo Sugerido (Trimestre)`). Si cambias esas opciones, cambia también el workflow. Cada año hay que cambiar los trimestres del formulario, crear los milestones con el mismo formato (`2027 Q1`) y comprobar que el workflow los asigna.
- Trabaja en una rama y abre un pull request. No comentes, etiquetes ni cierres issues si no te lo piden.

## Antes de terminar

Este comando no debe mostrar nada:

```bash
grep -rnE "\]\((file:|/Users/|/home/)" --include="*.md" .
```

Comprueba que cada enlace relativo que tocaste abre un archivo que existe.
