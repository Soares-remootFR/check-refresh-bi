# 🔎 Check Refresh BI

> Checagem diária de atualização dos modelos do Power BI, em um clique.

O **Check Refresh BI** é um notebook Python que verifica, em poucos segundos, se os modelos semânticos de **todos os workspaces de cliente** do Power BI Service foram atualizados **hoje**. Ele substitui a conferência manual, que era feita abrindo workspace por workspace.

![Python](https://img.shields.io/badge/Python-3.14-blue) ![Power BI](https://img.shields.io/badge/Power%20BI-REST%20API-F2C811) ![Jupyter](https://img.shields.io/badge/Jupyter-VS%20Code-orange)

---

## 📌 A necessidade

Trabalho com BI para diversos clientes. Cada cliente tem um **workspace próprio** no Power BI Service, identificado pelo código de cadastro dele no sistema (ex.: `123 - Cliente X`). Cada workspace tem um ou mais modelos semânticos com atualização agendada.

Todo dia útil, de segunda a sexta, eu precisava garantir que os dados de **todos** os clientes tinham sido atualizados. O processo era manual:

1. Abrir o Power BI Service.
2. Entrar em um workspace.
3. Olhar a coluna **"Atualizado"** do modelo semântico e conferir se a data era de hoje.
4. Voltar e repetir para o próximo cliente, **dezenas de vezes**.

### Por que não bastava o alerta de falha do Power BI?

O Power BI avisa quando uma atualização **falha**. Só que já aconteceu de o modelo **simplesmente não atualizar**, sem disparar erro nenhum. Esse caso só aparecia na conferência manual, então a checagem precisava olhar **a data da última atualização de cada modelo**, e não apenas os alertas de erro.

---

## 💡 Como a solução foi pensada

Avaliei três caminhos:

| Opção | Como funciona | Decisão |
|---|---|---|
| **1. API REST do Power BI** | Consulta direto os metadados de atualização, sem abrir tela | ✅ **Escolhida**: rápida, estável e não depende do layout |
| 2. Robô de navegador (Selenium/Playwright) | Simula os cliques e "lê" a tela | ❌ Frágil: quebra com mudança de layout, MFA ou lentidão |
| 3. Alerta nativo de falha | E-mail quando a atualização falha | ❌ Não pega o modelo que **não tentou** atualizar |

Princípios que guiaram o desenvolvimento:

- **Superficial e somente leitura:** o script lê só nome do workspace, nome do modelo e data/status da última atualização. Ele não abre relatório, não lê dados de cliente e não altera nada.
- **Sem manutenção de lista:** o filtro é por **padrão de nome** (começa com número + ` - `), então **todo cliente novo entra automaticamente** na checagem.
- **Só o que importa na tela:** os modelos OK entram apenas na contagem, e a tabela mostra somente o que precisa de atenção.
- **Construído em passos curtos:** login → listar workspaces → checar datas → unificar em uma célula → gráfico. Cada etapa foi validada antes da próxima (inclusive comparando a lista da API com a lista real de clientes).

---

## ⚙️ Como funciona (passo a passo)

```
Login (conta admin) ──► Lista workspaces + modelos (API de admin, 1 chamada)
                    ──► Filtra workspaces de cliente (regex + exclusões)
                    ──► Última atualização de cada modelo (8 consultas em paralelo)
                    ──► Compara com a data de hoje (horário de Brasília)
                    ──► Resumo + tabela de pendências + gráfico
```

### 1. Login
Usa `InteractiveBrowserCredential` (`azure-identity`): abre uma aba no navegador para escolher a conta Microsoft. **Não precisa registrar app no Azure nem guardar senha no código.**

### 2. Listar workspaces de cliente
- Com conta **administradora do Power BI**, uma única chamada (`GET /admin/groups?$expand=datasets`) traz todos os workspaces ativos do tenant já com os modelos.
- Se a conta não for admin, o script cai automaticamente no **plano B**: lista só os workspaces em que o usuário é membro.
- Filtro: o nome precisa começar com `número - ` e o código não pode estar em `EXCLUIR` (workspaces internos).

### 3. Checar a última atualização
Para cada modelo atualizável: `GET /groups/{id}/datasets/{id}/refreshes?$top=1`. As consultas rodam **em paralelo (8 por vez)**.

### 4. Classificar

| Situação | Regra |
|---|---|
| ✅ OK | Última atualização concluída **hoje** |
| ❌ não atualizou hoje | Última atualização é de dias anteriores |
| ❌ nunca atualizou | Modelo sem nenhum histórico de atualização |
| ⚠️ falhou | Última tentativa terminou com erro |
| 🔄 atualizando agora | Atualização em andamento no momento da checagem |
| ➖ sem modelo | Workspace criado, mas ainda sem modelo atualizável |
| ❔ sem acesso | A API recusou a consulta daquele modelo |

### 5. Exibir
- Linha de resumo: `Hoje: dd/mm/aaaa | ✅ X OK | 🔎 Y pra olhar`
- Tabela **somente com as pendências**
- Gráfico de barras com a contagem por situação

---

## 📊 Resultado

Primeira execução real (nomes de clientes substituídos por fictícios):

![Exemplo de saída do notebook](img/exemplo_saida.png)

As pendências eram casos conhecidos: um modelo de backup que não é para atualizar e um workspace de cliente recém-criado, ainda sem BI. **A checagem bateu com a conferência manual.**

### Ganho de tempo

| | Antes (manual) | Depois (notebook) |
|---|---|---|
| Workspaces verificados | Um por um | Todos de uma vez |
| Modelos verificados | Só o que dava pra olhar na tela | Todos |
| Navegações por dia | Entrar e voltar de cada workspace | **1** (Run All) + login |
| Tempo por workspace* | ~30 s | Poucos segundos para todos juntos |
| Cliente novo | Precisa lembrar de incluir na rotina | **Entra sozinho** |

\* *Estimativa de ~30 s por workspace na conferência manual (abrir, esperar carregar, conferir, voltar). Ajuste conforme a sua realidade.*

Na prática, a tarefa que levava **dezenas de minutos por dia** passou a levar cerca de **1 minuto**, e a rotina deixa de depender de atenção visual em dezenas de telas, onde é fácil deixar passar uma data.

---

## 🚀 Como usar

### Pré-requisitos
- Windows com **Python 3.10+** (desenvolvido no 3.14)
- **VS Code** com as extensões **Python** e **Jupyter**
- Conta Microsoft com acesso aos workspaces (de preferência **admin do Power BI**)

### Instalação
No terminal (no Windows, use `py` se `python` abrir a Microsoft Store):

```bash
py -m pip install azure-identity requests pandas matplotlib ipykernel
```

> Se o notebook acusar `No module named ...`, instale de dentro dele com `%pip install <pacote>`, porque assim o pacote vai para o Python do kernel.

### Configuração
No topo da célula do notebook:

```python
EXCLUIR = {"001", "208"}   # códigos de workspaces internos que não devem ser checados
```

E no login, informe o seu tenant:

```python
cred = InteractiveBrowserCredential(tenant_id="SEU_TENANT.onmicrosoft.com")
```

### Execução diária
1. Abra `checar_atualizacoes.ipynb` no VS Code.
2. Clique em **Run All**.
3. Escolha a conta na aba do navegador.
4. Leia o resumo. Se só houver ✅, está tudo certo.

---

## 🗂️ Estrutura

```
check-refresh-bi/
├── checar_atualizacoes.ipynb   # notebook com a célula única de checagem
├── img/
│   └── exemplo_saida.png       # print da saída (dados anonimizados)
└── README.md
```

---

## 🛣️ Próximos passos

- [ ] Lista de **exceções conhecidas** (ex.: modelos de backup), para que apareçam como "ignorado" e não como pendência
- [ ] Execução **agendada sem login** via *service principal* no Azure, com aviso apenas quando houver ❌
- [ ] Envio do resumo por e-mail ou Teams

---

## 🔒 Segurança

- Nenhuma senha ou token fica salvo no código. O login é interativo a cada execução.
- O acesso é **somente leitura** a metadados de atualização.
- Antes de publicar, confira se o notebook não tem **saídas com nomes de clientes** (limpe com *Clear All Outputs*) e troque o tenant por um placeholder.
