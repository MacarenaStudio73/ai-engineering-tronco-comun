---
trigger: always_on
---

# Uso de la ontología del proyecto

1. Antes de proponer código, endpoints, capas de datos o tests, revisa los estándares vigentes dentro de `.ontologia/`:
   - `.ontologia/00-gobernanza/`
   - `.ontologia/01-data/`
   - `.ontologia/02-python/`
   - `.ontologia/03-backend/`
2. Aplica **únicamente** notas cuyo frontmatter tenga `status: aprobado`.
3. Si `.ontologia/` no existe todavía, pídele al usuario ambientar el proyecto antes de continuar:
   - Primera clonada o proyecto sin `requirements-dev.lock`:
     ```bash
     python3 -m venv .venv
     pip install -e ".[dev]" && pip freeze --exclude-editable > requirements-dev.lock && ontologia-sync --perfil backend
     ```
   - Clonadas posteriores (ya existe `requirements-dev.lock`):
     ```bash
     python3 -m venv .venv
     pip install -r requirements-dev.lock && ontologia-sync --perfil backend
     ```
4. Reglas que nunca se rompen:
   - La API nunca lee `_raw` ni `_stg`; el consumo va siempre por `_acc`.
   - Nunca expongas PII (`solicitante_rut`, `solicitante_email`) fuera de `_raw`.
   - Todo cambio debe pasar `ruff`, `mypy` y `pytest`.
5. El insumo crudo del proyecto es `data/soporte_raw.csv`; trátalo como capa `_raw` (no se consume directamente).
