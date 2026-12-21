---
name: ambientar
description: Instala la ontología corporativa declarada en pyproject.toml y deja los estándares vigentes en .ontologia/ para el perfil del proyecto.
---

# Skill · /ambientar

Cuando el usuario ejecute `/ambientar`:

1. Pregunta, si no está claro, el perfil del proyecto: `backend` (por defecto), `data`, `python` o `all`.
2. Crea y activa el entorno virtual si no existe:
   ```bash
   python3 -m venv .venv
   . .venv/bin/activate          # Windows: .venv\Scripts\activate
   ```
3. Instala según el estado del repositorio:
   - **Primera clonada** (no existe `requirements-dev.lock`): instala la ontología más reciente declarada en `pyproject.toml` (`[project.optional-dependencies] dev`) y congela la versión:
     ```bash
     pip install -e ".[dev]" && pip freeze --exclude-editable > requirements-dev.lock && ontologia-sync --perfil backend
     ```
     Luego recuerda comitear `requirements-dev.lock`.
   - **Clonadas posteriores** (existe `requirements-dev.lock`): instala exactamente la versión congelada:
     ```bash
     pip install -r requirements-dev.lock && ontologia-sync --perfil backend
     ```
   - **Actualizar** a una versión nueva de la ontología (siempre vía Pull Request):
     ```bash
     pip install -e ".[dev]" --upgrade && pip freeze --exclude-editable > requirements-dev.lock && ontologia-sync --perfil backend
     ```
   Reemplaza `backend` por el perfil elegido en el paso 1.
4. Muestra el resumen de estándares activos en `.ontologia/`: lista los `.md` por carpeta (`00-gobernanza/`, `01-data/`, `02-python/`, `03-backend/`) y marca cuáles tienen `status: aprobado`.
5. Recuerda las prohibiciones clave: no consumir `_raw`/`_stg` desde la API, no exponer PII (`solicitante_rut`, `solicitante_email`) fuera de `_raw`, y pasar `ruff`, `mypy` y `pytest`.
