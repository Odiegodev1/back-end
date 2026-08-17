# ✅ Sistema Web de Gestão de Tarefas

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge\&logo=python\&logoColor=white)
![Git](https://img.shields.io/badge/Git-Versionamento-F05032?style=for-the-badge\&logo=git\&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow?style=for-the-badge)
![License](https://img.shields.io/badge/Uso-Acad%C3%AAmico-blue?style=for-the-badge)

Projeto inicial desenvolvido para preparar uma **base reproduzível** para um Sistema Web de Gestão de Tarefas.

O objetivo desta etapa é configurar a estrutura inicial do projeto, utilizar um ambiente virtual Python, registrar as dependências utilizadas e configurar o controle de versão com Git.

---

## 🎯 Objetivo

Criar uma estrutura inicial de projeto que possa ser facilmente:

* executada;
* compreendida;
* compartilhada;
* versionada;
* reproduzida por outras pessoas desenvolvedoras.

Nesta etapa, o projeto ainda não possui o cadastro de tarefas. O foco é preparar corretamente a base de desenvolvimento.

---

## 🛠️ Tecnologias utilizadas

* 🐍 Python 3
* 📦 Pip
* 🌐 Requests
* 🔀 Git
* 💻 Ambiente Virtual Python (`venv`)

---

## 📋 Pré-requisitos

Antes de executar o projeto, é necessário possuir:

* Python 3 instalado;
* Git instalado;
* Terminal do sistema operacional;
* Editor de código ou IDE.

Para verificar se o Python está instalado:

```bash
python --version
```

Ou no Windows:

```bash
py --version
```

Para verificar o Git:

```bash
git --version
```

---

## 📥 Clonando ou acessando o projeto

Entre na pasta do projeto:

```bash
cd sistema-tarefas
```

---

## 🐍 Criando o ambiente virtual

Dentro da pasta do projeto, execute:

```bash
python -m venv .venv
```

Caso o comando `python` não esteja disponível no Windows, utilize:

```bash
py -m venv .venv
```

O ambiente virtual será criado dentro da pasta:

```text
.venv/
```

---

## ▶️ Ativando o ambiente virtual

### Windows — CMD

```cmd
.venv\Scripts\activate
```

### Windows — PowerShell

```powershell
.\.venv\Scripts\Activate.ps1
```

### Linux ou macOS

```bash
source .venv/bin/activate
```

Quando o ambiente virtual estiver ativo, o terminal deverá apresentar algo semelhante a:

```text
(.venv) C:\Users\Usuario\sistema-tarefas>
```

Para sair do ambiente virtual:

```bash
deactivate
```

---

## 📦 Instalando as dependências

Com o ambiente virtual ativo, instale as dependências registradas no projeto:

```bash
pip install -r requirements.txt
```

Durante a criação inicial deste projeto foi instalada a biblioteca:

```bash
pip install requests
```

Para atualizar o arquivo de dependências:

```bash
pip freeze > requirements.txt
```

O arquivo `requirements.txt` permite que outra pessoa instale as mesmas dependências utilizadas no projeto.

---

## 🚀 Executando o projeto

Com o ambiente virtual ativo, execute:

```bash
python main.py
```

No Windows também é possível utilizar:

```bash
py main.py
```

### Resultado esperado

```text
Sistema Web de Gestão de Tarefas
```

---

## 📂 Estrutura do projeto

```text
sistema-tarefas/
│
├── 📄 .gitignore
├── 📖 README.md
├── 🐍 main.py
├── 📦 requirements.txt
│
└── 📁 .venv/
```

> A pasta `.venv/` existe apenas localmente e não deve ser versionada pelo Git.

---

## 📄 Descrição dos arquivos

### `main.py`

Arquivo principal do projeto.

Atualmente é responsável por exibir a mensagem inicial:

```python
print("Sistema Web de Gestão de Tarefas")
```

---

### `requirements.txt`

Arquivo responsável por registrar as bibliotecas e versões utilizadas no projeto.

Isso permite reproduzir o ambiente utilizando:

```bash
pip install -r requirements.txt
```

---

### `.gitignore`

Define arquivos e diretórios que não devem ser enviados para o controle de versão.

Conteúdo utilizado:

```gitignore
.venv/
__pycache__/
*.pyc
```

Assim, o ambiente virtual e arquivos temporários do Python não são adicionados ao Git.

---

## 🔀 Controle de versão

O projeto utiliza **Git** para controle de versão.

Inicialize o repositório:

```bash
git init
```

Verifique os arquivos:

```bash
git status
```

Adicione os arquivos:

```bash
git add .
```

Crie o primeiro commit:

```bash
git commit -m "Cria estrutura inicial do projeto"
```

Verifique novamente:

```bash
git status
```

O resultado esperado após o commit é semelhante a:

```text
nothing to commit, working tree clean
```

---

## 🔎 Verificando arquivos versionados

Para confirmar quais arquivos foram adicionados ao Git:

```bash
git ls-files
```

Resultado esperado:

```text
.gitignore
README.md
main.py
requirements.txt
```

A pasta `.venv/` **não deve aparecer nessa lista**.

---

## 🔄 Fluxo de execução

```text
Criar projeto
      ↓
Criar main.py
      ↓
Criar ambiente virtual
      ↓
Ativar .venv
      ↓
Instalar requests
      ↓
Gerar requirements.txt
      ↓
Criar .gitignore
      ↓
Criar README.md
      ↓
Inicializar Git
      ↓
Criar primeiro commit
```

---

## ✅ Checklist

* [ ] Projeto criado na pasta correta
* [ ] Arquivo `main.py` criado
* [ ] Script executado com sucesso
* [ ] Ambiente virtual `.venv` criado
* [ ] Ambiente virtual ativado
* [ ] Biblioteca `requests` instalada
* [ ] `requirements.txt` gerado
* [ ] `.gitignore` configurado
* [ ] `README.md` documentado
* [ ] Repositório Git inicializado
* [ ] Primeiro commit realizado
* [ ] `.venv/` não está sendo versionada

---

## 📌 Status do projeto

> 🚧 **Em desenvolvimento**

A estrutura inicial do projeto está sendo preparada para futuramente receber as funcionalidades do Sistema Web de Gestão de Tarefas.

Entre as possíveis próximas funcionalidades estão:

* cadastro de tarefas;
* listagem de tarefas;
* edição de tarefas;
* exclusão de tarefas;
* definição de prioridade;
* controle de status;
* persistência dos dados;
* interface web.

---

## 🎓 Contexto

Projeto desenvolvido como atividade prática acadêmica com foco em:

* organização de projetos;
* ambientes virtuais;
* gerenciamento de dependências;
* documentação;
* Git;
* reprodutibilidade de software.

---

<p align="center">
  Desenvolvido para fins acadêmicos 📚
</p>

<p align="center">
  🐍 Python • 🔀 Git • 📦 Ambiente Virtual
</p>
