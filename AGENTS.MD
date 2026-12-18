# AGENTS.md — EPUB Translate

Projeto para traduzir livros **EPUB e PDF** do inglês para o português brasileiro.

- **Backend:** FastAPI (Python) + SQLite
- **Frontend:** HTML/CSS/JavaScript estático
- **Parser/Reconstrução:** ebooklib + BeautifulSoup + PyMuPDF
- **Tradução:** Ollama (local), OpenAI ou Google Gemini
- **Validação:** epubcheck (opcional; incluso na imagem Docker)

O processamento é assíncrono e por lotes, com suporte a pausar, retomar e cancelar jobs. Cada etapa é persistida no banco SQLite (`backend/data/epub_translate.db`). O pipeline executa **um job por vez** para evitar saturar a GPU/RAM do Ollama.

---

## Idioma e comunicação

- Responda sempre em **português do Brasil (pt-BR)**.
- Use português do Brasil em explicações, comentários, mensagens e textos gerados.
- Não altere nomes de classes, métodos, variáveis, propriedades, comandos ou identificadores de código para português.
- Mantenha termos técnicos em inglês quando esse for o padrão da tecnologia.
- Código deve permanecer no idioma e padrão normalmente utilizado pela linguagem/framework.

---

## Regras globais de código

- Não modificar código que não esteja relacionado à tarefa.
- Respeitar a arquitetura existente.
- Reutilizar código existente quando possível.
- Evitar abstrações desnecessárias.
- Não alterar nomes de APIs, classes, métodos ou propriedades existentes sem necessidade.

---

## Modo de execução padrão (sem Docker)

O projeto deve ser executado **sem Docker** por padrão. Não usar `docker compose` para subir esta aplicação.

- **Backend** (rodar de dentro de `backend`):

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

- **Frontend** (rodar da raiz):

```powershell
.\backend\.venv\Scripts\python.exe -m http.server 5500 --directory frontend
```

- Acessar em http://localhost:5500 (API em http://localhost:8000, health check `/api/health`).
- Usar o Python do venv (`.venv\Scripts\python.exe`); o `python` do PATH abre a Microsoft Store.
- `backend/.env` define o provedor de tradução; o Ollama local precisa estar no ar em `http://localhost:11434` para traduzir.

---

## Windows 11 Terminal Compatibility

O ambiente de desenvolvimento é Windows 11 usando PowerShell. Sempre gerar comandos compatíveis com PowerShell.

- Nunca usar comandos Unix/Linux como `tail`, `head`, `grep`, `sed`, `awk` ou `cat` no PowerShell.
- Usar os equivalentes do PowerShell: `Select-Object -Last N` para `tail -N`, `Select-Object -First N` para `head -N`, `Select-String` para `grep`, e `Get-Content` para `cat`.
- Ao encadear comandos, usar sintaxe e operadores compatíveis com PowerShell.
- Antes de executar um comando, verificar se sua sintaxe e utilitários são compatíveis com o shell atual.
- Não assumir que Bash, utilitários Unix ou WSL estejam disponíveis, a menos que confirmado explicitamente.
- Ao usar comandos do Docker com pipelines do PowerShell, evitar flags interativas como `-it` quando interferirem na saída do pipeline.
- Se um comando falhar por incompatibilidade de shell, reescrevê-lo para o ambiente atual em vez de repetir o mesmo comando.

---

## Estrutura do projeto

```
epub-translate/
├── backend/
│   ├── app/                 # código FastAPI (api/, core/, db/, repositories/, schemas/, services/, utils/)
│   ├── uploads/             # EPUBs/PDFs enviados
│   ├── outputs/             # EPUBs traduzidos
│   ├── tmp/                 # arquivos temporários
│   ├── glossaries/          # glossários (.json)
│   ├── data/                # banco SQLite (epub_translate.db)
│   ├── .env / .env.example  # configuração do provedor de tradução
│   └── requirements.txt
├── frontend/                # index.html, app.js, styles.css
├── docker/nginx.conf
├── Dockerfile.backend
├── Dockerfile.frontend
├── docker-compose.yml
└── README.md
```

