# Prompt 05 — Gerar dispositivos.md

**Etapa no guia:** Etapa 6c
**Requer busca web:** Não (os links já foram verificados)
**Cole em:** mesma conversa, após salvar os documentos das Etapas 6a e 6b

---

## Instruções de uso

1. Salve os documentos das Etapas 6a e 6b antes de continuar
2. Copie tudo abaixo da linha `===INÍCIO DO PROMPT===`
3. Cole na mesma conversa
4. Envie
5. Salve o resultado como `dispositivos.md`

---

===INÍCIO DO PROMPT===

**ETAPA 5 DE 6 — GERAÇÃO DO DOCUMENTO: dispositivos.md**

Gere agora o documento `dispositivos.md` — o repositório de textos primários. Este é o documento que centraliza todos os textos legais, evitando duplicação (princípio DRY).

**REGRAS ESTRITAS:**

1. Inclua apenas os dispositivos que foram validados nesta conversa.
2. Para cada dispositivo, transcreva o texto exato conforme verificado — não parafraseie.
3. Se o texto exato não foi obtido via busca web nesta conversa, indique: `[texto não obtido via busca — verificar e transcrever manualmente em: URL]`.
4. Cada dispositivo deve ter uma âncora HTML no formato `<a id="sigla-art-numero"></a>` para que os outros documentos possam linkar.
5. Cada seção de política deve ter retrolinks para `pratica_e_norma.md` e `politicas_nacionais.md`.
6. Registre a data de verificação e o link da fonte para cada dispositivo.

**ESTRUTURA OBRIGATÓRIA DO DOCUMENTO:**

```markdown
# Dispositivos Legais — [Nome da instituição]

**[Município-UF] · Verificação: [mês e ano]**

[Navegação: links para os outros documentos do projeto]

---

## Sumário

| # | Instrumento | Status | Âncora |
|---|---|---|---|
| 1 | [Nome] — [Portaria/Lei] | [status] | [link para seção] |

---

## <a id="dispositivos-[sigla]"></a>§1 [Sigla] — [Nome completo]

**Instrumento:** [Portaria/Lei]
**Status:** [status]
**Fonte oficial:** [URL]
**Referências no projeto:** [pratica_e_norma.md §X] · [politicas_nacionais.md §Y]

---

### <a id="[sigla]-art[numero]"></a>[Art. X — Título ou tema]

> [Transcrição exata do texto legal]

*Trecho verificado em: [URL] · [mês e ano]*

[repetir para cada dispositivo da política]

[repetir para cada política]

---
*Verificação: [mês e ano] · Fonte principal: bvsms.saude.gov.br e gov.br/saude*
```

Gere o documento completo agora.

===FIM DO PROMPT===

---

*Licença: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt) — livre para usar, compartilhar e adaptar, com atribuição e sob a mesma licença.*
