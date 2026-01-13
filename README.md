# Playbook de Governança Operacional: SAP Order-to-Cash (OTC)

**O Cenário:** A execução descentralizada do ciclo de vendas no SAP pode gerar inconsistências cadastrais, falhas na tributação, erros de estoque e divergências financeiras, impactando o fluxo de caixa e a integridade dos dados da companhia.

## A Solução
Desenvolvimento e implementação de um **Manual de Procedimentos Operacionais (SOP)** para o ciclo Order-to-Cash (OTC). O projeto estabelece as diretrizes mandatórias para a execução de processos nos módulos SAP SD (Vendas), MM (Materiais) e FI (Financeiro), garantindo compliance fiscal, integridade de dados e eficiência operacional.

---

## Escopo da Governança (End-to-End)

O framework cobre a jornada completa do pedido ao recebimento, padronizando as seguintes etapas:

### 1. Pré-Venda e Gestão de Pedidos
* **Padronização de Entradas:** Regras para criação de Consultas (VA11) e Cotações (VA21) para garantir rastreabilidade.
* **Processamento de Vendas:** Diretrizes para criação de Ordens de Venda (VA01) com referência mandatória à cotação e validação de dados mestres (Cliente/Material).

### 2. Logística e Estoque
* **Disponibilidade (ATP):** Protocolos para validação de saldo físico (MMBE) e estoque comprometido (CO09) antes da promessa de entrega.
* **Expedição:** Controle rigoroso sobre a criação de Remessas (VL01N) e registro de Saída de Mercadoria (PGI), assegurando o alinhamento entre inventário físico e contábil.

### 3. Faturamento e Recebimento Financeiro
* **Billing:** Emissão de faturas (VF01) e Notas Fiscais com validação prévia na SEFAZ.
* **Contas a Receber:** Procedimentos para baixa de pagamentos (F-28), compensação de partidas (F-32) e gestão de crédito.
* **Cobrança:** Estruturação da régua de cobrança automática (F150) baseada em níveis de atraso.

---

## Pilares de Controle e Integridade

Para sustentar a operação, foram definidos controles rígidos:

* **Dados Mestres:** Manutenção centralizada de Customer Master (XD01) e Material Master (MM01) como pré-requisito operacional.
* **Estrutura Organizacional:** Definição clara de papéis por Organização de Vendas, Canal de Distribuição e Divisão.
* **Gestão de Devoluções:** Fluxo reverso estruturado (Ordem de Devolução + Nota de Crédito) para garantir a correta dedução fiscal e financeira.

---

## Monitoramento de Performance (KPIs)

A governança do processo é medida através de indicadores estratégicos definidos no manual:

* **DSO (Days Sales Outstanding):** Monitoramento do ciclo médio de recebimento.
* **Taxa de Inadimplência:** Percentual da carteira vencida sobre o total a receber.
* **Aging List:** Controle de distribuição da dívida por faixas de atraso (0-30, 31-60, >90 dias).

---

## Ferramentas e Transações Chave

O playbook mapeia e padroniza o uso das principais transações do SAP S/4HANA:

* **Vendas:** VA01, VA02, VA11, VA21.
* **Logística:** VL01N, VL02N, MMBE, CO09.
* **Financeiro:** VF01, F-28, FBL5N (Partidas Abertas), F150.

---

**Status do Projeto:** Documentado e Padronizado.