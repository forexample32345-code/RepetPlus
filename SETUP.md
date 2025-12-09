# SETUP.md - Локальная подготовка

## 📥 Установка и подготовка файлов

### ШАГ 1️⃣: Скачайте все файлы

Скачайте эти 11 файлов:
```
1. 01-index.html
2. 02-styles.css
3. 03-main.js
4. 04-robots.txt
5. 05-sitemap.xml
6. 06-404.html
7. 07-README.md
8. 08-SETUP.md
9. 09-FTP-UPLOAD.md
10. 10-.htaccess
11. 11-REQUIREMENTS.md
```

### ШАГ 2️⃣: Создайте папку проекта

Создайте папку на вашем компьютере:
```
RepetPlus/
```

### ШАГ 3️⃣: Переименуйте файлы

Удалите цифры в начале каждого файла:

| Было | Стало |
|------|-------|
| 01-index.html | index.html |
| 02-styles.css | styles.css |
| 03-main.js | main.js |
| 04-robots.txt | robots.txt |
| 05-sitemap.xml | sitemap.xml |
| 06-404.html | 404.html |
| 07-README.md | README.md |
| 08-SETUP.md | SETUP.md |
| 09-FTP-UPLOAD.md | FTP-UPLOAD.md |
| 10-.htaccess | .htaccess |
| 11-REQUIREMENTS.md | REQUIREMENTS.md |

### ШАГ 4️⃣: Создайте подпапки

Создайте две подпапки в папке `RepetPlus/`:
```
RepetPlus/
├── css/
└── js/
```

### ШАГ 5️⃣: Разместите файлы

Расположите файлы в правильных местах:

**В корне папки `RepetPlus/`:**
- index.html
- services.html
- about.html
- contact.html
- analytics.html
- 404.html
- robots.txt
- sitemap.xml
- .htaccess
- README.md
- SETUP.md
- FTP-UPLOAD.md
- REQUIREMENTS.md

**В папке `css/`:**
- styles.css

**В папке `js/`:**
- main.js

### Финальная структура:

```
RepetPlus/
├── index.html
├── services.html
├── about.html
├── contact.html
├── analytics.html
├── 404.html
├── robots.txt
├── sitemap.xml
├── .htaccess
├── README.md
├── SETUP.md
├── FTP-UPLOAD.md
├── REQUIREMENTS.md
├── css/
│   └── styles.css
└── js/
    └── main.js
```

### ШАГ 6️⃣: Проверьте локально

1. Откройте файл `index.html` двойным кликом
2. Должна открыться главная страница в браузере
3. Проверьте:
   - ✅ Видна шапка с логотипом
   - ✅ Видно меню (5 ссылок)
   - ✅ Видно содержимое страницы
   - ✅ Счетчик пользователей видно и обновляется
   - ✅ Стили применяются (цвета, шрифты)

### ШАГ 7️⃣: Проверьте навигацию

Кликайте на ссылки в меню:
- ✅ Главная → index.html
- ✅ Услуги → services.html
- ✅ Обо мне → about.html
- ✅ Контакты → contact.html
- ✅ Аналитика → analytics.html

### ⚠️ Важно: Файл .htaccess

Файл `.htaccess` может быть скрыт (начинается с точки).

**Windows:**
- Не переименовывайте в панели, используйте командную строку:
  ```
  ren 10-.htaccess .htaccess
  ```

**Mac/Linux:**
- Файл `.htaccess` отображается нормально
- Просто переименуйте стандартным способом

### ✅ Чеклист локальной подготовки

- [ ] Папка `RepetPlus/` создана
- [ ] Все 11 файлов переименованы (без цифр в начале)
- [ ] Подпапки `css/` и `js/` созданы
- [ ] `styles.css` в папке `css/`
- [ ] `main.js` в папке `js/`
- [ ] Все 5 HTML файлов в корне
- [ ] `robots.txt`, `sitemap.xml`, `.htaccess` в корне
- [ ] Файл `.htaccess` имеет точку в начале (может быть скрыт)
- [ ] Откройте `index.html` в браузере
- [ ] Страница загружается без ошибок
- [ ] Меню навигации работает
- [ ] Счетчик пользователей обновляется каждые 5 сек
- [ ] Стили применяются

### 🚀 Дальше

После локальной проверки:
1. Прочитайте `FTP-UPLOAD.md` для загрузки на сервер
2. Загрузите на сервер используя FileZilla
3. Проверьте сайт по адресу https://RepetPlus.web-prj.ru

---

**Дата:** Декабрь 2025