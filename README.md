# Test Project

## Команды для установки и запуска

git clone https://github.com/

cd Test_project

python -m venv venv


**Windows:**

venv\Scripts\activate

**Linux / macOS:**

source venv/bin/activate

pip install -r requirements.txt

pytest

pytest -v

pytest --alluredir=allure-results

allure serve allure-results


**Примечание:** для работы Allure необходимо установить Allure Commandline и Java.