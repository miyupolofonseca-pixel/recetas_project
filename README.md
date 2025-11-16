Proyecto Django minimal para 'recetas' creado automáticamente.
Instrucciones rápidas:
1. Crear y activar un virtualenv
   python -m venv .venv
   source .venv/bin/activate  # unix/mac
   .venv\Scripts\activate  # windows

2. Instalar dependencias
   pip install -r requirements.txt

3. Migrar
   python manage.py migrate

4. (Opcional) Crear superuser
   python manage.py createsuperuser

5. Importar dataset (si copiaste recetas.csv a core/ia/artefactos/recetas.csv)
   python scripts/import_recetas.py

6. Ejecutar servidor
   python manage.py runserver
