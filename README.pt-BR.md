# NCI Idade Dourada

[English](README.md) · **Português**

[![CI](https://github.com/piressktrr/nci-idosos/actions/workflows/django.yml/badge.svg?branch=main)](https://github.com/piressktrr/nci-idosos/actions/workflows/django.yml)
![Python 3.14](https://img.shields.io/badge/Python-3.14-39685a?logo=python&logoColor=white)
![Django 6.1](https://img.shields.io/badge/Django-6.1-39685a?logo=django&logoColor=white)
![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-39685a?logo=postgresql&logoColor=white)
![Render](https://img.shields.io/badge/deploy-Render-39685a?logo=render&logoColor=white)
[![Licença Apache 2.0](https://img.shields.io/badge/licen%C3%A7a-Apache%202.0-39685a)](LICENSE)

Sistema web para o **Núcleo de Convivência de Idosos (NCI) Idade Dourada de Pinheiros**, serviço em parceria com a
prefeitura de São Paulo. Hoje a equipe do NCI consolida à mão as listas de presença em papel para preencher, todo mês,
o **FMR**, o formulário mensal da prefeitura. O sistema guarda o cadastro e a frequência e calcula o FMR a partir
deles. Projeto Integrador acadêmico.

## O que faz

| Módulo | Para quê |
|---|---|
| **Participantes** | Cadastro, situação social e histórico de entradas, afastamentos e desligamentos |
| **Atividades** | Grade, aulas, inscrições, chamada digitada das listas assinadas, frequência e lista de espera |
| **FMR** | Formulário mensal da prefeitura, calculado a partir do cadastro e da frequência |
| **Colaboradores** | Contas da equipe com dois perfis, **Equipe** e **Administrador** |

Toda alteração fica numa auditoria imutável, com quem fez e quando. Os dados pessoais têm cuidados de LGPD: acesso
por perfil e exportação registrada na auditoria.

## Como foi feito

Antes da primeira linha de código houve engenharia de requisitos com o cliente. Fizemos duas entrevistas com o NCI,
estudamos o FMR e as listas de presença e fizemos dois protótipos: um visual, com as telas, e um
[protótipo de regras em Python](prototipos/conceito_console/). O protótipo visual foi discutido com o NCI na segunda
entrevista. Desse material saíram mais de 100 requisitos (RF, RNF e RN), cada um com status Confirmado ou Pendente.
As dúvidas voltaram ao NCI e as respostas atualizaram os requisitos durante o desenvolvimento.

![Linha do tempo: imersão no NCI, protótipos, segunda entrevista, requisitos, codificação, respostas do NCI, ambiente de teste e produção](docs/img/linha-do-tempo.svg)

No código, o fluxo é uma branch por requisito e um PR para a `develop`, com CI e revisão. Um requisito só é marcado
como pronto com um teste que o prove, e já são mais de 800 testes automatizados.

## Arquitetura

![Arquitetura: GitHub e CI, serviço web no Render com os módulos Django sobre o core, e PostgreSQL do Render](docs/img/arquitetura.svg)

- **Aplicação:** monólito Django com um app por módulo. Os módulos se ligam por contratos e configurações, não por
  chaves estrangeiras entre si, e o FMR só lê os outros módulos. A auditoria e os perfis ficam no `core`.
- **Entrega:** todo PR passa pelo GitHub Actions (lint, checagens, migrations e testes). O merge na `main` publica no
  Render: build com `collectstatic`, `migrate` na partida, `gunicorn` servindo o Django e `whitenoise` servindo os
  arquivos estáticos.
- **Ambientes:** o Render é só para teste, com dados fictícios. A produção com dados reais, em 2027, terá hospedagem
  combinada com o NCI.

## Rodar localmente (Windows / PowerShell)

Precisa de Python 3.14 e Docker. Só o banco roda no Docker; o Django roda pela `.venv`.

```powershell
Copy-Item .env.example .env        # troque os valores de exemplo
docker compose up -d               # PostgreSQL em 127.0.0.1:5433
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py createsuperuser
.\.venv\Scripts\python.exe manage.py runserver
```

Acesse <http://localhost:8000/entrar/>. Testes: `.\.venv\Scripts\python.exe manage.py test`, com o container no ar.

## Documentação

- [Requisitos](docs/requisitos/) e [progresso por requisito](docs/progresso/)
- [Contratos entre os módulos](docs/dependencias.md)
- [Fluxo de branches e PRs](docs/workflow_git.md)
- [Operação](docs/operacao/manutencao.md), [backup](docs/operacao/backup.md) e
  [ambiente de teste no Render](docs/operacao/deploy-teste.md)

## Licença

[Apache 2.0](LICENSE).
