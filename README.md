# Terraform GitHub Repository Management

Учебный IaC-проект на Terraform (ПР № 13) для декларативного управления ресурсами GitHub:
- публичным репозиторием `devops-terraform-lab` (`github_repository.lab`);
- правилом защиты ветки `main` (`github_branch_protection.main`: `enforce_admins = true`, `required_approving_review_count = 1`, `dismiss_stale_reviews = true`);
- приглашением коллаборатора (`github_repository_collaborator.reviewer`);
- webhook-уведомлениями о событиях `issues` и `pull_request` (`github_repository_webhook.events`, `active = false`).

## Примечание по версии провайдера

В шаблоне конфигурации используется `integrations/github` версии `6.7.5`, так как в релизе `6.7.2` присутствует ошибка схемы `github_actions_secret` (`InternalValidate: No Update defined, must set ForceNew on: ["destroy_on_drift"]`), исправленная разработчиками в последующих патчах `6.7.3`/`6.7.5`.

## Быстрый старт (новая инфраструктура)

1. Убедитесь, что имя `devops-terraform-lab` свободно в вашей учётной записи GitHub, а в настройках GitHub выбрана ветка по умолчанию `main`.
2. Ограничьте права на создаваемые файлы и скопируйте шаблон переменных:
   ```bash
   umask 077
   cp terraform.tfvars.example terraform.tfvars
   ```
3. Замените заглушки в `terraform.tfvars` на реальные значения (`github_owner`, `collaborator_login`, `webhook_url`). Не добавляйте `terraform.tfvars` и `*.tfstate` в Git.
4. Создайте Personal Access Token (classic) с правами `public_repo` и `read:org` (требуется для чтения GraphQL-полей правила защиты ветки) и передайте его через переменную окружения:
   ```bash
   read -r -s -p 'GitHub token: ' GITHUB_TOKEN
   printf '\n'
   export GITHUB_TOKEN
   ```
5. Инициализируйте проект, проверьте план и примените его:
   ```bash
   terraform init
   terraform fmt
   terraform validate
   terraform plan -out=lab.tfplan
   terraform apply lab.tfplan
   ```

> **Важно:** клонирование Git-репозитория не восстанавливает состояние (`terraform.tfstate`). Для управления уже существующей инфраструктурой требуется исходный локальный файл состояния либо ручной импорт ресурсов командой `terraform import` (например, `terraform import github_repository.lab devops-terraform-lab`).
