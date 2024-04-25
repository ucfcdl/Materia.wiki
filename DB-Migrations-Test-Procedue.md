# Notes

- `log_activity` is MyISAM, rest are InnoDB
- ForeignKeys to Django `User` model without copying over from old first will fail.

# DB Migrations test procedure

- Start from a completely empty database
- Import `materia_qa_full.sql`
- Change `log_activity` engine from MyISAM to InnoDB
- Migrate everything except `core`:
  - `./run.sh python manage.py showmigrations` (should be empty)
  - `./run.sh python manage.py migrate admin`
  - `./run.sh python manage.py migrate auth`
  - `./run.sh python manage.py migrate contenttypes` (may be already done, that's fine)
  - `./run.sh python manage.py migrate sessions`
  - `./run.sh python manage.py showmigrations` (confirm all but `core` migrated)
- Fake the initial migration
  - `./run.sh python manage.py migrate core 0001 --fake`
  - `./run.sh python manage.py showmigrations` (confirm `core` migrated to 0001)
- Run the copy users to Django migration
  - `./run.sh python manage.py migrate core 0002`
  - `./run.sh python manage.py showmigrations` (confirm `core` migrated to 0001)
- Manually add a user to auth_user with ID `0`
- Run the rest of the migrations
  - `./run.sh python manage.py migrate core`