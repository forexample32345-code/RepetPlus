# FTP-UPLOAD.md - Загрузка на сервер

## 🎯 НОВЫЕ ДАННЫЕ СЕРВЕРА

```
⚠️ ИСПОЛЬЗУЙТЕ НОВЫЕ ДАННЫЕ:

FTP Сервер:    ftp.web-prj.ru
Порт:          2021
Логин:         tutorpro_admin
Пароль:        Kt76904#
Сайт:          RepetPlus.web-prj.ru
```

## 📥 ШАГ 1: Скачайте FileZilla

Откройте браузер и перейдите на:
https://filezilla-project.org/download.php

Скачайте **FileZilla Client** (первая ссылка) и установите.

## 🔌 ШАГ 2: Подключитесь к серверу

### Способ 1 (Рекомендуется):

1. Откройте FileZilla
2. Нажмите: **File → Site Manager** (или Ctrl+P)
3. Нажмите: **New Site**
4. Переименуйте на: **RepetPlus**
5. Заполните поля справа:

```
Protocol: FTP
Host: ftp.web-prj.ru
Port: 2021
Logon Type: Normal
User: tutorpro_admin
Password: Kt76904#
```

6. Нажмите: **Connect**

### Способ 2 (Быстрое подключение):

В верхней строке (Host) напишите:
```
ftp://tutorpro_admin:Kt76904#@ftp.web-prj.ru:2021
```

Нажмите Enter.

## ✅ ШАГ 3: Проверьте подключение

- Слева видите вашу папку `RepetPlus`
- Справа видите папки сервера (пусто или с файлами)
- Внизу статус: "Connected" ✅

## 📁 ШАГ 4: Создайте папки на сервере

На сервере (справа) кликните правой кнопкой:

1. **Create directory → css**
2. **Create directory → js**

## 📤 ШАГ 5: Загрузите файлы

### Слева (Local site):
Откройте вашу папку `RepetPlus`

### Выделите все HTML файлы:
```
✅ index.html
✅ services.html
✅ about.html
✅ contact.html
✅ analytics.html
✅ robots.txt
✅ sitemap.xml
✅ 404.html
✅ .htaccess
```

Перетащите в правую часть (на сервер)

Дождитесь загрузки (зеленые галочки внизу).

### Загрузите styles.css:
1. Слева откройте: **css/**
2. Перетащите **styles.css** в папку **css/** на сервере

### Загрузите main.js:
1. Слева откройте: **js/**
2. Перетащите **main.js** в папку **js/** на сервере

## ✅ Финальная структура на сервере

```
RepetPlus.web-prj.ru/
├── index.html           ✅
├── services.html        ✅
├── about.html           ✅
├── contact.html         ✅
├── analytics.html       ✅
├── robots.txt           ✅
├── sitemap.xml          ✅
├── 404.html             ✅
├── .htaccess            ✅
├── css/
│   └── styles.css       ✅
└── js/
    └── main.js          ✅
```

## 🔍 Проверка загрузки

Смотрите внизу FileZilla:
- 🟢 **Зеленая галочка** = файл загружен
- 🔴 **Красный крестик** = ошибка (повторите)

## 🌐 Проверьте сайт в браузере

Откройте в браузере:

✅ https://RepetPlus.web-prj.ru (главная)
✅ https://RepetPlus.web-prj.ru/services.html (услуги)
✅ https://RepetPlus.web-prj.ru/about.html (обо мне)
✅ https://RepetPlus.web-prj.ru/contact.html (контакты)
✅ https://RepetPlus.web-prj.ru/analytics.html (аналитика)
✅ https://RepetPlus.web-prj.ru/robots.txt (robots)
✅ https://RepetPlus.web-prj.ru/sitemap.xml (sitemap)

Все должны открываться без ошибок!

## 🚨 Решение проблем

| Проблема | Решение |
|----------|---------|
| Подключение отказано | Проверьте порт 2021 и хост ftp.web-prj.ru |
| Permission denied | Нормально - продолжите загрузку |
| Файл не загружается | Закройте FileZilla и подключитесь заново |
| На сервере видны старые файлы | Загружайте новые поверх старых |
| Сайт не открывается | Проверьте все файлы загружены в правильные папки |

---

**Дата:** Декабрь 2025