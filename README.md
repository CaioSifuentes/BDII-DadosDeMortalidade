# Banco de Dados II

Este projeto gera um banco de dados SQLite a partir dos arquivos da pasta `data/` e do notebook `main.ipynb`.

## O que o projeto faz

Ao executar o notebook, ele:

- lê os arquivos CSV e ODS da pasta `data/`
- trata e normaliza os dados com `pandas`
- cria o banco SQLite em `db/sqlsim.db`
- cria e popula as tabelas:
  - `Municipio`
  - `Ocupacao`
  - `Causa`
  - `Falecido`
  - `Atestado_Obito`
  - `Obito_Neonatal`
  - `Causa_Obito`

## Pré-requisitos

- Python 3 instalado
- VS Code instalado
- Extensões do VS Code:
  - Python
  - Jupyter
  - SQLite, para abrir o arquivo do banco `.db`

## Baixar os dados de 2024

1. Acesse: https://dados.gov.br/dados/conjuntos-dados/sim-1979-2019
2. Faça o download do arquivo correspondente aos dados de 2024 (quando disponível) e salve-o na pasta `data/` com o nome `data_2024.csv`.
3. Certifique-se de que o arquivo esteja no formato CSV e use `;` como separador, conforme esperado pelo notebook.

## Como preparar o ambiente

1. Abra a pasta do projeto no VS Code.
2. Crie e ative um ambiente virtual, se ainda não existir.
3. Instale as dependências do projeto:

```bash
pip install -r requirements.txt
```

Se o VS Code não reconhecer as bibliotecas do notebook, confirme que o kernel selecionado é o do ambiente virtual do projeto.

## Como criar o banco de dados

1. Abra o arquivo `main.ipynb` no VS Code.
2. Selecione o kernel Python correto.
3. Execute todas as células do notebook, de cima para baixo.
4. Ao final, o arquivo `db/sqlsim.db` será criado com as tabelas e os dados.

Se quiser recriar o banco do zero, apague o arquivo `db/sqlsim.db` e rode o notebook novamente.

## Como conectar pelo VS Code

Como o projeto usa SQLite, não é necessário subir servidor nem configurar host, porta, usuário ou senha.

### Usando a extensão SQLite

1. Instale a extensão SQLite no VS Code.
2. Abra a paleta de comandos com `Ctrl+Shift+P`.
3. Procure por `SQLite: Open Database`.
4. Selecione o arquivo `db/sqlsim.db`.
5. O banco ficará disponível para consulta dentro do VS Code.

### Exemplo de consulta

```sql
SELECT *
FROM Falecido
LIMIT 10;
```

## Estrutura do projeto

```text
main.ipynb
requirements.txt
data/
db/
README.md
```
