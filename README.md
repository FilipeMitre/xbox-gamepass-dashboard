Xbox Game Pass Dashboard Project
📋 Visão Geral
Este projeto apresenta um dashboard analítico para gerenciamento e visualização de dados de assinaturas do Xbox Game Pass. O sistema oferece insights sobre vendas, tipos de planos, passes sazonais e comportamento dos assinantes.
🎨 Design e Identidade Visual
Paleta de Cores
O projeto utiliza cores oficiais do Xbox e tons complementares para criar uma experiência visual coesa:

#9BC848 - Xbox Color (Verde principal)
#22C55E - Xbox Color (Verde secundário)
#2AE6B1 - Menus (Tom ciano)
#5BF6A8 - Menus (Tom verde claro)
#E8E6E9 - Zona negativa/Background

Elementos Visuais

Logos oficiais do Xbox
Ícones personalizados para cada seção
Interface responsiva e moderna

📊 Estrutura de Dados
Informações de Assinantes
O dataset contém 295 assinantes (IDs 3231-3525) com as seguintes informações:

Subscriber ID: Identificador único do assinante
Name: Nome completo do assinante
Plan: Tipo de plano (Core, Standard, Ultimate)
Start Date: Data de início da assinatura (2024)
Auto Renewal: Status de renovação automática (Yes/No)
Subscription Price: Valor base da assinatura
Subscription Type: Periodicidade (Monthly, Quarterly, Annual)

Complementos e Passes

EA Play Season Pass: Acesso a jogos EA (R$ 30)
Minecraft Season Pass: Conteúdo exclusivo Minecraft (R$ 20)
Coupon Value: Valor de desconto aplicado
Total Value: Valor total após descontos

📈 Tipos de Planos
Core

Preço: R$ 5
Características: Plano básico
Passes sazonais: Não disponível

Standard

Preço: R$ 10
Características: Plano intermediário
Passes sazonais: Apenas Minecraft disponível

Ultimate

Preço: R$ 15
Características: Plano completo
Passes sazonais: EA Play e Minecraft disponíveis

💰 Análise Financeira
Receita por Tipo de Assinatura (Quarterly)
Totais Consolidados:

Assinaturas sem Auto Renewal: R$ 806
Assinaturas com Auto Renewal: R$ 1.502
Total Geral: R$ 2.308

EA Play Season Pass (Quarterly)

Core: R$ 0
Standard: R$ 0
Ultimate: R$ 990
Total: R$ 990

Minecraft Season Pass (Quarterly)

Core: R$ 0
Standard: R$ 480
Ultimate: R$ 660
Total: R$ 1.140

🔍 Insights Principais

Preferência por Auto Renewal: 65% da receita vem de assinaturas com renovação automática
Plano Ultimate: Líder em receita de passes sazonais
Período de Análise: Janeiro a Dezembro de 2024
Distribuição de Planos: Mix equilibrado entre Core, Standard e Ultimate

📁 Estrutura do Arquivo
```
criandodashboardxbox.xlsx
├── Paleta de Cores
├── Logos e Ícones
├── Dados de Assinantes
│   ├── Informações pessoais
│   ├── Detalhes do plano
│   └── Valores e descontos
└── Tabelas Dinâmicas
    ├── Análise por Subscription Type
    ├── Análise EA Play Season Pass
    └── Análise Minecraft Season Pass
```
🛠️ Tecnologias Utilizadas

Excel/Spreadsheet: Gerenciamento de dados
Tabelas Dinâmicas: Análises e agregações
GETPIVOTDATA: Fórmulas para cálculos dinâmicos

📊 Métricas Calculadas

Soma de valores totais por tipo de assinatura
Agregação de passes sazonais por plano
Análise de renovação automática
Cálculo de descontos aplicados

🎯 Casos de Uso

Análise de receita recorrente
Identificação de padrões de assinatura
Planejamento de campanhas promocionais
Previsão de receita futura
Análise de retenção de clientes

📝 Guia de Sintaxe Markdown
Títulos
```markdown
# Título Nível 1
## Título Nível 2
### Título Nível 3
#### Título Nível 4
```
Formatação de Texto
``markdown
\*\*Negrito\*\*
\*Itálico\*
\*\*\*Negrito e Itálico\*\*\*
\~\~Tachado\~\~
\Código inline`
```
Listas
Lista com marcadores:
```markdown
- Item 1
- Item 2
  - Subitem 2.1
  - Subitem 2.2
```
Lista numerada:
```markdown
1. Primeiro item
2. Segundo item
3. Terceiro item
```
Links e Imagens
```markdown
[Texto do link](https://url.com)
![Texto alternativo da imagem](caminho/imagem.png)
```
Blocos de Código
``markdown
\``linguagem
código aqui
```
```
Citações
```markdown
> Esta é uma citação
> Pode ter múltiplas linhas
```
Tabelas
```markdown
| Coluna 1 | Coluna 2 | Coluna 3 |
|----------|----------|----------|
| Dado 1   | Dado 2   | Dado 3   |
| Dado 4   | Dado 5   | Dado 6   |
```
Linha Horizontal
```markdown
---
ou
***
```
Checkbox (Task List)
```markdown
- [ ] Tarefa não concluída
- [x] Tarefa concluída
```
Emojis
```markdown
:smile: :rocket: :chartwithupwards_trend:
Ou use diretamente: 😊 🚀 📈
```
📝 Notas

Todos os valores estão em Reais (R$)
Dataset cobre o período de janeiro a dezembro de 2024
Inclui assinaturas ativas e não renovadas
Descontos (coupons) variam de R$ 0 a R$ 20

---
Desenvolvido para análise de assinaturas Xbox Game Pass
