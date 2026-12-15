# AI Virtual Office

AI Virtual Office é uma aplicação local que simula um pequeno escritório de desenvolvimento com agentes especializados conectados à API do Google Gemini. O usuário fornece um PRD (Product Requirements Document) pela interface web e o sistema gera uma sequência de tarefas, solicita o trabalho dos agentes e registra os arquivos produzidos em `output/`.

A aplicação combina:

- um servidor FastAPI com API HTTP e WebSocket;
- uma interface HTML com visualização 3D feita em Three.js;
- um fluxo de agentes em Python estruturado com Pydantic e Structured Outputs;
- arquivos Markdown e código gerados automaticamente.

## Como a aplicação funciona

O fluxo principal começa em `POST /api/mulai`:

1. A interface envia o texto do PRD.
2. `pm_agent.py` pede ao Gemini que transforme o PRD em tarefas estruturadas.
3. O plano é salvo em `output/tugas.json` e o PRD recebido em `prd/current.md`.
4. `office.py` ordena as tarefas conforme suas dependências.
5. Os agentes produzem uma especificação de UI/UX ou arquivos de código.
6. Cada papel gera seu resultado em uma única chamada de execução, com até três tentativas para obter JSON válido nos agentes estruturados.
7. O QA analisa todo o conteúdo presente em `output/proyek/`.
8. Quando encontra problemas, pode solicitar até duas rodadas de correção ao agente Full-Stack Developer.
9. O sistema envia os status ao navegador por WebSocket e também imprime o progresso no terminal.

Somente um projeto pode ser executado por vez. A API retorna HTTP `409` enquanto `sedang_berjalan` estiver ativo.

### Papéis dos agentes

Os papéis disponíveis são definidos em `pm_agent.py` e `agents.py`:

| Papel | Responsabilidade implementada |
| --- | --- |
| Project Manager | Divide o PRD em tarefas com ID, título, descrição, prioridade, papel responsável e dependências. |
| UI/UX Designer | Produz uma especificação em Markdown com páginas, componentes, fluxo, paleta de cores e tipografia. Não gera código. |
| Backend Developer | Gera arquivos para `backend/` dentro de `output/proyek/`. Por instrução, usa Python com Flask e SQLite, salvo especificação contrária no PRD. |
| Web Developer | Gera arquivos para `frontend/` dentro de `output/proyek/`. Por instrução, usa HTML, CSS e JavaScript sem framework, salvo especificação contrária no PRD. |
| Mobile Developer | Gera arquivos para `mobile/` dentro de `output/proyek/`. Por instrução, usa Flutter, salvo especificação contrária no PRD. |
| QA Tester | Faz revisão textual do PRD e dos arquivos gerados. A implementação não executa compilação, testes ou comandos automatizados. |
| Full-Stack Developer | Recebe os problemas apontados pelo QA e reescreve integralmente somente os arquivos que precisa alterar. |

Os arquivos gerados são gravados em `output/proyek/`. Caminhos absolutos ou caminhos que tentam sair dessa pasta são recusados por `office.py`.

## Estrutura do projeto

```text
ai-office/
├── agents.py         # Papéis, instruções, schemas Pydantic e parsing de respostas
├── llm.py            # Cliente Google Gemini e configuração da chamada
├── office.py         # Dependências das tarefas, gravação de arquivos e fluxo de QA
├── pm_agent.py       # Decomposição do PRD em tarefas estruturadas
├── server.py         # Servidor FastAPI, API HTTP, WebSocket e arquivos estáticos
├── tes.py            # Script auxiliar separado para testar uma chamada simples ao Gemini
├── requirements.txt  # Dependências Python
├── .env.example      # Exemplo das variáveis de ambiente
├── prd/
│   ├── current.md    # Último PRD enviado pela interface
│   └── contoh_prd.md
├── output/
│   ├── tugas.json    # Plano gerado pelo Project Manager
│   ├── desain/       # Especificações Markdown do UI/UX Designer
│   └── proyek/       # Código e arquivos gerados pelos agentes
└── web/
    └── index.html    # Interface 3D, status em tempo real e visualização dos resultados
```

O endpoint `/api/contoh-prd` procura primeiro `prd/contoh_prd.md` e usa um PRD básico embutido no servidor caso o arquivo não exista.

## Pré-requisitos

- Python 3 com `venv`;
- uma chave válida da API do Google Gemini;
- acesso à internet para chamadas ao Gemini;
- acesso à internet no navegador para carregar Three.js, OrbitControls e a fonte Inter pelos CDNs usados em `web/index.html`.

