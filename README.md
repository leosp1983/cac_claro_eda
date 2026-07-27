# cac_claro_eda

## Objetivo

Configura (CAC — configuration as code) o Event-Driven Ansible (EDA) do Ansible Automation Platform para o projeto "Claro": credenciais, projeto Git, token de integração e ativação de rulebooks.

## Como funciona

O playbook (`eda.yml`) roda em `homelab10.example.local` e executa a role `config_eda`, que hoje só chama `projeto_backup_credentials.yml` (as demais etapas estão comentadas em `roles/config_eda/tasks/main.yml`):

- `projeto_backup_credentials.yml`: cria credenciais no EDA (Source Control, Container Registry ou Red Hat Ansible Automation Platform, conforme `type_name`).
- `projeto_backup_integration.yml` (comentado): gera um token de acesso via `ansible.controller.token` e cria um token de usuário no EDA para integração com o AAP.
- `projeto_backup_project.yml` (comentado): cria e sincroniza um projeto Git no EDA.
- `projeto_backup_rulebook_activation.yml` (comentado): cria as ativações de rulebook a partir de `project_rulebook_activation`.

## Requisitos

- Acesso ao EDA/Controller do Ansible Automation Platform.
- Coleções `ansible.eda`, `ansible.controller` e `infra.eda_configuration`.

## Uso

```bash
ansible-playbook eda.yml \
  -e url_eda=https://... -e user_eda=admin -e password_eda=... -e type_name="Source Control" \
  -e name_all=nome -e description_all=descricao -e username_all=usuario -e password_all=senha -e organization_all=organizacao
```

## Variáveis

- `url_eda` / `user_eda` / `password_eda`: acesso ao EDA usado na criação de credenciais.
- `type_name`: tipo de credencial a criar (`Source Control`, `Container Registry` ou `Red Hat Ansible Automation Platform`).
- `name_all`, `description_all`, `username_all`, `password_all`, `host_all`, `organization_all`: dados da credencial.
- `eda_host` / `eda_username` / `eda_password`, `controller_host`/`controller_username`/`controller_password`: usados pelas etapas de integração/projeto/rulebook (hoje comentadas).

## Segurança

Um bloco de código morto (comentado) continha um hostname real de ambiente pessoal ("homelab") e uma senha real de administrador do Controller — removido, em vez de apenas genericizado, por já estar inativo. O mesmo padrão de senha real também aparecia comentado no `ansible.cfg`, removido pelo mesmo motivo. O hostname de execução (`homelab10.lcs.local`) foi substituído por um valor genérico. As demais tasks já eram totalmente parametrizadas via variáveis, sem segredos hardcoded.
