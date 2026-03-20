# Smoke-тесты Sauce Demo

Тесты для сайта [Sauce Demo](https://www.saucedemo.com/) на Selenium WebDriver.

## Требования

- Python 3.8+
- Google Chrome

## Запуск

1. **Создать виртуальное окружение:**
   ```bash
   python -m venv .venv
   ```

2. **Активировать:**
   ```bash
   .venv\Scripts\activate
   ```

3. **Установить зависимости:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Запустить тесты:**
   ```bash
   pytest tests/ -v
   ```
