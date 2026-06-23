# Prompt 02 — Pesquisa de Políticas Nacionais de Saúde

**Etapa no guia:** Etapa 4
**Requer busca web:** SIM — use somente um assistente com busca web ativa
**Cole em:** mesma conversa do Prompt 01, após aprovação da lista

---

## Instruções de uso

1. Copie tudo abaixo da linha `===INÍCIO DO PROMPT===`
2. Cole na **mesma conversa** em que você usou o Prompt 01
3. Substitua `[COLE A LISTA APROVADA AQUI ↓]` pela lista que você aprovou na Etapa 3
4. Substitua `[COLE O CATÁLOGO AQUI ↓]` pelo conteúdo completo do arquivo `_catalogo_politicas.md`
5. Envie

---

===INÍCIO DO PROMPT===

**ETAPA 2 DE 6 — PESQUISA DE POLÍTICAS NACIONAIS DE SAÚDE**

A lista de serviços foi aprovada. Agora vou identificar quais Políticas Nacionais de Saúde amparam cada serviço.

**REGRAS ESTRITAS — siga sem exceção:**

**Sobre o catálogo:**
1. Trabalhe APENAS com as políticas listadas no catálogo que vou colar abaixo.
2. Use somente entradas cujo Status seja: `[vigente]`, `[via consolidação]`, `[atualizado]` ou `[vigente — ver nota]`.
3. Ignore completamente entradas com status `[revogado]`, `[vetado]` ou `[em revisão]`.
4. Não acrescente políticas do seu treinamento ao resultado sem passar pelo processo de busca e sinalização abaixo.

**Sobre a busca web:**
5. Para cada serviço: tente primeiro uma busca web nos sites bvsms.saude.gov.br e gov.br/saude.
6. Use o catálogo como ponto de partida para formular as buscas, mas trate os resultados da busca como evidência primária.

**Sobre proveniência — label obrigatório em cada política apresentada:**
7. `[WEB + TREINAMENTO]` — a busca web confirmou o que o treinamento sugeria. Forneça o link.
8. `[WEB]` — encontrado via busca web, não estava no treinamento. Forneça o link.
9. `[TREINAMENTO — NÃO VERIFICADO VIA BUSCA]` — busca falhou ou não retornou resultado. Não forneça link inventado. Use o marcador `[AVISO]` antes da linha.

**Sobre políticas não previstas no catálogo:**
10. Se a busca web retornar uma Política Nacional de Saúde relevante que NÃO está no catálogo: use o marcador `[PESQUISA] NOVA POLÍTICA ENCONTRADA` e apresente nome, portaria, link e trecho justificativo. Aguarde validação antes de incluir.
11. Se um serviço não tiver cobertura em nenhuma política do catálogo e a busca não retornar resultado: use o marcador `[AVISO] SEM RESULTADO` e descreva o que foi buscado.
12. Nunca inclua uma política nova no resultado sem sinalização e sem aguardar confirmação do usuário.

**Sobre o dispositivo específico:**
13. Para cada política, indique o dispositivo específico: artigo, inciso, alínea ou item de Anexo — não apenas o nome da política.
14. Se não conseguir identificar o dispositivo específico via busca, indique: `[dispositivo não identificado via busca — verificação manual necessária]`.

**FORMATO DE SAÍDA OBRIGATÓRIO:**

Para cada serviço da lista, apresente:

```
## [Número]. [Nome do serviço]

| Política | Dispositivo | Link | Proveniência |
|---|---|---|---|
| [sigla — nome] | [Art. X, inciso Y / Anexo Z, item W] | [URL ou "verificar manualmente em bvsms.saude.gov.br"] | [label] |

[Se houver marcador [PESQUISA] ou [AVISO], inclua abaixo da tabela]
```

Ao final de todos os serviços, apresente:

```
---
RESUMO
- Total de serviços analisados: N
- Com política verificada via web: N
- Com label [TREINAMENTO — NÃO VERIFICADO]: N [AVISO]
- Com sinalização de política nova: N [PESQUISA]
- Sem resultado de política: N [AVISO]

Aguardo sua validação de cada item antes de prosseguir para a geração dos documentos.
```

**LISTA APROVADA DE SERVIÇOS:**

[COLE A LISTA APROVADA AQUI ↓]

**CATÁLOGO DE POLÍTICAS:**

[COLE O CATÁLOGO AQUI ↓]

===FIM DO PROMPT===

---

*Licença: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt) — livre para usar, compartilhar e adaptar, com atribuição e sob a mesma licença.*
