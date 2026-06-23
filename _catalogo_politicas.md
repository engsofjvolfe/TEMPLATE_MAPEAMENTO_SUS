# Catálogo de Políticas Nacionais de Saúde

**Versão:** 1.0 · **Criado em:** [DATA DO PRIMEIRO USO]
**Fonte de referência:** [bvsms.saude.gov.br](https://bvsms.saude.gov.br) e [gov.br/saude](https://www.gov.br/saude)

---

## O que é este catálogo

Este arquivo é o **registro único de políticas verificadas** neste projeto. Ele começa vazio e é preenchido pela IA durante a Etapa 4 (pesquisa de políticas), sempre com validação manual do usuário antes de cada adição.

Nunca preencha este arquivo manualmente sem verificação prévia nos sites oficiais.

---

## Como este catálogo funciona

**A IA preenche, o usuário valida:**
- Durante a Etapa 4, a IA pesquisa políticas na web e propõe adições a este catálogo
- O usuário verifica cada proposta (abre o link, lê o texto) antes de aceitar
- Somente após validação a política entra no catálogo e pode ser usada nos documentos

**Como atualizar manualmente (quando necessário):**

| Situação | O que fazer |
|---|---|
| Nova política encontrada e validada | Adicione uma linha na tabela abaixo |
| Portaria atualizada | Edite Portaria/Lei e URL; mude Status para `[atualizado]` |
| Política revogada | Mude Status para `[revogado — DD/MM/AAAA]` |
| Política revogada e substituída | Revogue a antiga + adicione a nova como linha nova |
| Incerteza sobre vigência | Mude Status para `[em revisão]` até confirmar |

**Os prompts filtram por status automaticamente.** Entradas com status `[revogado]`, `[vetado]` ou `[em revisão]` são ignoradas pela IA. Você não precisa deletar linhas — só mudar o status.

---

## Status válidos

| Status | Significado | Prompts usam? |
|---|---|---|
| `[vigente]` | Em vigor na íntegra | Sim |
| `[via consolidação]` | Revogada formalmente; conteúdo intacto via PRC indicada | Sim |
| `[atualizado]` | Vigente com portaria mais recente substituindo a original | Sim |
| `[vigente — ver nota]` | Vigente com ressalva registrada no campo Observações | Sim |
| `[revogado]` | Revogada sem substituta identificada | Não |
| `[vetado]` | Vetada pelo Executivo | Não |
| `[em revisão]` | Status incerto, aguardando verificação | Não |

---

## Labels de proveniência

Registre como cada entrada foi confirmada:

| Proveniência | Significado |
|---|---|
| `busca` | Encontrado e verificado exclusivamente via busca web |
| `treinamento+busca` | Conhecimento da IA confirmado por busca web |
| `verificação manual` | Usuário verificou diretamente no site oficial |

---

## Tabela de políticas verificadas

<!-- Esta tabela começa vazia. A IA preencherá durante a Etapa 4.
     Cada linha representa uma política verificada e aprovada pelo usuário.
     Para adicionar uma nova linha: copie o modelo abaixo e preencha. -->

<!--
MODELO DE LINHA:
| N | SIGLA | Nome completo da política | Portaria GM/MS nº X/AAAA ou Lei nº X/AAAA | [status] | https://... | Descrição dos serviços/contextos cobertos | MM/AAAA | busca / treinamento+busca / verificação manual |
-->

| # | Sigla | Nome completo | Portaria / Lei | Status | URL oficial | Serviços / contextos que cobre | Última verificação | Proveniência |
|---|---|---|---|---|---|---|---|---|
| — | — | *Nenhuma política registrada. Serão adicionadas na Etapa 4.* | — | — | — | — | — | — |

---

## Observações por política

<!-- Registre aqui ressalvas para políticas com status [vigente — ver nota].
     Formato: **[Sigla] (linha #N):** descrição da ressalva -->

*Nenhuma observação registrada.*

---

## Histórico de alterações

| Data | Ação | Política afetada | Quem verificou |
|---|---|---|---|
| [DATA] | Catálogo criado | — | [usuário] |

---

*Para ver um exemplo de catálogo preenchido, consulte o projeto de referência em `../GIRASSOIS/PNS_GIRASSOIS_ANALISE/` — políticas mapeadas para uma UBS urbana de atenção primária.*

---

*Licença: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt) — livre para usar, compartilhar e adaptar, com atribuição e sob a mesma licença.*