## Instalação

Na raiz do repositório:

### Windows

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Se a Política de Execução do PowerShell impedir a ativação, use o prompt de comando:

```bat
venv\Scripts\activate.bat
pip install -r requirements.txt
```

### Linux ou macOS

```bash
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Configuração

Copie o arquivo de exemplo:

```powershell
Copy-Item .env.example .env
```

No Linux ou macOS:

```bash
cp .env.example .env
```

No `.env`:

```dotenv
GEMINI_API_KEY=sua_chave_aqui
GEMINI_MODEL=gemini-2.5-flash
```

`GEMINI_API_KEY` é obrigatório para o fluxo principal. `llm.py` cria o cliente Gemini com essa variável e não define um modelo alternativo interno.

`GEMINI_MODEL` é usado por `llm.py` para selecionar o modelo. Confira o nome disponível na sua conta ou projeto; o valor presente em `.env.example` é um exemplo.

`python-dotenv` carrega o `.env` no diretório de trabalho atual. Execute `python server.py` a partir da raiz do repositório para que `prd/`, `output/` e `web/` sejam encontrados corretamente.

## Configuração dos agentes

### Alterar o comportamento de um agente

As instruções de sistema dos agentes estão no dicionário `INSTRUKSI`, em `agents.py`:

- `UI/UX Designer`
- `Backend Developer`
- `Web Developer`
- `Mobile Developer`
- `Full-Stack Developer`
- `QA Tester`

Altere o texto correspondente para mudar o formato, a tecnologia ou as regras pedidas ao Gemini. Os schemas Pydantic usados pelas respostas estruturadas também estão em `agents.py`.

### Alterar o planejamento do Project Manager

O prompt e as regras do Project Manager estão em `INSTRUKSI_PM`, no arquivo `pm_agent.py`. O resultado é validado pelos modelos Pydantic `TugasItem` e `PMResponse`.

Cada tarefa gerada pelo PM contém:

- `id`;
- `judul`;
- `deskripsi`;
- `peran`;
- `bergantung_pada`;
- `prioridade`.

As tarefas podem usar os papéis `UI/UX Designer`, `Backend Developer`, `Web Developer`, `Mobile Developer` e `QA Tester`. `office.py` executa as dependências em ordem e exige que não existam ciclos ou dependências desconhecidas.

### Alterar o modelo ou a quantidade de tentativas

- Modelo Gemini: variável `GEMINI_MODEL`;
- tentativas de conexão do cliente: parâmetro `percobaan_maks` de `tanya_gemini`, com valor padrão cinco;
- tentativas de parsing JSON dos agentes: parâmetro `coba_maks` de `kerjakan`, com valor padrão três;
- rodadas máximas de correção: `MAKS_PERBAIKAN = 2` em `office.py`, permitindo duas correções após a revisão inicial.

Esses valores estão implementados no código e não possuem telas de configuração no painel.

## Executando

Inicie o servidor pela raiz do repositório:

```bash
python server.py
```

O servidor usa `uvicorn` em `0.0.0.0:8000`. Abra:

```text
http://localhost:8000
```

Também é possível iniciar diretamente pelo módulo Uvicorn:

```bash
uvicorn server:app --host 0.0.0.0 --port 8000
```

Como alternativa, `pm_agent.py` pode ser executado diretamente para testar somente o planejamento:

```bash
python pm_agent.py
```

Esse comando lê `prd/contoh_prd.md`, imprime o plano no terminal e grava `output/tugas.json`.

`office.py` também pode ser executado diretamente para continuar um plano já salvo:

```bash
python office.py
```

Nesse modo, o script lê `output/tugas.json` e `prd/contoh_prd.md`. Ele não inicia o servidor nem o frontend.

`tes.py` é um script experimental que envia uma pergunta simples ao Gemini. Não é necessário para iniciar a aplicação principal.

## Usando a interface

1. Abra `http://localhost:8000`.
2. Aguarde o indicador **Live** confirmar a conexão WebSocket.
3. Escreva o PRD na área **PRD PROJEK** ou clique em **Contoh PRD**.
4. Clique em **Mulai Proyek**.
5. Acompanhe o nome e o status de cada agente no escritório 3D, nos cartões laterais e no registro de atividade.
6. Use os botões **Visão Geral**, **Sala de Reuniões** e **Mesas de Desenvolvimento** para mudar a câmera.
7. Use o botão **Redefinir** ou a tecla `R` para restaurar a câmera.
8. Ao concluir, clique em **Arquivo** para consultar os arquivos gerados ou em **ZIP** para baixar `output/`.

