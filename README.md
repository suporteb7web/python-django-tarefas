# b7-tarefas

Aplicação Django simples para manter uma lista de tarefas com visual inspirado no terminal. É possível cadastrar novas tarefas, marcar como concluídas, excluí-las e acompanhar o progresso em tempo real.

## Tecnologias
- Python 3.11+
- Django 5.2.4
- SQLite (banco de dados padrão)

## Pré-requisitos
- Python instalado na máquina
- `pip` disponível no PATH
- (Opcional) `virtualenv` para isolar as dependências

## Como executar localmente
1. Clone o repositório e entre na pasta do projeto.
2. Crie um ambiente virtual (opcional, mas recomendado):
   ```bash
   python -m venv venv
   ```
3. Ative o ambiente virtual:
   - macOS / Linux: `source venv/bin/activate`
   - Windows (PowerShell): `venv\\Scripts\\Activate.ps1`
4. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
5. Aplique as migrações do banco:
   ```bash
   python manage.py migrate
   ```
6. Rode o servidor de desenvolvimento:
   ```bash
   python manage.py runserver
   ```
7. Acesse http://127.0.0.1:8000/ no navegador.

## Estrutura do projeto
```text
core/          # Configurações do projeto Django
manage.py      # Script de utilidades do Django
tarefas/       # App com modelos, views, templates e arquivos estáticos
  static/
  templates/
venv/          # Ambiente virtual (mantido fora do controle de versão)
requirements.txt
```

## Dependências
As principais bibliotecas utilizadas estão listadas em `requirements.txt`:
```text
asgiref==3.9.1
Django==5.2.4
sqlparse==0.5.3
```

## Funcionalidades
- Cadastro rápido de tarefas a partir da página inicial.
- Marcação/desmarcação de tarefas concluídas com atualização da barra de progresso.
- Exclusão de tarefas individuais.
- Indicador com total, concluídas e restantes.

## Comandos úteis
- Executar testes: `python manage.py test`
- Criar superusuário (acesso ao /admin): `python manage.py createsuperuser`