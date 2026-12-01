# Dashboard de dados com pipeline em cloud

Projeto acadêmico de Cloud Computing para coletar e apresentar dados em um dashboard, com infraestrutura e deploy automatizados.

## Visão geral

A aplicação é construída em Python e usa PostgreSQL hospedado na Aiven. O repositório inclui uma imagem Docker e fluxos do GitHub Actions para validar o código, publicar a imagem no GitHub Container Registry e acionar o deploy no Render.

A infraestrutura do banco é provisionada com Terraform. O fluxo de infraestrutura executa `init`, `validate` e `plan`; na branch `main`, também aplica o plano.

## Tecnologias

- Python 3.12
- PostgreSQL e Aiven
- Terraform
- Docker e GitHub Container Registry
- GitHub Actions
- Render

## Fluxos de CI/CD

O workflow da aplicação roda em alterações na pasta `app/` ou no `Dockerfile`. Ele instala as dependências, executa lint e verifica a sintaxe Python. Em pushes para `main`, constrói e publica a imagem, dispara o deploy e consulta o endpoint de saúde `/healthz`.

O workflow de infraestrutura observa alterações em `terraform/` e também pode ser executado manualmente. Ele provisiona os recursos na Aiven com Terraform.

## Estrutura principal

- `app/`: código da aplicação e dependências
- `terraform/`: configuração da infraestrutura de dados
- `Dockerfile`: empacotamento da aplicação
- `ci-cd.yml`: validação, publicação da imagem e deploy
- `infra.yml`: provisionamento com Terraform

## Configuração

Os workflows dependem de secrets configurados no repositório. Os nomes esperados podem ser conferidos nos arquivos de workflow, incluindo credenciais da Aiven e URL do deploy hook do Render. Nunca coloque tokens ou credenciais nos arquivos versionados.

Para executar localmente, instale as dependências de `app/requirements.txt` e configure a variável de conexão com o PostgreSQL conforme o código da aplicação. Para validar a sintaxe:

```bash
python -m py_compile app/app.py app/bcb_client.py
```

## Observações

Este é um projeto acadêmico. Provisionar ou destruir infraestrutura pode gerar custos no provedor. Confira os recursos e os secrets configurados antes de executar os workflows de infraestrutura.

## Autoria

Projeto desenvolvido por Efraim Lucas Gomes dos Santos Moreira e equipe como trabalho acadêmico de Cloud Computing.
