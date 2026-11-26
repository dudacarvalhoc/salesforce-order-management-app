# 🛒 Salesforce Order Management App
 
> MVP em Salesforce Sales Cloud desenvolvido no programa **Agoge** do **Grupo Taak** (Case 6: *App de Pedidos*).
 
Um app em Screen Flow que permite ao analista de vendas cadastrar pedidos em poucos cliques, enquanto a plataforma cuida de todas as regras de negócio: catálogo de preços por estado, frete por estado, produtos vendidos em múltiplos, aprovação de desconto por alçada e previsão de entrega. ⚡
 
---
 
## 📌 O Case
 
A **AE Equipamentos de Informática** (empresa fictícia) é a número um em vendas de equipamentos de informática e tem uma precificação bem específica:
 
- 💲 **O preço muda por estado**: cada estado tem o seu catálogo de preços.
- 🚚 **O frete também muda por estado**.
- 📦 Alguns produtos só são vendidos em **múltiplos** (por exemplo, cabos HDMI de 10 em 10).
- 🧾 Todo **desconto precisa ser aprovado** pela alçada certa.
- 📅 A **data de entrega** depende do **lead time** dos produtos e só existe depois que o pedido é aprovado.
**Objetivo:** entregar um MVP em que o analista de vendas cadastre pedidos em um único app, de forma rápida e sem quebrar nenhuma dessas regras.
 
---
 
## ✨ Funcionalidades
 
| | Funcionalidade |
|---|---|
| 🏷️ | Catálogo de preços atribuído automaticamente à conta, pelo estado |
| 🚚 | Frete escolhido automaticamente pelo estado de entrega |
| 📦 | Quantidade padrão igual ao múltiplo do produto, com validação |
| 💰 | Valor total calculado como `produtos × (1 − desconto) + frete` |
| ✅ | Descontos abaixo de 10% aprovados automaticamente |
| 👥 | Aprovação em níveis: Supervisor → Gerente → Diretor |
| ⛔ | Descontos acima de 70% bloqueados |
| 📅 | Previsão de entrega = data de aprovação + maior lead time entre os itens |
| 🔒 | Catálogo de preços da conta travado contra edição manual |
| 🔁 | Botão "Criar novo pedido" para recomeçar sem sair do app |
 
---
 
## 🧱 Modelagem de Dados
 
### Objeto novo
| Objeto | Campos |
|---|---|
| **Frete** (`Frete__c`) | `Estado_de_Destino__c` (lista de opções com os 27 estados), `Valor_do_Frete__c` (moeda) |
 
### Campos novos em objetos padrão
| Objeto | Campo | Tipo |
|---|---|---|
| Conta | `Catalogo_de_Precos__c` | Pesquisa (Catálogo de Preços), somente leitura |
| Produto | `Lead_Time__c` | Número (dias) |
| Entrada de Catálogo | `Quantidade_Multipla__c` | Número, obrigatório, padrão 1 |
| Pedido | `Condicao_Pagamento__c` | Lista de opções (À vista / À prazo) |
| Pedido | `Observacao_Nota_Fiscal__c` | Área de texto (255) |
| Pedido | `Desconto__c` | Percentual |
| Pedido | `Status_de_Aprovacao_do_Desconto__c` | Lista de opções (Em análise / Aprovado / Recusado) |
| Pedido | `Frete__c` / `Valor_do_Frete__c` | Pesquisa / Moeda |
| Pedido | `Valor_Total_do_Pedido__c` | Moeda |
| Pedido | `Data_de_Aprovacao__c` / `Data_Previsao_Entrega__c` | Data |
| Pedido | Valor de status **Desconto Aprovado** | Categoria: Draft |
| Produto do Pedido | `Nome_do_Produto__c` | Texto |
| Produto do Pedido | `Quantidade_Multipla__c` | Número |
| Produto do Pedido | `Lead_Time__c` | Fórmula (`Product2.Lead_Time__c`) |
 
---
 
## ⚙️ Automações
 
### 🤖 Flows automáticos (record-triggered)
| Flow | Objeto | O que faz |
|---|---|---|
| **Conta - Atribuir Catálogo de Preços** | Conta (before save) | Converte a sigla do estado no nome e atribui o catálogo correspondente |
| **Produto do Pedido - Nome e Quantidade Múltipla** | Produto do Pedido (before save) | Preenche o nome do produto e copia o múltiplo da entrada de catálogo |
| **Pedido - Cálculo do Valor Total** | Pedido (before save) | Copia o valor do frete e calcula o total do pedido |
| **Pedido - Cálculo da Data de Previsão de Entrega** | Pedido (before save) | Quando o desconto vira *Aprovado*, soma o maior lead time à data de aprovação |
 
### 🖥️ Flow de tela: *App de Pedidos - Cadastro de Pedido*
1. **Selecionar a conta**
2. **Confirmar o endereço**: editável, e atualiza a conta
3. **Adicionar produtos**: catálogo do estado da conta (Datatable), observação da nota fiscal e desconto
4. **Quantidades**: já vêm no múltiplo, são editáveis e validadas antes de avançar
5. **Resumo do pedido**: itens, total dos produtos, frete, total do pedido e condição de pagamento → **Finalizar Pedido**
6. **Pedido criado**: tabela com link para o pedido e o botão **Criar novo pedido**
Descontos abaixo de 10% são aprovados direto; a partir de 10%, o pedido é enviado para aprovação. Todas as telas têm os botões **Próximo** e **Anterior**, e a tela de quantidades tem um caminho de erro com mensagem amigável.
 
