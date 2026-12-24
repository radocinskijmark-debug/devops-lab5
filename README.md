# DevOps lab 5 — CI с GitHub Actions

Учебный проект к практической работе № 5 (вариант выполнения в GitHub вместо GitLab).

## Что внутри

- `app.js` — простое HTTP-приложение;
- `math.js` — функция `sum`;
- `test.js` — тесты для `sum`;
- `package.json` — команды `npm test` и `npm run build`;
- `.github/workflows/ci.yml` — описание CI-конвейера.

## Быстрый старт

```bash
npm test
npm run build
find dist -maxdepth 1 -type f -print
```

## Отправка в GitHub

Создайте на GitHub пустой репозиторий `devops-lab5` (без README). Затем:

```bash
git init
git add .
git commit -m "Initial CI project"
git branch -M main
git remote add origin https://github.com/USERNAME/devops-lab5.git
git push -u origin main
```

После push откройте вкладку **Actions** — запустится workflow **CI Pipeline**.

## Проверка failed → passed

1. В `test.js` замените `assert.strictEqual(sum(2, 3), 5);` на `assert.strictEqual(sum(2, 3), 6);`.
2. Закоммитьте и отправьте: `git add test.js && git commit -m "Break test intentionally" && git push`.
3. Убедитесь, что `test_app` стал красным, а `build_app` — skipped.
4. Верните `5`, закоммитьте с сообщением `Fix test` и отправьте. Новый запуск должен быть зелёным.
