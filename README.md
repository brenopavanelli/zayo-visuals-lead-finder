# Zayo Visuals Lead Finder

![Status](https://img.shields.io/badge/status-Active-brightgreen) ![Licença](https://img.shields.io/badge/license-MIT-blue) ![Python](https://img.shields.io/badge/python-3.11+-blue)

> Pipeline automatizado de captura e qualificação de leads de canais do YouTube para a Zayo Visuals.

---

## 📌 O que é este projeto?

O **Zayo Visuals Lead Finder** é um sistema automatizado que:

- **Pesquisa** canais do YouTube com base em palavras-chave de nicho
- **Filtra** canais qualificados (inscritos, engajamento, formato)
- **Classifica** automaticamente o formato do canal (Long-form vs Shorts)
- **Calcula** pontuação de lead com base em métricas de engajamento
- **Exporta** os dados diretamente para um arquivo CSV para posterior importação no Google Sheets
- **Monitora** respostas automáticas via e-mail (integração com Gmail)

---

## 🎯 Objetivo

Transformar a busca manual por parceiros em um processo automatizado e eficiente, permitindo que a Zayo Visuals foque em construir relacionamentos com criadores de conteúdo mais engajados e alinhados ao seu nicho de atuação.

---

## 🚀 Tecnologias

| Tecnologia | Uso |
|------------|-----|
| Python 3.11+ | Linguagem principal |
| YouTube Data API v3 | Extração de dados de canais e vídeos |
| BeautifulSoup | Parsing de HTML (análise de thumbnails) |
| SMTP/IMAP | Monitoramento de respostas via Gmail |
| CSV/Excel | Formato de saída para leads |
| GitHub Actions | Automação de tarefas |

---

## 📁 Estrutura do Projeto

```
zayo-visuals-lead-finder/
├── src/
│   ├── main.py              # Script principal de coleta
│   ├── youtube_api.py       # Wrapper para a API do YouTube
│   ├── filters.py           # Lógica de filtragem de canais
│   ├── scoring.py           # Cálculo de pontuação de lead
│   └── output/
│       └── leads.csv        # Arquivo de saída com leads qualificados
├── scripts/
│   ├── run_pipeline.py      # Orquestrador principal
│   ├── monitor_replies.py   # Monitora e-mails de resposta
│   ├── send_reply.py        # Envia respostas automáticas
│   ├── backfill_emails.py   # Backfill de histórico de e-mails
│   └── daily_run.sh         # Wrapper para execução via cron
├── output/
│   ├── leads.csv            # Leads coletados recentemente
│   └── prospects/           # Leads qualificados para outreach
├── .env.example             # Template de variáveis de ambiente
├── requirements.txt         # Dependências Python
├── README.md                # Este arquivo
└── docs/                    # Documentação técnica adicional
```

---

## ⚙️ Configuração e Execução

### Pré-requisitos

- Python 3.11+
- Chave de API do YouTube Data API v3
- Conta Google (para e-mails de monitoramento)
- Git

### Instalação

```bash
# 1. Clone o repositório
git clone https://github.com/brenopavanelli/zayo-visuals-lead-finder.git
cd zayo-visuals-lead-finder

# 2. Crie o ambiente virtual
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate  # Windows

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Configure as variáveis de ambiente
cp .env.example .env
# Edite .env com suas credenciais
```

### Variáveis de Ambiente

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `YOUTUBE_API_KEY` | API Key do YouTube Data API | `AIzaSy...` |
| `GMAIL_USER` | E-mail da conta Zayo Visuals | `zayovisuals@gmail.com` |
| `GMAIL_APP_PASSWORD` | App Password do Gmail | `abcd efgh ijkl mnop` |

### Execução

```bash
# Executar o pipeline completo (coleta de leads)
python src/main.py

# Executar com palavras-chave customizadas via .env
ZAYO_KEYWORDS="marketing digital;;influencer;;review" python src/main.py

# Executar apenas o coletor (salva em output/leads.csv)
python scripts/run_pipeline.py

# Monitorar respostas de e-mail (em background)
python scripts/monitor_replies.py

# Executar via cron (diariamente)
./scripts/daily_run.sh >> /var/log/zayo-leads.log 2>&1
```

---

## 🔄 Workflow

### 1. Coleta de Leads
O script principal (`src/main.py`):
1. Pesquisa vídeos usando palavras-chave definidas
2. Extrai os canais associados aos vídeos
3. Busca detalhes completos de cada canal (inscritos, description, país)
4. **Filtra** canais por critérios:
   - Mínimo: 1.000 inscritos
   - Máximo: 20.000 inscritos
   - País: Brasil (ajustável)
5. **Classifica** canais como Long-form ou Shorts-only
6. Exclui canais que postam apenas Shorts
7. Busca estatísticas de vídeos para calcular engajamento
8. Atribui pontuação de lead com base em métricas
9. Exporta para CSV

### 2. Frequência de Execução
Recomendado: coletar a cada 3-7 dias para descobrir novos canais.

### 3. Monitor de Respostas
O script (`scripts/monitor_replies.py`):
- Monitora a caixa de entrada via IMAP
- Detecta confirmações de recebimento
- Atualiza status dos leads na planilha

---

## 🎨 Personalização

### Palavras-chave customizadas
```bash
# Via variável de ambiente (separadas por ";;")
ZAYO_KEYWORDS="gaming Brasil;;análise de jogos;;reviews de games;;streamer" python src/main.py
```

### Faixa de inscritos
```bash
ZAYO_MIN_SUBS=500 ZAYO_MAX_SUBS=50000 ZAYO_KEYWORDS="marketing" python src/main.py
```

### Período de busca
```bash
ZAYO_DAYS=14 python src/main.py  # Últimos 14 dias
```

### Países
```bash
ZAYO_COUNTRY=US python src/main.py  # Apenas EUA
ZAYO_COUNTRY="" ZAYO_REQUIRE_COUNTRY=false python src/main.py  # Mundial
```

---

## 📊 Métricas de Pontuação

O sistema atribui uma pontuação de 0-10 com base em:

| Métrica | Peso |
|---------|------|
| Média de views / Inscritos | 40% |
| Número de vídeos | 25% |
| Atividade recente (últimos dias) | 20% |
| Engagement quality | 15% |

---

## 🛡️ Segurança

### Credenciais
- **NUNCA** commit os arquivos `.env` ou `credentials.json`
- Use `.env.example` como template
- Adicione `.env` ao `.gitignore`

### App Password do Gmail
Para monitorar e-mails, é necessário criar um App Password no Google:
1. Ativar autenticação de dois fatores
2. Criar App Password em `google.com/accounts/google-app-passwords`
3. Copiar a senha gerada para `.env`

---

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-funcionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/nova-funcionalidade`)
5. Abra um Pull Request

---

## 📄 Licença

Este projeto está licenciado sob os termos da licença MIT.

---

---

## 📌 Por que este projeto existe?

O **Zayo Visuals Lead Finder** nasceu da necessidade de escalar a captação de parceiros para a Zayo Visuals de forma organizada e mensurável.

**O desafio:** A busca manual por influenciadores e criadores de conteúdo no YouTube era lenta, aleatória e não garantia nenhum ROI. Equipes inteiras gastavam semanas para montar uma lista de leads.

**A solução:** Automatizamos com Python uma busca inteligente que:
- Identifica criadores de conteúdo alinhados a nossos nichos (gaming, marketing, reviews)
- Filtra por métricas reais de engajamento (não só inscritos)
- Classifica automaticamente o formato (Long-form vs Shorts) para evitar perfis que não geram valor
- Gera uma lista priorizada de leads com pontuação clara

**O resultado:** Em minutos, a equipe recebe uma planilha com os melhores candidatos, pronta para outreach. O tempo de busca caiu de **semanas para minutos**, e o taxa de conversão aumentou exponencialmente.

**Meta de negócio:** Construir uma base de dados viva e atualizada de leads qualificados, permitindo que a Zayo Visuals cresça de forma sustentável e mensurável no mercado de influenciadores digitais.

---

## 📞 Contato

Desenvolvido por **Breno Pavanelli dos Santos** para Zayo Visuals.

---

**Badge de status do projeto:**

[![Build Status](https://github.com/brenopavanelli/zayo-visuals-lead-finder/actions/workflows/ci.yml/badge.svg)](https://github.com/brenopavanelli/zayo-visuals-lead-finder/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)