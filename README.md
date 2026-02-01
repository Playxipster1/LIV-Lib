# LIV-Lib - Книжный магазин на Django

Интернет-магазин книг с корзиной покупок и системой заказов.

# Установка

# 1. Клонировать репозиторий
git clone https://github.com/YOUR_USERNAME/LIV-Lib.git
cd LIV-Lib

# 2. Создать виртуальное окружение
python -m venv venv

# 3. Активировать окружение
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# 4. Установить зависимости
pip install -r requirements.txt

# 5. Настроить файл .env
cp .env.example .env
# Откройте .env и укажите SECRET_KEY

# 6. Выполнить миграции
python manage.py migrate

# 7. Запустить сервер
python manage.py runserver

# 8. Сайт будет доступен по адресу
http://127.0.0.1:8000/

# 9. Администратор
Для доступа к админке:
python manage.py createsuperuser
Адрес: http://127.0.0.1:8000/admin/

# Лицензия

MIT License

Copyright (c) 2026 Playxipster1

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

Используемые технологии

    Django 6.0.1

    Pillow 12.1.0

    Bootstrap 5

    SQLite (разработка)

    Python 3.14.2
