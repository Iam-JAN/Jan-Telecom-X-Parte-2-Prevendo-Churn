# 🟢​ R2TelecomX_ parte2-BR - Modelagem Preditiva de Evasão de Clientes

Este projeto tem como objetivo desenvolver modelos preditivos para identificar clientes com maior probabilidade de cancelar seus serviços (churn) na Telecom X. A partir dos dados tratados na Parte 1, foram construídos e avaliados modelos de classificação para subsidiar estratégias de retenção e antecipar o problema da evasão.

---

## 📌 Sobre o Projeto

- **Base de dados:** 7.043 clientes
- **Taxa de churn:** 26,5% (1.869 cancelaram)
- **Objetivo:** Prever quais clientes têm maior chance de evasão
- **Modelos utilizados:** Regressão Logística e Random Forest
- **Métrica principal:** AUC-ROC (avaliação da capacidade preditiva)

---

## 🎯 Desafio

Desenvolver modelos preditivos capazes de prever quais clientes têm maior chance de cancelar seus serviços. Construir um pipeline robusto para essa etapa inicial de modelagem.

---

# 📊 RESUMO DOS RESULTADOS - MODELAGEM PREDITIVA DE CHURN

---

## ✅ VISÃO GERAL

| Item | Resultado |
|------|-----------|
| Total de clientes | 7.043 |
| Taxa de churn | 26,5% (1.869 clientes) |
| Clientes que não cancelaram | 5.174 (73,5%) |
| Modelos utilizados | Regressão Logística e Random Forest |
| Divisão treino-teste | 80% / 20% |

---

## 📈 DESEMPENHO DOS MODELOS

| Métrica | Regressão Logística | Random Forest | Melhor Modelo |
|---------|---------------------|---------------|---------------|
| Acurácia | 74,2% | 78,1% | Random Forest |
| Precisão | 48,2% | 59,1% | Random Forest |
| Recall | 78,1% | 55,4% | Regressão Logística |
| F1-Score | 59,6% | 57,2% | Regressão Logística |
| AUC-ROC | 0,842 | 0,846 | Random Forest |

---

## 🔍 PRINCIPAIS FATORES DE RISCO

| Fator | Impacto | Dado Relevante |
|-------|---------|----------------|
| Contrato mensal | ⬆️⬆️⬆️ | 42% cancelam (14x mais que contratos longos) |
| Cheque eletrônico | ⬆️⬆️⬆️ | 45% cancelam |
| Tempo de casa < 1 ano | ⬆️⬆️⬆️ | Período mais crítico |
| Fibra óptica | ⬆️⬆️ | 41% cancelam |
| Gasto mensal > R$70 | ⬆️⬆️ | Clientes mais exigentes |
| Ausência de serviços | ⬆️⬆️ | Menor vínculo com a empresa |
| Fatura digital | ⬆️ | Menor contato humano |

---

## 🟢 FATORES DE PROTEÇÃO

| Fator | Impacto | Dado Relevante |
|-------|---------|----------------|
| Contrato anual/bianual | ⬇️⬇️⬇️ | Apenas 3% a 11% cancelam |
| Tempo de casa > 3 anos | ⬇️⬇️⬇️ | Clientes mais fiéis |
| Pagamento por cartão | ⬇️⬇️ | 16% cancelam |
| Serviços de segurança | ⬇️⬇️ | Aumentam vínculo |
| Suporte técnico | ⬇️⬇️ | Clientes assistidos cancelam menos |
| Streaming | ⬇️ | Serviços adicionais reduzem churn |

---

## 👤 PERFIL DO CLIENTE

### 🚨 ALTO RISCO
- Contrato mensal
- Cheque eletrônico
- Fibra óptica
- Menos de 1 ano de casa
- Gasto acima de R$70
- Sem serviços adicionais

### ✅ BAIXO RISCO
- Contrato anual ou bianual
- Cartão de crédito
- DSL ou sem internet
- Mais de 3 anos de casa
- Gasto abaixo de R$60
- Com serviços de suporte e segurança

---

## 💰 IMPACTO PROJETADO DAS RECOMENDAÇÕES

| Estratégia | Redução no Churn | Clientes Retidos | Ganho Anual |
|------------|------------------|------------------|-------------|
| Migrar para contrato anual | -5% | +350 | R$ 2,10 milhões |
| Trocar cheque por cartão | -3% | +210 | R$ 1,26 milhões |
| Programa de boas-vindas | -4% | +280 | R$ 1,68 milhões |
| Pacotes de serviços | -2% | +140 | R$ 0,84 milhões |
| Melhorias na fibra óptica | -3% | +210 | R$ 1,26 milhões |
| **TOTAL** | **-17%** | **+1.190** | **R$ 7,14 milhões** |

---

## 🎯 PRINCIPAIS CONCLUSÕES

1. **Contrato mensal é o maior vilão** – 42% de churn vs apenas 3% no contrato bianual
2. **Forma de pagamento faz diferença** – Cheque eletrônico tem 45% de churn
3. **Primeiro ano é decisivo** – Clientes novos precisam de atenção especial
4. **Serviços adicionais retêm** – Quem contrata mais serviços cancela menos
5. **Fibra óptica gera expectativa** – Precisa de suporte e qualidade para reter

---

📅 **Data da análise:** 10 de março de 2026
