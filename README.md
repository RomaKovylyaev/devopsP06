# П06. Ansible Roles и введение в CI (GitHub Actions)

Практическая работа №6 (П07-1 и П07-2) по курсу DevOps: вынесение конфигурации виртуальных хостов Nginx в переиспользуемую Ansible-роль (`nginx_vhosts`), параметризация через переменные и Jinja2-шаблоны, а также настройка CI-проверок в GitHub Actions.

## Часть 1 (П07-1). Ansible-роль `nginx_vhosts`

### Структура роли и плейбук
Роль размещена в каталоге `roles/nginx_vhosts/` и разделена на задачи (`tasks/main.yml`), обработчик перезапуска сервиса (`handlers/main.yml`) и шаблоны (`templates/site.conf.j2`, `templates/index.html.j2`). Целевой хост `192.168.56.16` описан в [inventory.ini](inventory.ini), а список виртуальных сайтов задан в [playbook.yml](playbook.yml) в секции `vars.sites` (`etis.com`, `fizfak.ru`, `mehmat.ru`).

![Структура роли и содержимое playbook.yml](screenshots/01_role_tree_and_playbook.png)

Внутри роли [tasks/main.yml](roles/nginx_vhosts/tasks/main.yml) устанавливает Nginx, в цикле `loop: "{{ sites }}"` формирует конфиги `/etc/nginx/conf.d/site-{{ item }}.conf` (с `notify: Restart nginx`), создаёт каталоги `/var/www/{{ item }}/` и раскладывает `index.html`:

![Задачи, handler и шаблоны роли nginx_vhosts](screenshots/02_role_tasks_and_templates.png)

### Проверка `ansible-lint`, запуск плейбука и идемпотентность
Перед применением плейбука выполнена локальная проверка линтером `ansible-lint` (профиль `production`, `0 failures`, `0 warnings`):

![Проверка ansible-lint на ВМ](screenshots/03_ansible_lint_local.png)

Первый запуск скрипта `./run_playbook.sh` (`ansible-playbook ./playbook.yml -i ./inventory.ini --diff`) показал дифф для созданных конфигов и индексных страниц всех трёх сайтов и вызвал handler `Restart nginx` (`ok=5 changed=4`):

![Выполнение плейбука с флагом --diff](screenshots/04_run_playbook_diff.png)

Повторный запуск подтвердил идемпотентность (`changed=0`, сервис не перезапускался лишний раз), а на VM2 (`192.168.56.16`) присутствуют все три файла конфигурации в `/etc/nginx/conf.d/` и каталоги в `/var/www/`:

![Проверка идемпотентности и файлов на VM2](screenshots/05_idempotency_and_vm2_files.png)

### Проверка виртуальных хостов через `curl` и `/etc/hosts`
Проверена отдача каждого виртуального хоста как с явным заголовком `Host`, так и по доменному имени после добавления `192.168.56.16 etis.com fizfak.ru mehmat.ru` в `/etc/hosts` на VM1:

```bash
curl -s http://192.168.56.16 -H 'Host: fizfak.ru'
curl -s http://192.168.56.16 -H 'Host: mehmat.ru'
curl -s http://192.168.56.16 -H 'Host: etis.com'
curl -s http://fizfak.ru && curl -s http://mehmat.ru && curl -s http://etis.com
```

![Проверка виртуальных хостов через Host и /etc/hosts](screenshots/06_vhosts_curl_and_hosts.png)

---

## Часть 2 (П07-2). CI-пайплайны в GitHub Actions

В каталоге `.github/workflows/` настроены два workflow:
- [devops_course_pipeline.yml](.github/workflows/devops_course_pipeline.yml) (`Github Actions DevOps course`) — тестовый сценарий на `ubuntu-latest`, выводящий `uptime`, `pwd`, `whoami` на раннере GitHub.
- [lint.yml](.github/workflows/lint.yml) (`ansible-lint`) — проверка роли и плейбука с помощью `ansible/ansible-lint@main` на `ubuntu-24.04`.

Оба workflow автоматически запускаются при `push` и успешно завершаются:

![Список выполненных workflow в GitHub Actions](screenshots/07_github_actions_overview.png)

Лог выполнения тестового сценария `DevOps-Course-first-job` на раннере GitHub:

![Логи работы GitHub Actions runner](screenshots/08_github_actions_runner_log.png)

Результат прохождения джобы `Ansible Lint`:

![Успешная проверка ansible-lint в GitHub Actions](screenshots/09_github_actions_lint_passed.png)
