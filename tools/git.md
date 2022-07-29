# Комманды для работы с git

## Начало работы с репозиторием

```console
$ git init # создать репозиторий в текущей папке

$ git init "repo_name" # создать новую папку с именем "repo_name" и создать в нем репозиторий

$ git init /path/to/repo/ # создать репозиторий в указанную директорию

$ git clone "/path/to/repo/" # скопировать локальный репозиторий в текущую директорию

$ git clone "https://repository_link" # скопировать удаленный репозиторий в текущую директорию
```

## Работа с ветками и коммитами
[> Полезная ссылка](https://ru.stackoverflow.com/questions/431520/%D0%9A%D0%B0%D0%BA-%D0%B2%D0%B5%D1%80%D0%BD%D1%83%D1%82%D1%8C%D1%81%D1%8F-%D0%BE%D1%82%D0%BA%D0%B0%D1%82%D0%B8%D1%82%D1%8C%D1%81%D1%8F-%D0%BA-%D0%B1%D0%BE%D0%BB%D0%B5%D0%B5-%D1%80%D0%B0%D0%BD%D0%BD%D0%B5%D0%BC%D1%83-%D0%BA%D0%BE%D0%BC%D0%BC%D0%B8%D1%82%D1%83)
```console
$ git branch #отображение существующих веток
$ git branch "branch_name" #создание новой ветки с именем "branch_name" (без кавычек)
$ git checkout "branch_name" # переключение на ветку с именем "branch_name"
$ git checkout 'commit_code' # временное переключение на коммит текущей ветки 
$ git checkout -b 'new_branch_name' 'commit_code' # переключиться на коммит и начать работу с него
```

```console
$ git reset --hard "commit-code"
$ git push --force
```

## Просмотр статистики репозитория
```console
$ git log # показывает историю коммитов текущей ветки 
$ git status # статус файлов в текущем репозитории
```