Основы методологии DevOps
# Практическое задание 2.4
**Дисциплина:** Основы методологии DevOps  
**Студент:** [Золотухин Александр Викторович]  
**Группа:** [3315д]  

## Цель работы
Написать скрипт на Python, который проверяет веб-страницы из списка на предмет изменения их содержимого с момента последнего обхода, и формирует отчет.

---

## Теоретические сведения
Для отслеживания изменений на веб-страницах используется **хеширование содержимого**.
1. Скрипт скачивает HTML-код страницы (или любой другой контент).
2. Вычисляется его криптографический хеш (в данном случае `SHA-256` с помощью встроенной библиотеки `hashlib`).
3. Хеш — это строка фиксированной длины. Если содержимое страницы изменится хотя бы на один байт, хеш изменится полностью.
4. Хеши сохраняются в файл `hashes.json`. При следующем запуске скрипт сравнивает текущий хеш с сохраненным.

**Необходимое окружение:**
- Python 3.
- Установленная библиотека `requests` (`pip install requests`).
- Файлы `link.txt` (список URL) и `hashes.json` (создается автоматически).

---

## Ход выполнения

### Модификация примера
Оригинальный код из примера был упрощен:
1. Убран модуль `pathlib` (используются стандартные `os.path`), чтобы уменьшить количество импортов.
2. Упрощена логика работы с файлами.
3. Добавлен заголовок `User-Agent`, так как многие современные сайты блокируют запросы от стандартного Python-скрипта (выдают 403 Forbidden).
4. Используется `response.content` (байты), а не `response.text` (строка), так как хеширование байтов надежнее и не зависит от кодировки страницы.

### Код скрипта (`check_changes.py`)

```python
import requests
import hashlib
import json
import os
import time

LINKS_FILE = "link.txt"
HASHES_FILE = "hashes.json"
REPORT_FILE = "report.txt"

def check_pages():
    if not os.path.exists(LINKS_FILE):
        print(f"[Ошибка] Файл {LINKS_FILE} не найден.")
        return

    with open(LINKS_FILE, "r", encoding="utf-8") as f:
        links = [line.strip() for line in f if line.strip()]

    old_hashes = {}
    if os.path.exists(HASHES_FILE):
        with open(HASHES_FILE, "r", encoding="utf-8") as f:
            old_hashes = json.load(f)

    new_hashes = {}
    report_lines = []

    for url in links:
        try:
            headers = {"User-Agent": "Mozilla/5.0 (DevOps-Monitor)"}
            response = requests.get(url, headers=headers, timeout=10)
            response.raise_for_status()
            
            current_hash = hashlib.sha256(response.content).hexdigest()
            
            if url not in old_hashes:
                report_lines.append(f"[NEW] {url} - первый обход")
            elif current_hash != old_hashes[url]:
                report_lines.append(f"[CHANGED] {url} - контент изменился!")
            else:
                report_lines.append(f"[OK] {url} - без изменений")

            new_hashes[url] = current_hash

        except Exception as e:
            report_lines.append(f"[ERROR] {url} - ошибка доступа: {e}")
            if url in old_hashes:
                new_hashes[url] = old_hashes[url]

        time.sleep(1) 

    with open(HASHES_FILE, "w", encoding="utf-8") as f:
        json.dump(new_hashes, f, ensure_ascii=False, indent=2)

    with open(REPORT_FILE, "w", encoding="utf-8") as f:
        f.write("\n".join(report_lines))

    print(f"Готово. Отчет сохранен в {REPORT_FILE}")

if __name__ == "__main__":
    check_pages()
```

---

## Демонстрация работы (Результаты)

Для проверки был создан файл `link.txt`:
```text
https://example.com
https://httpbin.org/uuid
```

**Первый запуск** (`python check_changes.py`):
В `report.txt` записано:
```text
[NEW] https://example.com - первый обход
[NEW] https://httpbin.org/uuid - первый обход
```

**Второй запуск** (сразу же):
В `report.txt` записано:
```text
[OK] https://example.com - без изменений
[CHANGED] https://httpbin.org/uuid - контент изменился!
```
*(Сайт `httpbin.org/uuid` генерирует новый UUID при каждом запросе, поэтому его хеш меняется, а `example.com` — статичен).*

---

## FYP

1. **Почему используется хеширование, а не прямое сравнение текста?**
   Хеширование позволяет хранить компактную «подпись» страницы (64 символа для SHA-256) вместо того, чтобы сохранять мегабайты HTML-кода. Сравнивать хеши быстрее и эффективнее.
2. **Почему берется `response.content`, а не `response.text`?**
   `content` возвращает байты. Если сайт использует нестандартную кодировку (например, Windows-1251), `text` может декодироваться с ошибками, и хеш будет разным даже при одинаковом содержимом. Байты всегда одинаковы.
3. **Зачем добавлен `time.sleep(1)`?**
   Это хорошая практика (rate limiting). Скрипт делает паузу между запросами, чтобы не создавать нагрузку на сервер и не получить блокировку по IP.
4. **Что произойдет, если сайт временно недоступен?**
   В блоке `except` скрипт запишет `[ERROR]` в отчет, но при этом сохранит старый хеш из `old_hashes` в новый файл. Это нужно для того, чтобы при следующем успешном запуске скрипт не считал страницу «новой» и правильно определил изменения.
5. **Как автоматизировать этот скрипт в DevOps?**
   Скрипт можно запускать по расписанию с помощью планировщика задач (Cron в Linux или Task Scheduler в Windows), а уведомления об изменениях отправлять в Telegram (как в задании 2.1) или Slack.

## Выводы
В ходе работы был разработан скрипт для мониторинга изменений веб-страниц. Были изучены принципы хеширования контента, работа с JSON для сохранения состояния и обработка сетевых ошибок. Подобный подход широко используется в DevOps для отслеживания изменений в конфигурациях, документации или для триггера CI/CD пайплайнов.
