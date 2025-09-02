- docker compose run web django-admin startproject mysite .

- docker compose up

- docker compose run web python manage.py migrate

- docker compose run web python manage.py showmigrations

- docker compose run web python manage.py createsuperuser --username admin --email admin@example.com

- acct/pw: admin/admin

- 你沒看到 migration 檔案被建立是因為你目前使用的是 Django 內建的 migrations，這些不是你自己建立的。

- 內建 migrations - Django 框架自帶的 -> admin、auth、contenttypes、sessions 等 -> 這些在 Django 安裝時就存在，不會在你的專案中產生檔案

- docker compose run --rm web /bin/bash

- pip list

- pip show django

- python --version