### 🛡️ Regras de validação
| Objeto | Regra | Objetivo |
|---|---|---|
| Pedido | `Desconto_Maximo_70` | O desconto não pode passar de 70% |
| Produto do Pedido | `Quantidade_Multipla_Invalida` | A quantidade tem que ser múltipla do valor do catálogo |
| Conta | `Bloquear_Edicao_Catalogo` | O catálogo só muda pelo flow, quando o estado muda |
 
### 👥 Processos de aprovação
| Desconto | Processo | Etapas |
|---|---|---|
| 0 – 9% | Automático | ✅ aprovado na hora |
| 10 – 24% | Aprovação Desconto - Supervisor | 1️⃣ Supervisor |
| 25 – 39% | Aprovação Desconto - Gerente | 1️⃣ Supervisor → 2️⃣ Gerente |
| ≥ 40% | Aprovação Desconto - Diretor | 1️⃣ Supervisor → 2️⃣ Gerente → 3️⃣ Diretor |
| > 70% | — | ⛔ bloqueado |
 
- **Ao enviar:** status do desconto vira *Em análise*
- **Aprovação final:** *Aprovado* + status do pedido *Desconto Aprovado* + data de aprovação
- **Recusa em qualquer etapa:** *Recusado*, sem data de entrega
Papéis criados: **Diretor → Gerente → Supervisor → Analista de Vendas**.
 
---
 
## 📥 Carga de Dados
 
A carga foi feita com o **Salesforce Inspector Reloaded** (Data Import / Data Export):
 
| # | Objeto | Registros |
|---|---|---|
| 1 | Produtos | 13 |
| 2 | Entradas do catálogo padrão | 13 |
| 3 | Catálogos de preços (um por estado) | 27 |
| 4 | Entradas dos catálogos por estado | 91 |
| 5 | Fretes | 27 |
| 6 | Contas | 7 |
 
💡 Dica: os IDs de cada etapa foram exportados e cruzados na planilha com `PROCV`/`INDEX/MATCH` antes de carregar o objeto seguinte.
 
---
 
## 📦 Pacotes Instalados
 
Do [UnofficialSF](https://unofficialsf.com/):
- Flow Actions Base Pack
- Flow Screen Components Base Pack
- Datatable (v4.3.7), com o conjunto de permissões *USF Flow Screen Component – Datatable*
---
 
## 🧠 Desafios e Decisões
 
| Desafio | Solução |
|---|---|
| 🗺️ Com a lista de estados/países ativa, o flow lia o nome **antigo** do estado quando ele era trocado | Usar a **sigla** do estado (`ShippingStateCode`) e converter no nome com uma fórmula `CASE` |
| 📦 A regra de validação não consegue ler o múltiplo da entrada de catálogo | Um flow before save copia o múltiplo para o produto do pedido |
| 🔒 O admin conseguia editar o catálogo mesmo com o campo somente leitura | Uma regra de validação bloqueia a edição manual e deixa o flow atualizar |
| 🌐 Atualizar o país junto com o estado apagava o estado da conta | A atualização da conta no flow de tela não mexe mais no país |
| 📅 O flow da data de entrega filtrava pelo campo errado | Filtrar os itens pelo `Id` do pedido e ordenar pelo lead time, decrescente |
 
Todos foram encontrados com o **Debug do Flow Builder**. 🔍
 
---
 
## 🧪 Cenários de Teste
 
| # | Conta | Desconto | Resultado esperado |
|---|---|---|---|
| 1 | NVIDIA (RO) | 0% | ✅ Aprovado na hora, entrega = hoje + 5 dias |
| 2 | TAAK (SP) | 15% | ⏳ Em análise → Supervisor aprova → ✅ Aprovado |
| 3 | Pragma (PR) | 30% | ⏳ Supervisor → Gerente → ✅ Aprovado (ou ❌ Recusado) |
| 4 | Amazon (AM) | 45% | ⏳ Supervisor → Gerente → Diretor → ✅ Aprovado |
| 5 | LTT (ES) | 75% | ⛔ Bloqueado na tela de produtos, nenhum pedido criado |
 
Testes extras:
- Digitar **15** cabos HDMI (múltiplo de 10) mostra erro, e **20** é aceito.
- Trocar o estado da conta troca o catálogo automaticamente.
- O catálogo da conta não pode ser editado manualmente.
---
 
## 🚀 Próximos Passos
 
- 🧺 Manter os itens em memória e criar o pedido **só no "Finalizar Pedido"**, para o usuário poder voltar livremente em todas as telas
- 👤 Usuários próprios para cada alçada em uma org de produção
- 📧 Notificações por e-mail para os aprovadores
- 📊 Relatórios e dashboards de pedidos por estado e por faixa de desconto
---
 
## 👩‍💻 Autora
 
**Maria Eduarda Cortellini**, estagiária de Consultoria Salesforce 
 
Feito com ☕, Flow Builder e muitos Debugs.
 
