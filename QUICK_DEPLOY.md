# ⚡ Быстрый деплой на GitHub Pages

## 🎯 Что нужно сделать (5 минут)

### 1. Создать репозиторий на GitHub
- Зайти на [github.com](https://github.com)
- Нажать **"New repository"**
- Название: `valeriya-nail-master`
- Выбрать **Public**
- **НЕ** ставить галочки на README/gitignore
- Нажать **"Create repository"**

### 2. Загрузить файлы
**Способ 1 - GitHub Desktop (проще):**
- Скачать [GitHub Desktop](https://desktop.github.com/)
- Клонировать репозиторий
- Скопировать все файлы из `D:\VALKYZMI` в папку репозитория
- Commit + Push

**Способ 2 - Командная строка:**
```bash
cd D:\VALKYZMI
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/ВАШ_USERNAME/valeriya-nail-master.git
git push -u origin main
```

### 3. Включить GitHub Pages
- В репозитории: **Settings** → **Pages**
- Source: **GitHub Actions**
- Сохранить

### 4. Готово! 🎉
Сайт будет доступен по адресу:
```
https://ВАШ_USERNAME.github.io/valeriya-nail-master
```

## ✅ Что уже исправлено
- ✅ Пути к изображениям (убраны `./`)
- ✅ GitHub Actions workflow создан
- ✅ Все файлы готовы к деплою

## 📖 Подробная инструкция
Смотрите файл `GITHUB_PAGES_DEPLOYMENT.md` для детального описания.
