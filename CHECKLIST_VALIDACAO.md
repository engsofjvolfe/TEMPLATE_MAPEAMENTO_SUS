# Checklists de Validação

Use estes checklists depois que a IA apresentar seus resultados. Responda "sim" ou "não" para cada item. Se qualquer resposta for "não", peça à IA que corrija antes de avançar.

---

## Checklist 1 — Validação da Lista de Serviços (após Etapa 2)

Este checklist é para conferir a lista que a IA gerou a partir do seu relatório de campo.

**Antes de começar:** tenha o seu relatório de campo aberto para comparar.

| # | Pergunta | Resposta (sim/não) |
|---|---|---|
| 1 | Todos os serviços que eu vi e descrevi no relatório estão na lista? | |
| 2 | Algum serviço está na lista mas eu não descrevi no relatório? | |
| 3 | A lista tem itens duplicados (mesmo serviço listado duas vezes)? | |
| 4 | A lista tem itens que parecem ter sido inventados pela IA, sem base no que eu escrevi? | |
| 5 | O número de itens parece razoável para o que foi observado? | |

**Como usar o resultado:**
- Se todas as respostas forem "sim" para a pergunta 1 e "não" para as demais → lista aprovada, avance para a Etapa 4
- Se houver qualquer "não" na pergunta 1 ou "sim" nas perguntas 2-4 → peça à IA para corrigir

---

## Checklist 2 — Validação das Políticas por Dispositivo (após Etapa 4)

Este checklist é para conferir, um a um, cada dispositivo normativo que a IA apresentou.

**Antes de começar:** tenha o catálogo de políticas aberto ([_catalogo_politicas.md](_catalogo_politicas.md)) e uma aba do navegador pronta para abrir links.

### Para cada dispositivo apresentado pela IA, verifique:

| # | Pergunta | O que fazer se "não" |
|---|---|---|
| 1 | O link abre corretamente no navegador? | Buscar manualmente em bvsms.saude.gov.br |
| 2 | O texto que aparece no link é o mesmo que a IA citou? | Corrigir a citação antes de aceitar |
| 3 | O dispositivo (artigo/inciso) faz sentido para o serviço em questão? | Pedir à IA que justifique ou proponha outro |
| 4 | O status da política (vigente, revogada, etc.) bate com o catálogo? | Atualizar o catálogo se necessário |

### Para os itens marcados com `[TREINAMENTO — NÃO VERIFICADO VIA BUSCA]`:

| # | Pergunta | O que fazer |
|---|---|---|
| 1 | Você abriu o site bvsms.saude.gov.br e buscou esta política manualmente? | Só aceitar após busca manual confirmada |
| 2 | Encontrou o texto da política no site oficial? | Se não encontrar, não incluir este dispositivo |
| 3 | O texto encontrado confirma a relação com o serviço observado? | Se confirmar, atualizar o catálogo com o link |

### Ao final de todos os dispositivos:

| # | Pergunta | Resposta (sim/não) |
|---|---|---|
| 1 | Todos os serviços da lista têm pelo menos um dispositivo com link verificado? | |
| 2 | Todos os itens `[TREINAMENTO — NÃO VERIFICADO]` foram resolvidos (confirmados ou descartados)? | |
| 3 | Os marcadores `[AVISO]` e `[PESQUISA]` da IA foram todos tratados (confirmados, adicionados ao catálogo ou descartados conscientemente)? | |

**Só avance para a Etapa 6 quando todas as respostas forem "sim".**

---

*Versão: 1.0 · Junho de 2026*

*Licença: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt) — livre para usar, compartilhar e adaptar, com atribuição e sob a mesma licença.*