---

## Configuração mínima para traduzir

O arquivo de configuração é `backend/.env` (copie de `backend/.env.example`):

```powershell
Copy-Item backend\.env.example backend\.env
```

Só existem três caminhos possíveis de provedor. Escolha **um** deles.

### Opção 1 — Ollama local (gratuito, recomendado para uso pessoal)

```env
TRANSLATION_PROVIDER=ollama
TRANSLATION_MODEL=qwen2.5:14b-instruct
TRANSLATION_BASE_URL=http://localhost:11434
TRANSLATION_API_KEY=
```

Antes de traduzir, o modelo precisa existir no Ollama:

```powershell
ollama pull qwen2.5:14b-instruct
ollama serve
```

Alternativas mais leves (menos RAM/VRAM, tradução um pouco inferior):

```powershell
ollama pull qwen2.5:7b-instruct
ollama pull qwen2.5:3b-instruct
```

E ajuste `TRANSLATION_MODEL=qwen2.5:7b-instruct` (ou `qwen2.5:3b-instruct`).

### Opção 2 — OpenAI

```env
TRANSLATION_PROVIDER=openai
TRANSLATION_MODEL=gpt-4o-mini
TRANSLATION_API_KEY=<OPENAI_API_KEY>
TRANSLATION_BASE_URL=
```

Nunca versione a chave real. O projeto não persiste a API key no banco: ela é usada apenas durante o job. Ao **retomar** um job, informe a chave novamente na tela.

### Opção 3 — Google Gemini

```env
TRANSLATION_PROVIDER=gemini
TRANSLATION_MODEL=gemini-2.0-flash
TRANSLATION_API_KEY=<GEMINI_API_KEY>
TRANSLATION_BASE_URL=
```

### Ajustes de desempenho e estabilidade (Ollama)

```env
TRANSLATION_NUM_CTX=8192
TRANSLATION_NUM_PREDICT=2048
TRANSLATION_REPEAT_PENALTY=1.15
TRANSLATION_TEMPERATURE=0.15
TRANSLATION_CONTEXT_BLOCKS=2
```

- `TRANSLATION_NUM_CTX`: janela de contexto enviada ao Ollama.
- `TRANSLATION_NUM_PREDICT`: limite de tokens gerados por lote. **Não use `-1`**.
- `TRANSLATION_REPEAT_PENALTY`: reduz loops de geração em modelos menores.
- `TRANSLATION_TEMPERATURE`: quanto menor, mais estável a tradução.
- `TRANSLATION_CONTEXT_BLOCKS`: parágrafos anteriores como contexto (0–10). Padrão: 2.

### Onde a configuração é aplicada: `.env` x tela

A tela possui os campos **Provedor**, **Modelo**, **Base URL**, **API Key**, **Glossário de termos** e **Contexto**. Eles são enviados junto com o upload e **têm prioridade sobre o `.env`** quando preenchidos.

- Deixe um campo vazio na tela para usar o valor do `.env`.
- Ao usar **OpenAI**, limpe o campo **Base URL** da tela (ou deixe-o vazio).

---

## API

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/upload` | Envia EPUB ou PDF e inicia a tradução |
| `GET` | `/api/status/{job_id}` | Status e progresso |
| `GET` | `/api/jobs` | Lista jobs |
| `POST` | `/api/jobs/{job_id}/resume` | Retoma um job |
| `POST` | `/api/jobs/{job_id}/pause` | Pausa um job em andamento |
| `POST` | `/api/jobs/{job_id}/cancel` | Cancela um job |
| `GET` | `/api/download/{filename}` | Baixa o EPUB traduzido |
| `GET` | `/api/glossaries` | Lista glossários |
| `POST` | `/api/glossaries` | Cria glossário |
| `GET` | `/api/health` | Health check |

Documentação interativa: http://localhost:8000/docs

---

## Rodar com Docker (opcional)

Não é o padrão. Usar apenas quando necessário (deploy, reprodutibilidade, ambiente isolado).

```powershell
docker compose up -d --build
```

Serviços: `frontend` (5500), `backend` (8000), `ollama` (11434).

No Docker, o Base URL do Ollama deve ser `http://ollama:11434` (nome do serviço na rede do Compose), e **não** `localhost`. Ou use `http://host.docker.internal:11434` para o Ollama do host.

