КАК СДЕЛАТЬ APK БЕЗ РЕКЛАМЫ И КРУЖКА ЗАГРУЗКИ

Кружок, который затемняет игру, рисует генератор AppsGeyser, а не игра (мы проверили это тестовой страницей).
Поэтому игру нужно выложить в интернет и собрать APK другим способом.

ШАГ 1. Выложить файлы в интернет (бесплатно, можно с телефона)
Вариант А - GitHub Pages:
  1. Зайди на github.com, зарегистрируйся, нажми "New repository", назови его bermuda, поставь Public, создай.
  2. Нажми "Add file" > "Upload files", загрузи ВСЕ файлы из этой папки (index.html, manifest.json, sw.js, три png), нажми "Commit changes".
  3. Открой Settings > Pages > Branch: main, папка /(root) > Save.
  4. Через 1-2 минуты появится адрес вида https://ТВОЙ_НИК.github.io/bermuda/
  Игра будет работать и из подпапки, адреса в манифесте относительные.
Вариант Б - Firebase Hosting (нужен компьютер): установи Node.js, затем в этой папке выполни
  npm i -g firebase-tools, firebase login, firebase init hosting (папка ".", не перезаписывать index.html), firebase deploy.
  Адрес будет https://gygaeroe.web.app

ШАГ 2. Собрать APK
  1. Открой pwabuilder.com, вставь адрес игры, нажми Start.
  2. Нажми "Package for stores" > Android > следуй подсказкам и скачай APK.
  3. Установи APK. Рекламы и кружка AppsGeyser не будет.

ШАГ 3. Если не работает вход
  Firebase > Authentication > Settings > Authorized domains > добавь адрес, где лежит игра.

ПРОЩЕ ВСЕГО БЕЗ APK: открой адрес игры в Chrome на телефоне, меню (три точки) > "Установить приложение" или "Добавить на главный экран". Появится иконка, игра откроется на весь экран без рекламы.
