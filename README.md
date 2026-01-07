# Redução de Custos em Farmácias com Serviços AWS

## Cenário Atual
Uma rede de farmácias mantém infraestrutura on-premise com:
- Servidores físicos para sistemas de PDV, controle de estoque e relatórios.
- Armazenamento local para arquivos (notas fiscais, imagens de produtos).
- Banco de dados dedicado sem automação de backups e escalabilidade.

Isso gera altos custos fixos com hardware, energia, manutenção, licenças e equipe de TI.

## Proposta de Migração para AWS

### 1. Computação - Amazon EC2 com Otimização de Custos
- Migrar servidores físicos para instâncias EC2.
- Utilizar **Compute Savings Plans** para compromisso de uso previsível → desconto de até 66%.
- Para workloads não críticas (ex: geração de relatórios noturnos), usar **Spot Instances** → economia de até 90%.
- Implementar **Auto Scaling Groups** para ajustar recursos automaticamente conforme demanda.

### 2. Armazenamento - Amazon S3
- Migrar arquivos e documentos para S3.
- Usar **S3 Intelligent-Tiering** → move automaticamente dados pouco acessados (ex: notas fiscais antigas) para camadas mais baratas, sem taxa de recuperação.
- Configurar **Lifecycle Policies** para arquivar dados antigos em S3 Glacier (redução adicional de custos).

### 3. Banco de Dados - Amazon RDS
- Migrar banco de dados local para RDS (MySQL ou PostgreSQL).
- Automatiza backups, patches e monitoramento → elimina necessidade de DBA full-time.
- Usar instâncias com **Reserved Instances** ou **Savings Plans** para workloads constantes.
- Backups automáticos e snapshots inclusos sem custo extra.

### Serviços Complementares para Maior Economia
- **AWS Lambda**: Para processos batch e automações (ex: sincronização de estoque) → serverless, paga apenas por execução.
- **AWS Cost Explorer e Budgets**: Monitoramento de gastos com alertas para evitar surpresas.
- **Amazon CloudWatch**: Monitoramento centralizado incluso.

## Benefícios Esperados
- **Redução de custos**: 50-70% em infraestrutura (modelo pay-as-you-go elimina CAPEX).
- **Escalabilidade**: Ajuste automático para picos sazonais (ex: campanhas de vacinação).
- **Segurança e conformidade**: Encryption automática, backups e alta disponibilidade nativa.
- **Foco no negócio**: Equipe de TI libera tempo para inovação ao invés de manutenção.

## Conclusão
Com essa arquitetura baseada em serviços gerenciados e otimização de custos nativa da AWS, a rede de farmácias transforma despesas fixas em variáveis, ganha agilidade operacional e reduz significativamente os custos totais de TI, mantendo ou melhorando a qualidade do serviço.

Projeto desenvolvido para o desafio DIO - Redução de Custos em Farmácias com AWS.
