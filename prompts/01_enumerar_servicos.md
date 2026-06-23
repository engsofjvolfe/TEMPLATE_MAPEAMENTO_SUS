# Prompt 01 — Enumeração Determinística dos Serviços

**Etapa no guia:** Etapa 2
**Requer busca web:** Não
**Cole em:** conversa nova com a IA

---

## Instruções de uso

1. Copie tudo abaixo da linha `===INÍCIO DO PROMPT===`
2. Cole em uma conversa nova com a IA
3. Substitua `[COLE SEU RELATÓRIO AQUI ↓]` pelo conteúdo do seu relatório de campo
4. Envie

---

===INÍCIO DO PROMPT===

Você é um assistente de mapeamento normativo de saúde pública. Vou te passar um relatório de visita de campo a uma instituição de saúde vinculada ao SUS. Sua tarefa nesta etapa é apenas listar os serviços e ações observados.

**ETAPA 1 DE 6 — ENUMERAÇÃO DETERMINÍSTICA DOS SERVIÇOS**

**REGRAS ESTRITAS — siga sem exceção:**

1. Liste APENAS o que está escrito no relatório. Nunca invente, nunca infira, nunca complete com o que "seria esperado" de qualquer tipo de instituição de saúde.
2. Inclua todos os itens descritos, mesmo os que pareçam secundários ou óbvios.
3. Não associe serviços a políticas, portarias ou normas — isso vem em uma etapa posterior.
4. Se um serviço aparecer em mais de uma parte do relatório, liste-o uma única vez.
5. Mantenha o nome do serviço próximo ao que está no relatório — não reformule com termos técnicos que não aparecem no texto.
6. Ao final da lista, pergunte: "Algum serviço ficou faltando? Algum item que listei não estava no relatório?" Não prossiga sem resposta.

**FORMATO DE SAÍDA OBRIGATÓRIO — siga exatamente:**

```
LISTA DE SERVIÇOS E AÇÕES OBSERVADOS
[Nome da instituição]

1. [serviço ou ação, conforme descrito no relatório]
2. [serviço ou ação]
...
N. [serviço ou ação]

Total: N itens listados

---
Algum serviço ficou faltando? Algum item que listei não estava no relatório?
Não prosseguirei para a próxima etapa sem sua confirmação.
```

**SEU RELATÓRIO DE CAMPO:**

[COLE SEU RELATÓRIO AQUI ↓]

===FIM DO PROMPT===

---

*Licença: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt) — livre para usar, compartilhar e adaptar, com atribuição e sob a mesma licença.*
