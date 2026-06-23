# Como usar os prompts

## O que é um prompt

Um prompt é um texto que você cola em um assistente de IA para instruí-lo a fazer algo de uma maneira específica. Em vez de você explicar o que quer a cada vez, o prompt já traz todas as instruções prontas.

## Como usar

1. Abra o arquivo do prompt que você precisa (ex.: `01_enumerar_servicos.md`)
2. Selecione todo o conteúdo (Ctrl+A no Windows, Cmd+A no Mac)
3. Copie (Ctrl+C)
4. Abra a conversa com o assistente de IA
5. Cole (Ctrl+V)
6. Nos lugares marcados com `[COLE AQUI ↓]`, substitua esse texto pelo conteúdo pedido
7. Envie a mensagem

## Qual assistente de IA usar

Use qualquer assistente de IA com acesso à busca na web ativada.

O Prompt 02 (pesquisa de políticas) **exige** que o assistente tenha acesso à busca na web. Sem essa função, a IA não consegue verificar se as políticas estão vigentes nos sites oficiais e vai depender apenas do seu treinamento — o que reduz a confiabilidade do resultado.

Verifique na interface do assistente que você usa se a função de busca na web está disponível e ativa antes de iniciar a Etapa 4.

## Onde continuar a conversa

Os prompts 01 e 02 devem ser usados **na mesma conversa**, em sequência. A IA precisa do contexto das etapas anteriores para gerar os documentos corretamente.

Os prompts 03 a 06 também devem ser usados **na mesma conversa**, após a validação da Etapa 5.

## O que fazer se a IA ignorar as instruções do prompt

Isso pode acontecer. Se a IA não seguir o formato ou as regras estipuladas:
1. Diga: "Por favor, releia as regras do prompt e siga o formato pedido."
2. Se persistir, inicie uma nova conversa e cole o prompt novamente.

## Lista de prompts disponíveis

| Arquivo | Etapa no guia | O que faz |
|---|---|---|
| [01_enumerar_servicos.md](01_enumerar_servicos.md) | Etapa 2 | IA lista todos os serviços do relatório |
| [02_pesquisar_politicas.md](02_pesquisar_politicas.md) | Etapa 4 | IA pesquisa políticas com busca web + labels |
| [03_gerar_pratica_e_norma.md](03_gerar_pratica_e_norma.md) | Etapa 6a | IA gera o documento pratica_e_norma.md |
| [04_gerar_politicas_nacionais.md](04_gerar_politicas_nacionais.md) | Etapa 6b | IA gera o documento politicas_nacionais.md |
| [05_gerar_dispositivos.md](05_gerar_dispositivos.md) | Etapa 6c | IA gera o documento dispositivos.md |
| [06_gerar_readme.md](06_gerar_readme.md) | Etapa 6d | IA gera o README do projeto |

---

*Versão: 1.0 · Junho de 2026*

*Licença: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt) — livre para usar, compartilhar e adaptar, com atribuição e sob a mesma licença.*
