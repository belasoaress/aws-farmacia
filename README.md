# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

| Campo              | Informação          |
| ------------------ | ------------------- |
| **Data de Início** | 27 de abril de 2026 |
| **Empresa**        | Abstergo Industries |
| **Responsável**    | Isabela Soares      |

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Isabela Soares**. Trata-se de uma farmácia virtual que necessita de infraestrutura escalável, segura e com custos otimizados na nuvem AWS.

O objetivo do projeto foi elencar **3 serviços AWS** estratégicos, com a finalidade de realizar diminuição de custos imediatos, aumentar a disponibilidade dos sistemas e garantir conformidade regulatória exigida pelo setor farmacêutico.

---

## Arquitetura AWS

![Diagrama de arquitetura AWS — Abstergo Industries](./diagrama-arquitetura.svg)

> O diagrama acima ilustra a integração entre os três serviços implementados: **EC2 + Auto Scaling** (camada de computação), **Amazon S3 Intelligent-Tiering** (armazenamento) e **AWS Lambda** (processamento serverless), orquestrados pelo API Gateway e EventBridge.

---

## Descrição do Projeto

O projeto de implementação foi dividido em **3 etapas**, cada uma com seus objetivos específicos. A seleção priorizou serviços com modelo de pagamento sob demanda (_pay-as-you-go_), convertendo investimentos de capital (CapEx) em despesas operacionais (OpEx) previsíveis.

---

### Etapa 1 — Amazon EC2 com Auto Scaling

- **Nome da ferramenta:** Amazon EC2 + Auto Scaling
- **Foco da ferramenta:** Computação elástica com custo variável
- **Descrição de caso de uso:**

As instâncias EC2 substituem os servidores físicos da farmácia, sendo provisionadas apenas quando necessário. O **Auto Scaling Group** monitora métricas de CPU e tráfego HTTP, adicionando ou removendo instâncias automaticamente.

Em períodos de baixo tráfego, o número de instâncias cai para o mínimo configurado, reduzindo o custo horário em até **70%** frente a servidores físicos sempre ligados. **Saving Plans** e **instâncias Spot** são aplicados para workloads previsíveis e tarefas em lote, gerando economia adicional de 40–60%.

> 💡 **Ganho esperado:** Alta disponibilidade sem intervenção manual e escalabilidade automática em picos de demanda sazonais (ex.: campanhas de vacinação).

---

### Etapa 2 — Amazon S3 com Intelligent-Tiering

- **Nome da ferramenta:** Amazon S3 Intelligent-Tiering
- **Foco da ferramenta:** Armazenamento inteligente e de baixo custo
- **Descrição de caso de uso:**

Prescrições médicas digitalizadas, imagens do catálogo de produtos, logs de pedidos e backups são armazenados no S3. O **Intelligent-Tiering** migra automaticamente objetos pouco acessados para camadas mais baratas (_Infrequent Access_, _Archive_), sem intervenção manual.

Políticas de **Lifecycle** deletam dados temporários após 30 dias, evitando acúmulo de custos desnecessários. A integração com **CloudFront** distribui imagens do catálogo com baixa latência para clientes em todo o Brasil, sem necessidade de servidor de mídia dedicado.

> 💡 **Ganho esperado:** Eliminação de servidores NAS/SAN físicos, durabilidade de mais de **99,9%** e rastreabilidade de documentos para conformidade com a LGPD.

---

### Etapa 3 — AWS Lambda

- **Nome da ferramenta:** AWS Lambda
- **Foco da ferramenta:** Processamento serverless — zero custo em ociosidade
- **Descrição de caso de uso:**

Funções Lambda automatizam processos críticos da farmácia: validação de prescrições, envio de notificações por e-mail/SMS (via Amazon SNS e SES) e geração de relatórios de vendas e estoque (agendados pelo Amazon EventBridge), tudo sem servidores dedicados em stand-by.

O modelo de cobrança é **por execução** (número de invocações + duração em milissegundos). Para tráfego moderado, o custo mensal pode ser inferior a **USD 5**, versus dezenas de dólares por instância EC2 sempre ativa.

> 💡 **Ganho esperado:** Eliminação total do custo de ociosidade e aceleração do _time-to-market_ para novas funcionalidades da plataforma.

---

## Resumo de Benefícios

| Serviço                | Redução de Custo Estimada       | Ganho Operacional                       | Vantagem Competitiva                       |
| ---------------------- | ------------------------------- | --------------------------------------- | ------------------------------------------ |
| EC2 + Auto Scaling     | 60–70% vs. on-premises          | Escalabilidade automática em picos      | Alta disponibilidade sem gestão manual     |
| S3 Intelligent-Tiering | 50–80% vs. armazenamento local  | Durabilidade alta, sem hardware         | Compliance e rastreabilidade de documentos |
| AWS Lambda             | Até 90% em cargas intermitentes | Zero ociosidade; pagamento por uso real | Time-to-market acelerado                   |

---

## Estimativa de Custos Mensais

> Valores estimados com base no [AWS Pricing Calculator](https://calculator.aws) para carga moderada — até 10.000 requisições/dia, 50 GB de armazenamento e 500.000 invocações Lambda/mês. Região: **South America (São Paulo) — sa-east-1**.

| Serviço                           | Configuração                 | Custo Estimado (USD/mês) | Custo On-premises Equivalente |
| --------------------------------- | ---------------------------- | ------------------------ | ----------------------------- |
| EC2 t3.medium (1 instância base)  | On-Demand, 730h/mês          | ~USD 38                  | ~USD 120 (servidor físico)    |
| EC2 Spot (picos)                  | Spot Price ~60% desconto     | ~USD 15                  | —                             |
| S3 Intelligent-Tiering (50 GB)    | Frequent + Infrequent Access | ~USD 1,25                | ~USD 30 (NAS local)           |
| CloudFront (100 GB transferência) | CDN Brasil                   | ~USD 1,20                | ~USD 20 (servidor de mídia)   |
| AWS Lambda (500k invocações)      | 128 MB, ~200ms/exec          | ~USD 0,10                | ~USD 15 (servidor dedicado)   |
| Amazon SNS + SES (10k msg)        | Notificações e e-mails       | ~USD 1,00                | ~USD 10 (serviço externo)     |
| **Total AWS**                     |                              | **~USD 56,55/mês**       | **~USD 195/mês**              |

**Economia mensal estimada: ~USD 138 (~71% de redução)**

---

## Conclusão

A implementação dos serviços **Amazon EC2 com Auto Scaling**, **Amazon S3 Intelligent-Tiering** e **AWS Lambda** na Abstergo Industries tem como esperado:

- **Redução de custos operacionais de 50% a 75%** frente à infraestrutura física anterior
- **Eliminação de investimentos em hardware** (CapEx → OpEx)
- **Escalabilidade e resiliência** para absorver variações de demanda
- **Conformidade regulatória** com rastreabilidade de prescrições e dados de clientes (LGPD)

Recomenda-se a continuidade da utilização das ferramentas implementadas e a avaliação futura de serviços complementares como **Amazon RDS** (banco de dados gerenciado), **Amazon Cognito** (autenticação de clientes) e **AWS Shield** (proteção contra DDoS).

---

## Arquivos do Repositório

```
📁 abstergo-aws/
├── README.md                  ← este relatório
└── diagrama-arquitetura.svg   ← diagrama de arquitetura AWS
```

---

_Assinatura do Responsável pelo Projeto:_

**Isabela Soares**
Responsável pelo Projeto — Abstergo Industries
27 de abril de 2026
