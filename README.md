# Домашнее задание к занятию «GitLab» Расулов Рустам

## Задание 1

1. Локально развёрнут экземпляр GitLab CE в Docker-контейнере, настроен доступ по адресу `http://gitlab.localdomain:8080`.
2. Создана группа `netology` и проект `rustam-gitlab`.
3. Зарегистрирован и запущен `gitlab-runner` в режиме `docker` (с пробросом `/var/run/docker.sock` и добавлением хоста `gitlab.localdomain` в `extra_hosts`).

### Скриншот настроек раннера в проекте
![Настройки GitLab Runner](scr/GitLab%20.png)

---

## Задание 2

1. Изменён `origin` локального репозитория на новый проект в GitLab, исходный код отправлен в ветку `main`.
2. В корне репозитория создан файл `.gitlab-ci.yml` с этапами тестирования (`test`) и сборки Docker-образа (`build`).

### Код файла `.gitlab-ci.yml`
```yaml
stages:
  - test
  - build

test:
  stage: test
  image: golang:1.17
  script:
    - go test .

build:
  stage: build
  image: docker:latest
  script:
    - docker build .
```

### Скриншоты успешно выполненных сборок
![Успешный пайплайн Задание 2](scr/gitlab.png)
![Детали выполнения задач](scr/Задание%203.png)

---

## Задание 3*

Конфигурация CI изменена так, чтобы:
* этап сборки (`build`) запускался сразу, не дожидаясь завершения тестов (`needs: []`);
* этап тестирования (`test`) запускался только при изменении файлов с расширением `*.go` (`rules: - changes: ["**/*.go"]`).

### Итоговый код файла `.gitlab-ci.yml`
```yaml
stages:
  - test
  - build

test:
  stage: test
  image: golang:1.17
  script:
    - go test .
  rules:
    - changes:
        - "**/*.go"

build:
  stage: build
  image: docker:latest
  needs: []
  script:
    - docker build .
```

### Скриншоты работы пайплайна
![Независимый запуск build и test](img/task3_dependencies.png)
![Запуск только build при отсутствии изменений в .go](img/task3_changes.png)
