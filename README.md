# Vaga automation

Vaga automation é uma API para ajudar candidatos a compreender vagas de emprego, com foco em oportunidades na área de tecnologia. A aplicação recebe a descrição de uma vaga e usa o Gemini para organizar as informações, explicar atividades e sugerir formas de preparação.

## Como funciona

O fluxo principal é:

```text
n8n
        ↓
FastAPI — POST /analisar-vaga
        ↓
Pré-processamento do texto
        ↓
Gemini — interpretação da vaga
        ↓
Extração e normalização do JSON
        ↓
Pydantic — validação da estrutura
        ↓
FastAPI — resposta JSON
        ↓
n8n
```

O pré-processador faz uma limpeza técnica do texto antes de enviá-lo ao modelo. Ele normaliza quebras de linha e Unicode, reduz espaços em excesso, trata HTML simples e decodifica entidades HTML. Procura preservar o conteúdo relevante, incluindo links, emojis, datas, valores e listas; não classifica nem interpreta a vaga.

O Gemini é responsável pela interpretação da vaga com base no prompt de análise estruturado em `app/prompts/vacancy_prompt.py`. As instruções reforçam a fidelidade ao anúncio, a separação entre dados divulgados e recomendações da IA, a classificação correta dos requisitos e a identificação fundamentada das atividades.

Antes da validação, o serviço:

1. Extrai o objeto JSON da resposta, mesmo que ele esteja envolvido por um bloco Markdown.
2. Normaliza seções e campos ausentes.
3. Preenche campos ausentes com `null` ou listas vazias conforme o esquema.
4. Valida o resultado com `VacancyAnalysis` e seus modelos Pydantic.
5. Retorna o modelo efetivamente utilizado e a análise serializada.

A integração tenta o modelo principal configurado e modelos alternativos em caso de falhas de API. Quando o status é temporário (`429`, `500`, `502`, `503` ou `504`), cada modelo recebe novas tentativas com espera incremental.

## Validação do fluxo

O encadeamento abaixo foi implementado e coberto por testes automatizados:

- A entrada é recebida pelo endpoint `POST /analisar-vaga`.
- O texto é pré-processado antes de ser enviado ao Gemini.
- O prompt inclui instruções de fidelidade e uma estrutura JSON fixa.
- O JSON enviado pelo modelo pode ser extraído de texto ou bloco ` ```json ``` `.
- Respostas incompletas são normalizadas sem inventar dados.
- O resultado é validado pelos modelos Pydantic definidos no projeto.
- O endpoint retorna o modelo utilizado e a análise estruturada.
- Falhas no processamento encerram com HTTP `502`.

Os testes atuais também confirmam a preservação de Unicode, emojis, links, datas, valores e listas; a normalização de HTML e quebras de linha; a extração de JSON; a normalização de respostas incompletas; e o uso do texto pré-processado no prompt enviado ao Gemini.

## O que a análise pode retornar

A resposta estruturada inclui:

- Identificação da vaga, empresa, localização, modalidade e link de inscrição.
- Escolaridade, formação, experiência e requisitos.
- Salário, benefícios, jornada e horário.
- Atividades e explicações práticas.
- Etapas e prazos do processo seletivo.
- Sugestões de preparação, recursos gratuitos e exercícios.
- Recomendações para currículo, LinkedIn e entrevista.
- Informações ausentes e observações gerais.

Os campos sem informação no anúncio podem ser retornados como `null` ou listas vazias. Recomendações geradas pela IA não devem ser interpretadas como informações oficiais da empresa.

## Tecnologias

- Python
- FastAPI e Uvicorn
- Google Gemini (`google-genai`)
- Pydantic
- `python-dotenv`
- `re`, `html` e `unicodedata` da biblioteca padrão para o pré-processamento

## Estrutura do projeto

```text
app/
├── main.py                      # Criação da aplicação FastAPI
├── prompts/
│   └── vacancy_prompt.py        # Instruções de análise para o Gemini
├── routes/
│   └── vacancy.py               # Endpoint e modelos de entrada/saída da API
├── schemas/
│   └── vacancy_schema.py        # Estrutura validada da análise
└── services/
    ├── gemini_service.py        # Integração, tentativas e validação da resposta
    └── text_preprocessor.py     # Limpeza técnica da descrição da vaga
tests/
└── test_text_preprocessor.py    # Testes do pré-processador e da integração
requirements.txt                 # Dependências Python
.env.example                     # Exemplo de configuração local
```

