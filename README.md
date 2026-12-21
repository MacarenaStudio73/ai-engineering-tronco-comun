# ai-engineering-tronco-comun

Proyecto base del tronco común de AI Engineering (clasificador de tickets de soporte). Los estándares corporativos viven en la ontología [`ontologia-unlearni`](https://github.com/MacarenaStudio73/ontologia-unlearni) y se instalan como dependencia de desarrollo declarada en `pyproject.toml`:

```toml
[project.optional-dependencies]
dev = [
    "ontologia-unlearni @ git+https://github.com/MacarenaStudio73/ontologia-unlearni.git@main",
]
```

## Ambientar el proyecto

Crea y activa un entorno virtual:

```bash
python3 -m venv .venv
. .venv/bin/activate          # Windows: .venv\Scripts\activate
```

### Primera clonada (proyecto nuevo, sin `requirements-dev.lock`)

```bash
pip install --upgrade pip && pip install -e ".[dev]" && pip freeze --exclude-editable > requirements-dev.lock && ontologia-sync --perfil backend
```

Instala la versión más reciente de la ontología (`main`) y `requirements-dev.lock` congela el commit exacto. `--exclude-editable` evita que el lock guarde la ruta local de este proyecto, que sería distinta en cada computador. Comitea `requirements-dev.lock`.

### Clonadas posteriores (ya existe `requirements-dev.lock`)

```bash
pip install -r requirements-dev.lock && ontologia-sync --perfil backend
```

Instala exactamente la versión congelada, así todo el equipo queda con los mismos estándares.

### Actualizar a una versión nueva de la ontología

```bash
pip install --upgrade pip && pip install -e ".[dev]" --upgrade && pip freeze --exclude-editable > requirements-dev.lock && ontologia-sync --perfil backend
```

Hazlo en un Pull Request y comitea el nuevo `requirements-dev.lock`.

Perfiles de `ontologia-sync`: `backend` (por defecto para este proyecto), `data`, `python` y `all`.

## Dónde queda cada cosa

| Qué | Dónde | ¿Va en Git? |
| --- | --- | --- |
| Estándares vigentes para Antigravity | `.ontologia/` | No (está en `.gitignore`) |
| Versión congelada de la ontología | `requirements-dev.lock` | Sí |
| Insumo crudo de tickets | `data/soporte_raw.csv` | Sí |
| Regla y skill de Antigravity | `.agents/rules/usar-ontologia.md`, `.agents/skills/ambientar/SKILL.md` | Sí |

Antigravity lee `.agents/rules/usar-ontologia.md` automáticamente y revisa `.ontologia/` antes de proponer código. También puedes usar la skill `/ambientar`.
