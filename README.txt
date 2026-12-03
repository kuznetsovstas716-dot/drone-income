Drone Income - проект Electron с автообновлением через GitHub Releases.
Репозиторий: github.com/kuznetsovstas716-dot/drone-income

ПЕРВЫЙ ЗАПУСК
1. Загрузи в репозиторий файлы: index.html, main.js, package.json.
2. Создай файл .github/workflows/build.yml (Add file -> Create new file) с содержимым из этого проекта.
3. Releases -> Create a new release -> тег v1.0.0 -> Publish release.
4. Через 3-5 минут в релизе появится установщик DroneIncome Setup 1.0.0.exe.

ОБНОВЛЕНИЕ
1. Замени index.html в репозитории (откройте файл -> карандаш -> вставь/загрузи новый).
2. Создай релиз с новым тегом: v1.0.1, v1.0.2 и т.д.
3. Игра у игроков сама скачает обновление и предложит перезапуск.

Сборка на ПК вручную: npm install, затем npm run dist (результат в папке dist).
