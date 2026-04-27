# 🌫️ Ar-Saúde — Monitor de Qualidade do Ar e Alertas de Saúde

> Sistema distribuído para monitoramento de qualidade do ar e geração de alertas proativos de saúde, integrado à plataforma **InterSCity**.

[![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)]()
[![License](https://img.shields.io/badge/license-MIT-blue)]()
[![Stack](https://img.shields.io/badge/stack-Nest.js%20%7C%20Next.js%20%7C%20PostgreSQL-success)]()

---

## 📖 Sobre o Projeto

O **Ar-Saúde** centraliza dados de poluição em zonas geográficas específicas e utiliza a plataforma **InterSCity** para fornecer inteligência e alertas de saúde proativos, combatendo o impacto da variação da qualidade do ar na saúde respiratória da população urbana.

**Critério de sucesso:** processar dados externos e registrar um evento crítico no banco de dados em **menos de 5 minutos** após a detecção de níveis de poluição perigosos.

---

## 🏗️ Arquitetura

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│   APIs Externas │      │   Microsserviço  │      │                 │
│  (OpenAQ /      │─────▶│   1: Coletor     │─────▶│   InterSCity    │
│   OpenWeather)  │      │  (Nest.js)       │      │   (Middleware)  │
└─────────────────┘      └──────────────────┘      └────────┬────────┘
                                                            │
                                                            ▼
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│   Frontend      │◀─────│   PostgreSQL     │◀─────│   Microsserviço │
│   (Next.js)     │      │   (Eventos /     │      │   2: Motor de   │
│                 │      │    Histórico)    │      │   Alertas       │
└─────────────────┘      └──────────────────┘      └─────────────────┘
```

### Componentes

| Componente | Responsabilidade |
|---|---|
| **MS1 — Coletor** | Consulta APIs públicas (OpenAQ/OpenWeather), aplica retry com backoff exponencial e publica dados no InterSCity |
| **MS2 — Motor de Alertas** | Lê continuamente o middleware, valida regras de detecção e registra eventos críticos no banco |
| **InterSCity** | Middleware de cidades inteligentes que armazena recursos (bairros) e capacidades (AQI, poluentes) |
| **Frontend** | Painel web com dashboard em tempo real e histórico de medições |

---

## 🛠️ Stack Tecnológica

- **Backend (MS1 e MS2):** TypeScript + Nest.js
- **Frontend:** Next.js / React
- **Banco de Dados:** PostgreSQL
- **Containerização:** Docker / Docker Compose
- **Middleware IoT:** InterSCity
- **Fontes de Dados:** OpenAQ, OpenWeather

---

## 🚀 Quick Start

> ⚠️ Em desenvolvimento — instruções serão atualizadas conforme as fases avançam.

### Pré-requisitos

- Docker e Docker Compose
- Node.js 20+
- PostgreSQL 15+ (ou via Docker)

### Subindo o ambiente

```bash
# Clonar o repositório
git clone https://github.com/tiagodlb/open-air.git
cd open-air

# Subir os serviços
docker compose up -d

# Instalar dependências (cada serviço)
cd services/coletor && npm install
cd ../motor-alertas && npm install
cd ../../frontend && npm install
```

### Variáveis de ambiente

Copie `.env.example` para `.env` em cada serviço e preencha:

```env
# Coletor
OPENAQ_API_KEY=
INTERSCITY_URL=
COLLECT_INTERVAL_MS=300000

# Motor de Alertas
DATABASE_URL=postgresql://user:pass@localhost:5432/arsaude
INTERSCITY_URL=
AQI_THRESHOLD=150
```

---

## 📅 Roadmap

| Fase | Marco | Período | Status |
|------|-------|---------|--------|
| 1 — Iniciação | M1 — TAP aprovado | 28/03 — 30/03 | ✅ |
| 2 — Planejamento | M2 — Planejamento entregue | 31/03 — 20/04 | 🟡 |
| 3 — Modelagem InterSCity | Parte do M3 | 21/04 — 05/05 | ⏳ |
| 4 — MS1 Coletor | Final M3 | 06/05 — 20/05 | ⏳ |
| 5 — MS2 Motor de Alertas | Parte do M4 | 21/05 — 03/06 | ⏳ |
| 6 — Frontend | Final M4 | 04/06 — 14/06 | ⏳ |
| 7 — Encerramento | M5 — Entrega final | 15/06 — 22/06 | ⏳ |

🔗 [Roadmap completo no GitHub Projects](https://github.com/users/tiagodlb/projects/4/views/4?groupedBy[columnId]=338323172)

---

## ⚠️ Riscos Conhecidos e Mitigações

| Risco | Impacto | Mitigação |
|---|---|---|
| Rate limit das APIs públicas | Alto | Retry com backoff exponencial + limitação de frequência |
| Curva de aprendizado do InterSCity | Médio | Fase 3 dedicada a PoCs |
| Falta de dados para a cidade-alvo | Alto | Mapeamento prévio das cidades com maior cobertura na OpenAQ |

---

## 👥 Equipe

- **André Victor Macedo Pereira** — Gerente do Projeto
- **Daniel Nunes Duarte**
- **Italo Matheus Rodrigues Sousa**
- **Tiago de Lima Batista**

**Patrocinador:** Luis Henrique Neves Rodrigues
**Disciplina:** Sistemas Distribuídos — Engenharia da Computação / UFMA

---

## 📄 Licença

MIT — sinta-se livre para usar e contribuir.
