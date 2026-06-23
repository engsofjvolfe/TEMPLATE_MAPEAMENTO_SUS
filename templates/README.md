# Mapeamento Normativo — [NOME DA INSTITUIÇÃO]

<!-- Este arquivo é gerado pela IA usando o Prompt 06.
     Não preencha manualmente — use este arquivo apenas como referência
     para entender o formato esperado.

     Para gerar este documento: use o arquivo prompts/06_gerar_readme.md -->

**[MUNICÍPIO-UF] · Verificação: [mês e ano]**

[DESCRIÇÃO DO PROJETO — 2 a 3 frases sobre o que este mapeamento é e o que faz]

---

## Índice

- [Por que este projeto existe](#readme-why)
- [Arquitetura dos documentos](#readme-arch)
- [Metodologia](#readme-metodologia)
- [Convenções de status](#readme-status)
- [Instrumentos mapeados](#readme-instrumentos)
- [Unidade documentada](#readme-unidade)

---

## <a id="readme-why"></a>Por que este projeto existe

[CONTEÚDO GERADO PELA IA]

---

## <a id="readme-arch"></a>Arquitetura dos documentos

```mermaid
graph LR
    R["relatorio.md\n(Observação de campo)"]
    PN["pratica_e_norma.md\n(Correlação prática e norma)"]
    POL["politicas_nacionais.md\n(Índice normativo)"]
    D["dispositivos.md\n(Textos primários)"]

    R -- origina --> PN
    R -- origina --> POL
    PN -- cita --> D
    POL -- cita --> D
    D -. retrolink .-> PN
    D -. retrolink .-> POL
```

| Arquivo | Papel | Lê antes de... |
|---|---|---|
| [`relatorio.md`](relatorio.md) | Observação de campo | Qualquer outro |
| [`pratica_e_norma.md`](pratica_e_norma.md) | Correlação entre ação observada e dispositivo | [`dispositivos.md`](dispositivos.md) |
| [`politicas_nacionais.md`](politicas_nacionais.md) | Índice por política | [`dispositivos.md`](dispositivos.md) |
| [`dispositivos.md`](dispositivos.md) | Textos primários completos | — |

---

## <a id="readme-metodologia"></a>Metodologia

[CONTEÚDO GERADO PELA IA — resumo das 3 fases do processo]

---

## <a id="readme-status"></a>Convenções de status dos instrumentos

| Símbolo | Significado |
|---|---|
| `[vigente]` | Portaria/lei em vigor na íntegra |
| `[via consolidação]` | Revogada por consolidação em 2017; conteúdo intacto e vinculante via PRC indicada |
| `[atualizado]` | Instrumento vigente com modificações posteriores indicadas |
| `[vigente — ver nota]` | Vigente, com ressalva sobre escopo ou aspecto específico |

---

## <a id="readme-instrumentos"></a>Instrumentos mapeados

| Instrumento | Status | Seção em dispositivos.md |
|---|---|---|
| [SIGLA] — [Portaria/Lei] | [status] | [dispositivos.md §1](dispositivos.md#dispositivos-sigla) |

<!-- A IA vai preencher esta tabela com todos os instrumentos mapeados -->

---

## <a id="readme-unidade"></a>Instituição documentada

**Nome:** [Nome completo da instituição]
**Tipo:** [ex.: UBS, CAPS, UPA, hospital, CEO, etc.]
**Endereço:** [endereço]
**Município:** [município, estado]
**Funcionamento:** [dias e horários]
**Clientela / população atendida:** [descrição]

---

*Verificação: [mês e ano] · Fonte principal: [bvsms.saude.gov.br](https://bvsms.saude.gov.br) e [gov.br/saude](https://www.gov.br/saude)*

*Licença: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt) — livre para usar, compartilhar e adaptar, com atribuição e sob a mesma licença.*
