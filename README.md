# frontmaker — FastAPI no Inetz Lab

API mínima em FastAPI usada como laboratório de deploy contínuo: cada push na `main` publica a aplicação, via GitHub Actions e SSH, no servidor de laboratórios do Inetz Lab.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

> Contexto: exercício de laboratório (Lab 01) de 2026, feito para praticar a publicação automática de uma aplicação Python em um servidor com Docker. Projeto de estudo mantido como registro de aprendizado.

## Sobre

A aplicação em si é propositalmente simples — um endpoint `GET /` que responde um JSON de "Olá Mundo" — porque o foco do laboratório é o **pipeline de entrega**:

1. O push na branch `main` dispara o workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).
2. Por SSH, o workflow cria e ajusta as permissões da pasta do laboratório no servidor (`/var/inetpub/wwwroot/lab<N>`).
3. Os arquivos do repositório são copiados por SCP para essa pasta.
4. O serviço Docker Swarm do laboratório (`labs_python_lab<N>`) é reiniciado com `docker service update --force`, subindo a nova versão.

Host, usuário, porta e número do laboratório vêm de **variáveis** do repositório (`vars.*`) e a chave SSH de um **secret** (`secrets.SSH_KEY`); nenhuma credencial fica no código.

## Demonstração

Documentação interativa gerada automaticamente pelo FastAPI (`/docs`):

![Swagger UI](docs/screenshots/01-swagger-docs.png)

```bash
$ curl http://localhost:8000/
{"message":"Olá Mundo - Inetz Lab 01","aluno":"dudu"}
```

## Tecnologias

| Camada | Tecnologia |
|---|---|
| API | Python, FastAPI |
| Testes | pytest + `TestClient` do FastAPI |
| Tarefas | taskipy (`task run`, `task test`) |
| Entrega | GitHub Actions, `appleboy/ssh-action`, `appleboy/scp-action`, Docker Swarm |

## Estrutura do projeto

```text
frontmaker/
├── .github/workflows/deploy.yml   # Pipeline de deploy por SSH/SCP
├── fast_zero/
│   ├── __init__.py
│   └── app.py                     # Aplicação FastAPI
├── tests/test_app.py              # Teste do endpoint raiz
├── docs/screenshots/
└── pyproject.toml                 # Metadados, dependências e tarefas
```

## Como executar

### Pré-requisitos

Python 3.10 ou superior.

### Instalação

```bash
git clone https://github.com/EduardoLazaroo/frontmaker.git
cd frontmaker
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

### Rodando e testando

```bash
task run     # servidor de desenvolvimento em http://localhost:8000 (docs em /docs)
task test    # executa os testes com pytest
```

### Configurando o deploy (opcional)

Para usar o workflow em outro repositório, cadastre em *Settings → Secrets and variables → Actions*:

| Tipo | Nome | Descrição |
|---|---|---|
| Variable | `SSH_HOST` | Endereço do servidor |
| Variable | `SSH_USER` | Usuário SSH |
| Variable | `SSH_PORT` | Porta SSH |
| Variable | `ALUNO_NUM` | Número do laboratório (define pasta e serviço Docker) |
| Secret | `SSH_KEY` | Chave privada SSH |

## Autor

**Eduardo Lázaro** — [GitHub](https://github.com/EduardoLazaroo) · [LinkedIn](https://www.linkedin.com/in/eduardo-lazaro666/)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