Durante a execução, o botão de início fica desabilitado. O servidor bloqueia uma segunda execução simultânea.

### Controles da cena 3D

- clique esquerdo: girar;
- clique do meio ou roda: aproximar ou afastar;
- clique direito: deslocar a câmera;
- em telas sensíveis ao toque, os gestos correspondentes usam os controles de um e dois dedos.

## API disponível

| Método | Rota | Função |
| --- | --- | --- |
| `GET` | `/api/contoh-prd` | Retorna o conteúdo de `prd/contoh_prd.md` ou o PRD básico embutido em `server.py`. |
| `POST` | `/api/mulai` | Recebe `{ "prd": "texto do PRD" }`, salva o PRD e inicia o fluxo em segundo plano. |
| `GET` | `/api/output-files` | Lista os arquivos presentes em `output/`, incluindo caminho relativo e tamanho. |
| `GET` | `/api/file-content?path=CAMINHO` | Retorna o texto de um arquivo dentro de `output/`. |
| `GET` | `/api/download` | Compacta todo o diretório `output/` em `ai-office-output.zip`. |
| `WS` | `/ws` | Envia eventos JSON com `agent`, `status` e `pesan` ao navegador. |

Exemplo para iniciar pelo terminal:

```bash
curl -X POST http://localhost:8000/api/mulai \
  -H "Content-Type: application/json" \
  -d "{\"prd\":\"# PRD: Lista de tarefas\\n\\nPermitir criar, editar e remover tarefas em uma aplicação web.\"}"
```

O resultado inicial é:

```json
{"status":"started"}
```

## Arquivos de saída

- `prd/current.md`: último PRD enviado ao endpoint `/api/mulai`;
- `output/tugas.json`: plano completo criado pelo Project Manager;
- `output/desain/<id-da-tarefa>.md`: especificações produzidas pelo UI/UX Designer;
- `output/proyek/**/*`: arquivos de código ou outros arquivos enviados pelos agentes;
- `ai-office-output.zip`: arquivo ZIP criado sob demanda pelo endpoint de download.

O diretório `output/` é ignorado pelo Git, exceto `output/.gitkeep`. Ele pode ser apagado ou reconstruído sem alteração do código da aplicação.

## Respostas do Gemini

As chamadas são feitas por `google.genai`.

- O UI/UX Designer recebe uma chamada em texto e pode responder com Markdown.
- Project Manager, desenvolvedores, Full-Stack Developer e QA usam `response_schema` com modelos Pydantic.
- Quando o JSON não corresponde ao formato esperado, `agents.py` tenta limpar blocos de Markdown, extrair o objeto JSON, corrigir escapes inválidos e completar chaves ou aspas truncadas.
- Se o modelo não produzir JSON válido após as tentativas configuradas, o servidor registra o erro no status do sistema.

A aplicação não inclui autenticação, banco de dados próprio para projetos, fila persistente ou isolamento por usuário. Todos os clientes conectados ao mesmo servidor podem receber os eventos WebSocket emitidos pelo processo local.

## Testes e diagnóstico

Não há arquivos de testes automatizados ou script de teste incluído no projeto. Para fazer uma verificação básica:

1. Crie e ative o ambiente virtual.
2. Instale `requirements.txt`.
3. Configure `GEMINI_API_KEY` e `GEMINI_MODEL`.
4. Execute `python server.py`.
5. Abra `http://localhost:8000`.
6. Use o PRD de exemplo e confira se os eventos chegam pelo WebSocket.
7. Verifique `prd/current.md`, `output/tugas.json`, `output/desain/` e `output/proyek/`.

Problemas comuns:

- **O servidor não encontra o modelo:** confira o nome de `GEMINI_MODEL` e o acesso da chave à API.
- **Erro de chave ou autenticação:** confirme que `.env` está na raiz e que `GEMINI_API_KEY` está preenchida.
- **O indicador permanece desconectado:** verifique se o servidor está em execução e se não há bloqueio de WebSocket no proxy ou firewall.
- **Nenhum arquivo aparece em `output/`:** confirme que o projeto terminou e que o modelo respondeu com a estrutura esperada.
- **O botão permanece indisponível:** aguarde o evento final do agente `System`; em caso de falha de rede ou erro no servidor, o estado pode precisar ser confirmado pelo log do terminal.
- **Interface sem Three.js:** a aplicação depende de recursos CDN e precisa de conexão durante o carregamento.
