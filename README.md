# Подготовка рабочего места

## Node.js

Устанавливаем NVM for Windows и последнюю версию Node.js.

## VS Code

Устанавливаем из интернета.

## Git

Устанавливаем Git for Windows.
Производим первоначальную настройку.

```bash
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
git config --global pull.rebase true
```

## Подготавливаем репозиторий

### .vscode/settings.json

Теперь VS Code будет по умолчанию использовать LF и отступ в два пробела.

### package.json

Теперь директория считается приложением Node.js модульного типа.
Явно указан путь до главного файла и объявлен скрипт на запуск.

### src/main.js

Точка входа в приложение. Выводим лог в консоль и проверяем работоспособность.

## Дальнейшие шаги

Предлагаем слушателям курса самостоятельно изучить основы JavaScript,
Node.js и Git.
