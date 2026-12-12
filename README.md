# Блогикум

Для запуска нужен Python 3.12. Команды для Windows PowerShell из корня проекта.

```powershell
py -3.12 -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe blogicum/manage.py migrate
.\venv\Scripts\python.exe blogicum/manage.py loaddata db.json
.\venv\Scripts\python.exe blogicum/manage.py runserver
```

Сайт откроется по адресу http://127.0.0.1:8000/. Команда loaddata загружает примеры публикаций при первом запуске.

Для запуска тестов выполните `.\venv\Scripts\python.exe -m pytest`.
