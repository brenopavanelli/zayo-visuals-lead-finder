# 📊 Zayo Visuals Lead Finder — Visão Geral

---

## 🎯 O QUE É?
**Automação de captura de leads do YouTube para a Zayo Visuals.**

---

## 🚀 COMO FUNCIONA?

```
[YOUTUBE API]
      │
      ▼
[Busca por keywords] ◄── Gaming, Reviews, Marketing
      │
      ▼
[Extrai canais] ──► 10.000 candidatos
      │
      ▼
[Filtra por critérios]
├── 1.000 - 20.000 inscritos
├── Ativo nos últimos 30 dias
└── Não é apenas Shorts
      │
      ▼
[Calcula pontuação de engajamento]
      │
      ▼
[Exporta para CSV] ◄── output/leads.csv
```

---

## 📁 ARQUIVOS CHAVE

| Arquivo | Função |
|---------|--------|
| `src/main.py` | Núcleo do pipeline |
| `src/youtube_api.py` | Conexão com API do YouTube |
| `src/filters.py` | Lógica de filtragem inteligente |
| `src/scoring.py` | Sistema de pontuação (0-10) |
| `src/output/leads.csv` | Leads qualificados |
| `scripts/monitor_replies.py` | Monitor de e-mails |
| `scripts/daily_run.sh` | Execução via cron |

---

## ⚙️ VARIÁVEIS PRINCIPAIS

| Variável | Valor Padrão | Uso |
|----------|--------------|-----|
| `DAYS` | 30 | Período de busca |
| `MIN_SUBSCRIBERS` | 1.000 | Filtro mínimo |
| `MAX_SUBSCRIBERS` | 20.000 | Filtro máximo |
| `COUNTRY` | BR | País do canal |
| `EXCLUDE_SHORTS_ONLY` | True | Ignorar canais Shorts |

---

## 📊 MÉTRICAS DE PONTUAÇÃO

```
Pontuação = (0.4 × views/subscribers) + (0.25 × vídeos) + (0.2 × atividade) + (0.15 × engagement)
```

---

## 🛠️ COMANDOS RÁPIDOS

```bash
# Executar coleta completa
python src/main.py

# Buscar por palavras-chave específicas
ZAYO_KEYWORDS="gaming Brasil" python src/main.py

# Executar monitor de e-mails
python scripts/monitor_replies.py

# Ver logs do cron
tail -f /var/log/zayo-leads.log
```

---

## 📞 PARA O CONTATO
Desenvolvido por **Breno Pavanelli dos Santos** para Zayo Visuals.