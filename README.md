# Бот (Rasa)

Короткое описание: проект содержит скрипты и конфигурацию для чат-бота на основе Rasa, вспомогательные утилиты и данные для обучения NLU/диалогов.

Содержимое репозитория:
- скрипты: `check_and_fill.py`, `create_presentation.py`, `db_utils.py`, `repair_stats.py`, `telegram_bridge.py`, `export_names_for_translation.py`, `health_actions.py`
- пакет действий: `actions/`
- данные тренировки: `data/` (nlu.yml, stories.yml, rules.yml)
- конфигурация: `domain.yml`, `endpoints.yml`

Безопасность и приватные данные
- Никогда не загружайте в публичный репозиторий файлы с реальными ключами и учетными данными (например, `credentials.yml`, `.env`, `config.yml`).
- Для конфигураций с секретами используйте `config.example.yml` (шаблон) и добавьте реальные файлы в `.gitignore`.

Модели и большие артефакты
- Папку `models/` не рекомендуется пушить — вместо этого укажите в README, как восстановить модели (скрипт тренировки или ссылка на артефакт).

Как начать (локально)
1. Создайте виртуальное окружение и установите зависимости (пример для pip):

```bash
python -m venv .venv
source .venv/bin/activate  # или .venv\\Scripts\\activate на Windows
pip install -r requirements.txt  # если есть
```

2. Создайте `config.yml` и `credentials.yml` на основе `config.example.yml` и не загружайте их в репозиторий.

3. Запустите локально бот/тесты согласно вашим инструкциям (например, `rasa train` и `rasa run`).

Добавление в GitHub
- Убедитесь, что в репозитории нет секретов: замените реальные файлы на `*-example.yml` и добавьте реальные в `.gitignore`.
- Инициализация git и пуш на GitHub:

```bash
git init
git add .
git commit -m "Initial commit — project sources (no secrets)"
# создать репозиторий на GitHub и затем:
git remote add origin https://github.com/USERNAME/REPO.git
git branch -M main
git push -u origin main
```

**Получение больших файлов данных (CSV)**

- Не добавляйте большие CSV-файлы в публичный репозиторий. В этом проекте примеры больших файлов: `food_products_for_translation.csv`, `food_products_off.csv`.
- Способы получить файлы локально:
  - Если файл генерируется скриптом в репозитории, запустите соответствующий скрипт, например:

```powershell
python export_names_for_translation.py
# при необходимости укажите аргументы скрипта
```

  - Если файлы поставляются извне, скачайте их и поместите в проект (например в `data/` или в корень).

- Рекомендуемое расположение (локально):

  - `data/food_products_for_translation.csv`
  - `data/food_products_off.csv`

- Не забывайте игнорировать эти файлы в Git (добавьте в `.gitignore`) или храните их в стороннем хранилище.

- Если нужно хранить большие файлы вместе с репозиторием, используйте Git LFS:

```powershell
pip install git-lfs
git lfs install
git lfs track "data/*.csv"
git add .gitattributes
git commit -m "Track large CSVs with Git LFS"
```

  Учтите, что миграция существующей истории (если файлы уже были закоммичены) потребует дополнительных шагов (`git lfs migrate import` или `git filter-repo`/BFG).

Если хотите, могу дополнить README инструкцией по воспроизведению моделей или примерами env-файлов.

Run Rasa locally
1. Создайте виртуальное окружение и установите зависимости:

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
pip install -r requirements.txt
```

2. Создайте локальные файлы конфигурации по образцу:

```bash
cp config.example.yml config.yml
# или вручную создайте config.yml и credentials.yml на основе шаблона
```

3. Обучите или подготовьте модели (если у вас есть данные):

```bash
rasa train
```

4. Запустите сервер действий (action server) в отдельном терминале:

```bash
rasa run actions
```

5. Запустите Rasa (API-enabled) или режим shell:

```bash
# запустить Rasa с API (лучше для интеграции с bridge/telegram)
rasa run --enable-api

# или интерактивно
rasa shell
```

6. Проверка взаимодействия с actions server

По умолчанию `endpoints.yml` ожидает action server на `http://localhost:5055/webhook` — убедитесь, что `rasa run actions` запущен и доступен по этому адресу.

Notes
- Если вы используете `telegram_bridge.py`, заполните `credentials.yml` и `config.yml` соответствующими токенами и настройками.
- Модели и большие CSV-файлы не включены в репозиторий; используйте локальную генерацию или внешнее хранилище.

