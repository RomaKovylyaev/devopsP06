# П06. Ansible Roles и Введение в CI (GitHub Actions)

## Описание работы
Практическая работа №6 (П07-1 и П07-2) по курсу DevOps:
1. Создана Ansible-роль `nginx_vhosts` для развёртывания веб-сервера **Nginx** с несколькими виртуальными хостами (`etis.com`, `fizfak.ru`, `mehmat.ru`), заданными через переменную `sites` в `playbook.yml`.
2. Для каждого сайта в цикле `loop` из Jinja2-шаблонов генерируются конфигурация `/etc/nginx/conf.d/site-{{ item }}.conf` (`site.conf.j2`) и индексная страница `/var/www/{{ item }}/index.html` (`index.html.j2`), при изменении конфигов вызывается handler `Restart nginx`.
3. Настроены CI-пайплайны **GitHub Actions**:
   * `.github/workflows/devops_course_pipeline.yml` — тестовый workflow (`uptime`, `pwd`, `whoami` на `ubuntu-latest`).
   * `.github/workflows/lint.yml` — проверка кода роли и плейбука линтером `ansible/ansible-lint@main` на `ubuntu-24.04`.
4. Плейбук и роль приведены к требованиям `ansible-lint` (profile `production`, `0 failures`, `0 warnings`) и проверены в GitHub Actions.

## Структура репозитория
* `README.md` — описание работы и отчёт со скриншотами.
* `inventory.ini` — инвентарь управляемого хоста (`192.168.56.16`).
* `playbook.yml` — основной playbook с параметром `sites` и подключением роли `nginx_vhosts`.
* `run_playbook.sh` — скрипт запуска плейбука с флагом `--diff`.
* `roles/nginx_vhosts/` — структура роли (`tasks/main.yml`, `handlers/main.yml`, `templates/site.conf.j2`, `templates/index.html.j2`).
* `.github/workflows/` — сценарии GitHub Actions (`devops_course_pipeline.yml`, `lint.yml`).
* `screenshots/` — скриншоты работы роли, `ansible-lint`, проверки vhosts и прохождения GitHub Actions.

---

## Ход выполнения работы и результаты

### 1. Проверка `ansible-lint` и развёртывание роли `nginx_vhosts`
Локальная проверка `ansible-lint` пройдена без ошибок (`0 failure(s), 0 warning(s)`), плейбук развернул виртуальные хосты на `192.168.56.16` и перезапустил Nginx:

![Проверка ansible-lint и выполнение роли](screenshots/01_ansible_lint_and_role.png)

---

### 2. Проверка виртуальных хостов через HTTP-заголовок `Host`
Выполнена проверка доступности всех трёх сайтов (`etis.com`, `fizfak.ru`, `mehmat.ru`) через `curl` с заголовком `Host`:

![Проверка виртуальных хостов](screenshots/02_vhosts_curl_check.png)

---

### 3. Прохождение CI-пайплайнов в GitHub Actions
После отправки кода в GitHub оба workflow (`Github Actions DevOps course` и `ansible-lint`) успешно выполнились на раннерах GitHub:

![Успешный прогон GitHub Actions](screenshots/03_github_actions_ci.png)