## Requisitos

- Python compatível com as dependências do projeto.
- Uma chave de API do Google Gemini.

## Configuração e execução no Windows

No PowerShell, na pasta do projeto:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Edite `.env` e informe sua chave:

```dotenv
GEMINI_API_KEY=sua_chave_do_gemini
GEMINI_MODEL=gemini-3.5-flash
```

`GEMINI_MODEL` é opcional; se não for definido, o serviço usa `gemini-3.5-flash-lite` como modelo principal. A chave é necessária para iniciar a integração com o Gemini. Não publique nem versione o arquivo `.env`.

Inicie a API:

```powershell
python -m uvicorn app.main:app --reload
```

Por padrão, a API fica disponível em `http://127.0.0.1:8000`. A documentação interativa do FastAPI fica em `http://127.0.0.1:8000/docs`.

## Endpoints

### `GET /`

Verifica se a aplicação está respondendo. Exemplo de resposta:

```json
{
  "mensagem": "Vaga automation API está funcionando!"
}
```

### `POST /analisar-vaga`

Recebe um JSON com o campo `descricao_vaga`. A descrição deve conter pelo menos 20 caracteres.

Exemplo de requisição:

```json
{
  "descricao_vaga": "Vaga para Pessoa Desenvolvedora Python. Requisitos: experiência com APIs e conhecimento de FastAPI. Benefícios: vale-refeição."
}
```

Exemplo resumido do formato de resposta:

```json
{
  "modelo_utilizado": "nome-do-modelo",
  "analise": {
    "identificacao": {},
    "elegibilidade": {},
    "condicoes": {},
    "atividades": [],
    "processo_seletivo": {},
    "preparacao": {},
    "curriculo_linkedin": {},
    "entrevista": {},
    "informacoes_ausentes": [],
    "observacoes_gerais": []
  }
}
```

Os objetos internos seguem os campos definidos em `app/schemas/vacancy_schema.py`. Em caso de falha ao processar a análise, o endpoint retorna HTTP `502`.

## Testes

Com o ambiente virtual ativado:

```powershell
python -m unittest discover -s tests -v
```

Os testes cobrem normalização de espaços e quebras de linha, Unicode/HTML, listas, preservação de emojis e links, textos vazios, extração de JSON e uso do texto pré-processado no prompt.

## Integração com n8n

O n8n pode utilizar um nó **HTTP Request** para concluir o fluxo:

```text
n8n → POST /analisar-vaga → FastAPI → Pré-processamento → Gemini
→ Pydantic → JSON validado → n8n
```

Configuração recomendada do nó:

- Método: `POST`
- URL da API: `http://127.0.0.1:8000/analisar-vaga` quando n8n e API executam no mesmo ambiente.
- Content type: `JSON`
- Corpo da requisição:

```json
{
  "descricao_vaga": "Cole aqui a descrição completa da vaga"
}
```

Se o n8n estiver em Docker e a API estiver no Windows host, ajuste a URL conforme a rede do ambiente Docker (por exemplo, `http://host.docker.internal:8000/analisar-vaga`).

A resposta pode ser consumida diretamente pelo n8n a partir dos campos `modelo_utilizado` e `analise`. O payload de entrada contém somente `descricao_vaga`; limpeza, chamada ao Gemini, normalização e validação Pydantic permanecem internos à API.

Exemplo de acesso no n8n:

```text
{{$json["modelo_utilizado"]}}
{{$json["analise"]["identificacao"]["cargo"]}}
{{$json["analise"]["elegibilidade"]["requisitos_obrigatorios"]}}
```

Uma descrição deve possuir pelo menos 20 caracteres. Para falhas da API, o n8n deve tratar o retorno HTTP `502` como falha na etapa de processamento.

## 🚧 Em andamento

- Preparação das evidências executáveis do fluxo completo com n8n.
- Validação dos cenários finais em ambiente integrado.
- Organização dos materiais de entrega.

> O contrato entre n8n e a API já está definido e validado no backend; a configuração visual e o teste final do workflow n8n dependem do ambiente onde ele será executado.
