віт до лабораторної роботи
Тема:

Віртуальні середовища Python, робота з pip, pipenv, poetry та сторонніми бібліотеками.

Мета роботи:

Ознайомитись із принципами роботи віртуальних середовищ Python, навчитись працювати з менеджерами пакетів pip, pipenv, poetry, встановлювати сторонні бібліотеки та використовувати їх у власних проєктах.

Виконання роботи
Робота з pip

Було перевірено наявність менеджера пакетів pip та виконано ознайомлення з його можливостями.

Використані команди:

python -m pip -V
python -m pip --help
python -m pip list

Отримано список встановлених бібліотек та інформацію про менеджер пакетів Python.

Встановлення бібліотеки requests

Було встановлено бібліотеку requests.

Команда:

python -m pip install requests

Перевірка встановлення:

python -m pip show requests
Створення програми з requests

Було створено файл main.py.

Код програми:
import requests

response = requests.get("https://httpbin.org/")

for line in response.iter_lines():
    print(line)

Програма успішно виконала HTTP-запит та вивела відповідь сервера.

Робота з Flask та jikanpy

Було встановлено бібліотеки:

python -m pip install flask
python -m pip install jikanpy-v4

Створено файл anime.py.

Код програми:
from flask import Flask, render_template
from jikanpy import Jikan

jikan = Jikan()
app = Flask(__name__)

j = jikan.anime(54595, extension="episodes")

@app.route("/")
def home():
    a = ""
    for episode in j["data"]:
        a += f"<p>Епізод {episode['mal_id']} з назвою: {episode['title']} має оцінку {episode['score']}</p>"
    return a

@app.route("/about")
def about():
    return render_template("about.html")

if __name__ == "__main__":
    app.run(debug=True)

Програма запускала Flask-сервер та виводила інформацію про епізоди аніме через API MyAnimeList.

Робота з віртуальним середовищем VENV

Було створено ізольоване середовище Python.

Команди:

python -m venv my_env

Активація середовища:

.\my_env\Scripts\Activate

Після активації встановлено бібліотеки:

python -m pip install requests
python -m pip install flask
python -m pip install jikanpy-v4

Вихід із середовища:

deactivate
Робота з Pipenv

Було встановлено Pipenv.

python -m pip install pipenv

Створення середовища:

python -m pipenv install requests

Перевірка середовища:

python -m pipenv --venv

Дерево залежностей:

python -m pipenv graph

Список бібліотек:

python -m pipenv run pip list

Запуск програми через pipenv:

python -m pipenv run python main.py
Перевірка стилю коду flake8

Встановлення flake8:

python -m pipenv install --dev flake8

Перевірка коду:

python -m pipenv run flake8 . --exclude=my_env

Було виявлено помилки стилю коду та виправлено їх.

Перевірка безпеки залежностей

Було виконано сканування залежностей:

python -m pipenv check --scan

Система перевірила залежності на наявність відомих вразливостей.

Робота зі змінними середовища

Було створено файл .env.

Вміст файлу:
IT_TEST=HelloWorld

Створено файл env_test.py.

Код:
import os

print(f"Значення змінної IT_TEST = {os.environ['IT_TEST']}")

Запуск:

python -m pipenv run python env_test.py

Програма успішно отримала значення змінної середовища.

Робота з Poetry

Було встановлено Poetry.

python -m pip install poetry

Ініціалізація проєкту:

python -m poetry init

Встановлення requests:

python -m poetry add requests

Список залежностей:

python -m poetry show

Дерево залежностей:

python -m poetry show --tree

Запуск програми:

python -m poetry run python main.py

Інформація про середовище:

python -m poetry env list
python -m poetry env info
GitHub

Було створено GitHub-репозиторій та завантажено всі файли проєкту.

Використані команди:

git init
git add .
git commit -m "lab python env"
git branch -M main
Висновок

У ході лабораторної роботи було вивчено принципи роботи менеджерів пакетів Python та віртуальних середовищ.

Мету роботи досягнуто повністю.

Було отримано практичні навички:

роботи з pip;
створення venv;
роботи з pipenv;
роботи з poetry;
встановлення сторонніх бібліотек;
запуску Flask-проєктів;
перевірки залежностей та стилю коду.

Усі поставлені завдання виконано успішно.

Під час виконання роботи виникали труднощі з налаштуванням PowerShell та роботою команд pip, pipenv і poetry, проте всі проблеми були успішно вирішені.

Формат виконання роботи є зручним та дозволяє отримати практичний досвід роботи з Python-інструментами.