Comandos úteis:

```powershell
docker compose logs -f
docker compose logs -f backend
docker compose stop
docker compose down
docker compose build --no-cache
docker exec -it epub-backend bash
```

---

## Solução de problemas

**`python` não executa / abre a Microsoft Store (Windows)**
Use o Python do venv (`.\backend\.venv\Scripts\python.exe` a partir da raiz, ou `.\.venv\Scripts\python.exe` dentro de `backend`) ou o launcher `py -3.12`.

**`Activate.ps1 não pode ser carregado` (política de execução)**

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

**`Connection error` / tradução não inicia**
- Confirme que o Ollama está no ar: `http://localhost:11434/api/tags`.
- Confirme o nome exato do modelo: `ollama list`.
- No Docker, o Base URL deve ser `http://ollama:11434` (não `localhost`).

**`model not found`**
O modelo configurado não foi baixado. Rode `ollama pull <modelo>`.

**Porta em uso**
Altere no `--port` do backend ou no mapeamento do Compose.

**Job parado em "Traduzindo..." por vários minutos / erro 500 do Ollama**
Sintoma de geração em loop. Verifique `TRANSLATION_NUM_PREDICT` (use `2048`, nunca `-1`) e mantenha `TRANSLATION_REPEAT_PENALTY` em `1.15`. Depois reinicie o backend e clique em **Retomar**.

---

# Regras para Git Commits

Após realizar alterações significativas no projeto, faça o commit das mudanças seguindo as diretrizes abaixo:

1. **Apenas Commit**: Execute apenas o comando `git commit` (e `git add` dos arquivos modificados). **NUNCA** faça `git push` ou crie Pull Requests sem autorização explícita.
2. **Evite Commits Desnecessários**:
   - Não crie um commit para cada pequeno ajuste ou linha modificada durante o raciocínio.
   - Agrupe alterações relacionadas que façam sentido juntas (commit atômico e completo).
   - Não faça commits se a alteração for mínima, temporária ou de teste que ainda vá ser alterada no mesmo fluxo.
3. **Formato**: `<tipo>(<escopo>): <descrição em português>`
4. Os tipos permitidos são:
   - `feat`: Uma nova funcionalidade.
   - `fix`: Correção de um bug.
   - `docs`: Alterações na documentação.
   - `style`: Mudanças de formatação/estilo que não afetam o significado do código (espaços, vírgulas, etc).
   - `refactor`: Refatoração de código que não corrige bug nem adiciona funcionalidade.
   - `perf`: Mudança de código focada em melhoria de desempenho.
   - `test`: Adição ou alteração de testes existentes.
   - `build`: Alterações que afetam o sistema de build ou dependências externas.
   - `ci`: Alterações nos arquivos e scripts de configuração de CI.
   - `chore`: Outras alterações que não modificam arquivos de código ou teste (ex: .gitignore).
   - `revert`: Reverte um commit anterior.
5. **Regras adicionais**:
   - O título deve ser escrito em **português**.
   - Use letras minúsculas no início da descrição.
   - Não coloque ponto final no término da mensagem.
   - Mantenha a descrição sucinta e direta no imperativo/presente (ex: "adiciona tela de login" em vez de "adicionando").

**Exemplos de commits válidos:**

```text
feat(backend): adiciona endpoint de upload de EPUB
fix(api): corrige erro 500 quando o Ollama está offline
docs(readme): atualiza instruções de execução sem Docker
style(backend): ajusta indentação no config.py
refactor(services): extrai lógica de rebuilder em classe própria
perf(api): reduz consumo de memória na listagem de jobs
test(services): adiciona testes para o gerenciador de glossário
build(deps): atualiza requirements.txt com nova versão do ebooklib
ci(workflow): ajusta script de integração contínua
chore(.gitignore): ignora arquivos __pycache__
revert(backend): desfaz alteração no pipeline de tradução
```
