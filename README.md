# p03-cart-pole

Atividade de Reinforcement Learning aplicada ao ambiente CartPole com implementação tabular de **TD(0)** e **Q-Learning**.

O trabalho principal está no notebook [`cartpole.ipynb`](cartpole.ipynb). Nele, o ambiente CartPole foi implementado do zero, sem Gym ou bibliotecas prontas de RL, incluindo dinâmica física, função de recompensa, condições de término, visualização, discretização do espaço de estados e treinamento dos agentes. O notebook também documenta a modelagem do problema, justifica as escolhas de discretização e hiperparâmetros, compara TD(0) e Q-Learning com métricas e gráficos, e inclui um roteiro para o vídeo explicativo da entrega.

Resumo do que foi implementado:

- ambiente CartPole próprio, com estado contínuo `[x, x_dot, theta, theta_dot]` e ações discretas para esquerda/direita;
- discretização tabular do estado em bins físicos para permitir TD(0) e Q-Learning;
- TD(0) para predição de `V(s)` sob política aleatória fixa;
- Q-Learning para controle com política ε-greedy e avaliação gulosa;
- visualizações do ambiente, curvas de aprendizado, erro TD e comparação de desempenho;
- documentação em português alinhada aos critérios de avaliação da atividade.

## Pré-requisitos

- Python **3.11+** (definido em [`.python-version`](.python-version))
- [uv](https://docs.astral.sh/uv/) — gerenciador de pacotes e ambientes virtuais deste projeto

## Instalando o uv

Se ainda não tiver o uv instalado:

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Alternativa via pip
pip install uv
```

Verifique a instalação:

```bash
uv --version
```

## Configurando o projeto

Clone o repositório e entre na pasta do projeto:

```bash
cd p03_cart_pole
```

Crie o ambiente virtual e instale as dependências definidas em [`pyproject.toml`](pyproject.toml):

```bash
uv sync
```

O uv cria automaticamente um `.venv` na raiz do projeto e instala tudo que estiver listado em `dependencies`.

## Comandos do dia a dia

### Adicionar uma dependência

```bash
# Exemplo: adicionar numpy ao projeto
uv add numpy

# Exemplo: adicionar dependências de desenvolvimento (notebooks, etc.)
uv add --dev jupyter ipykernel matplotlib
```

Isso atualiza o `pyproject.toml` e o lockfile (`uv.lock`), e instala o pacote no `.venv`.

### Remover uma dependência

```bash
uv remove numpy
```

### Atualizar dependências

```bash
# Reinstalar tudo conforme o lockfile
uv sync

# Atualizar pacotes para versões mais recentes compatíveis
uv lock --upgrade
uv sync
```

### Ver pacotes instalados

```bash
uv pip list
```

## Trabalhando com o Jupyter Notebook

Após adicionar o Jupyter ao projeto:

```bash
uv add --dev jupyter ipykernel
```

Registre o kernel do ambiente virtual (executar uma vez):

```bash
uv run python -m ipykernel install --user --name p03-cart-pole --display-name "p03-cart-pole (uv)"
```

Inicie o notebook:

```bash
uv run jupyter notebook cartpole.ipynb
```

No VS Code / Cursor, selecione o interpretador Python em `.venv/bin/python` para usar o ambiente gerenciado pelo uv.

## Estrutura do projeto

```
p03_cart_pole/
├── cartpole.ipynb      # Notebook principal da entrega
├── pyproject.toml      # Metadados e dependências do projeto
├── .python-version     # Versão do Python (3.11)
└── .venv/              # Ambiente virtual (gerado pelo uv sync)
```

## Referência rápida

| Ação | Comando |
|------|---------|
| Instalar dependências | `uv sync` |
| Abrir notebook | `uv run jupyter notebook cartpole.ipynb` |
| Adicionar pacote | `uv add <pacote>` |
| Remover pacote | `uv remove <pacote>` |
| Abrir shell no venv | `uv shell` |
| Ver ajuda | `uv --help` |

Documentação completa do uv: [https://docs.astral.sh/uv/](https://docs.astral.sh/uv/)
