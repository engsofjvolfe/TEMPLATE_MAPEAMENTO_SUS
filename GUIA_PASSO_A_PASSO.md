# Guia Passo a Passo — Mapeamento Normativo de Instituição de Saúde

**Para quem é este guia:** qualquer pessoa que fez ou vai fazer uma visita de campo a uma instituição de saúde vinculada ao SUS — UBS, CAPS, UPA, hospital, CEO, SAMU, ambulatório especializado, ou qualquer outro ponto da Rede de Atenção à Saúde — e quer identificar quais políticas nacionais amparam os serviços que ela oferece.

**Você não precisa de:**
- Conhecimento de informática além de copiar-colar texto
- Conhecimento de direito ou de políticas de saúde
- Programas especiais instalados no computador

**Você vai precisar de:**
- O relatório da sua visita de campo (pode ser em Word, Google Docs ou qualquer editor de texto)
- Acesso a um assistente de IA com a função de busca na web ativada
- Este conjunto de arquivos

---

## Visão geral do processo

```
Etapa 1  →  Etapa 2  →  Etapa 3  →  Etapa 4  →  Etapa 5  →  Etapa 6
Escrever    IA lista    Você        IA pesquisa  Você        IA gera os
o relatório  serviços   confere     políticas    confere     documentos
             (Prompt 1) a lista     (Prompt 2)   cada link   (Prompts 3-6)
```

Nas Etapas 3 e 5 você não usa a IA — você confere o que ela fez. Isso é fundamental: a IA pode errar, e você é quem decide se o resultado está correto.

---

## Etapa 1 — Escreva o relatório de visita de campo

**O que fazer:** escreva (ou ajuste) seu relatório de visita de campo usando o modelo disponível em [templates/relatorio.md](templates/relatorio.md).

**Regra importante:** o relatório deve ser **descritivo** — conte o que você viu, sem citar políticas ou normas. A associação com as políticas será feita pela IA nas etapas seguintes.

Exemplo do que escrever:
> "A instituição oferece consultas de segunda a sexta-feira. Na recepção, há um mural com o calendário de vacinação. A sala de espera tem capacidade para cerca de 20 pessoas."

Exemplo do que **não** escrever no relatório:
> ~~"A instituição oferece vacinação conforme previsto pelo PNI (Lei 6.259/1975)."~~

Quando o relatório estiver pronto, salve-o. Você vai precisar do texto na próxima etapa.

---

## Etapa 2 — Peça à IA que liste os serviços (Coleta determinística)

**O que você vai fazer:** copiar um prompt pronto e colar na IA junto com o seu relatório.

**O que a IA vai fazer:** ler o relatório e listar todos os serviços e ações observados, um a um, sem omissão.

**Como fazer:**
1. Abra o arquivo [prompts/01_enumerar_servicos.md](prompts/01_enumerar_servicos.md)
2. Copie todo o conteúdo do arquivo (Ctrl+A, depois Ctrl+C)
3. Abra uma conversa nova com o assistente de IA
4. Cole o conteúdo copiado (Ctrl+V)
5. No lugar indicado por `[COLE SEU RELATÓRIO AQUI ↓]`, apague esse texto e cole o seu relatório
6. Envie a mensagem

A IA vai responder com uma lista numerada de todos os serviços.

---

## Etapa 3 — Confira a lista e aprove

**O que você vai fazer:** ler a lista que a IA gerou e verificar se está correta.

**Use o checklist:** abra [CHECKLIST_VALIDACAO.md](CHECKLIST_VALIDACAO.md), seção "Checklist 1".

Responda cada pergunta do checklist:
- Se algo ficou faltando: diga à IA o que está faltando e peça para adicionar
- Se algo foi incluído indevidamente: diga à IA o que remover
- Se a lista estiver correta: diga à IA "Lista aprovada. Pode prosseguir."

**Não avance para a Etapa 4 sem aprovar a lista.**

---

## Etapa 4 — Peça à IA que pesquise as políticas nacionais

**O que você vai fazer:** copiar um segundo prompt e colar na IA, junto com a lista aprovada e o catálogo de políticas.

**O que a IA vai fazer:** para cada serviço da lista, identificar quais Políticas Nacionais de Saúde se aplicam — buscando na web e verificando nos sites oficiais.

**Importante:** a IA vai indicar a origem de cada informação:
- `[WEB + TREINAMENTO]` — encontrou na web e confirmou com o que sabe
- `[WEB]` — encontrou somente na web
- `[TREINAMENTO — NÃO VERIFICADO VIA BUSCA]` — sabe mas não achou na web (marcado com `[AVISO]`)

**Como fazer:**
1. Abra o arquivo [prompts/02_pesquisar_politicas.md](prompts/02_pesquisar_politicas.md)
2. Copie todo o conteúdo
3. Continue na mesma conversa com a IA (não abra uma nova)
4. Cole o conteúdo
5. No lugar indicado por `[COLE A LISTA APROVADA AQUI ↓]`, cole a lista que você aprovou na Etapa 3
6. No lugar indicado por `[COLE O CATÁLOGO AQUI ↓]`, cole o conteúdo inteiro do arquivo [_catalogo_politicas.md](_catalogo_politicas.md)
7. Envie a mensagem

A IA vai responder com uma tabela mostrando cada serviço, a política correspondente, o link para o texto oficial e o label de origem.

---

## Etapa 5 — Confira cada política e aprove

**O que você vai fazer:** verificar cada link e cada dispositivo que a IA apresentou.

**Use o checklist:** abra [CHECKLIST_VALIDACAO.md](CHECKLIST_VALIDACAO.md), seção "Checklist 2".

Para cada item da tabela que a IA gerou:
1. Clique no link
2. Confirme se o texto que aparece é o mesmo que a IA citou
3. Confirme se faz sentido para o serviço em questão

Para os itens marcados `[TREINAMENTO — NÃO VERIFICADO VIA BUSCA]` (aparecem com `[AVISO]`):
- Acesse bvsms.saude.gov.br
- Busque o nome da política na caixa de busca do site
- Verifique se o texto existe
- Se confirmar: diga à IA "Confirmado manualmente. Link: [cole o link aqui]."
- Se não confirmar: diga à IA "Não confirmado. Remova este item."

Para os marcadores `[PESQUISA]` de política nova encontrada pela IA:
- Abra o link que a IA forneceu
- Leia o trecho indicado
- Decida: é pertinente? Se sim, diga à IA para adicionar ao catálogo.
- Atualize o arquivo [_catalogo_politicas.md](_catalogo_politicas.md) com a nova entrada.

Quando tudo estiver verificado, diga à IA: "Validação concluída. Pode prosseguir para a geração dos documentos."

**Não avance para a Etapa 6 sem concluir a validação.**

---

## Etapa 6 — Peça à IA que gere os documentos

Agora que a lista de serviços e a ancoragem normativa foram aprovadas, a IA vai gerar os documentos analíticos. Faça um de cada vez, nesta ordem:

### 6a — Prática e Norma

1. Abra [prompts/03_gerar_pratica_e_norma.md](prompts/03_gerar_pratica_e_norma.md)
2. Copie e cole na conversa com a IA
3. Aguarde a IA gerar o documento completo
4. Copie o resultado e salve como `pratica_e_norma.md` na pasta do seu projeto

### 6b — Políticas Nacionais

1. Abra [prompts/04_gerar_politicas_nacionais.md](prompts/04_gerar_politicas_nacionais.md)
2. Copie e cole na mesma conversa
3. Salve o resultado como `politicas_nacionais.md`

### 6c — Dispositivos Legais

1. Abra [prompts/05_gerar_dispositivos.md](prompts/05_gerar_dispositivos.md)
2. Copie e cole na mesma conversa
3. Salve o resultado como `dispositivos.md`

### 6d — README do projeto

1. Abra [prompts/06_gerar_readme.md](prompts/06_gerar_readme.md)
2. Copie e cole na mesma conversa
3. Salve o resultado como `README.md`

---

## Como salvar os documentos gerados

Os documentos são arquivos de texto simples com extensão `.md` (Markdown). Você pode:

- Criar uma pasta com o nome da instituição no seu computador
- Criar um arquivo de texto (`.txt`) para cada documento
- Colar o conteúdo gerado pela IA
- Salvar — se quiser que o arquivo seja `.md`, troque a extensão ao salvar

Se você usa GitHub ou outra plataforma de repositórios, pode criar um repositório e subir os arquivos lá para que outras pessoas acessem.

---

## Exemplo completo já pronto

Quer ver como fica o resultado final? Consulte o projeto da UBS Lázaro Moreno:

**Pasta:** `../GIRASSOIS/PNS_GIRASSOIS_ANALISE/`

Esse projeto foi feito com o mesmo processo descrito neste guia e pode ser usado como referência para entender como devem ficar os documentos gerados.

---

## Como atualizar quando uma portaria mudar

1. Abra [_catalogo_politicas.md](_catalogo_politicas.md)
2. Encontre a política alterada
3. Atualize os campos Portaria/Lei, URL, Status e Última verificação
4. Se a política foi revogada: mude Status para `[revogado — DD/MM/AAAA]`
5. Se foi substituída por outra: adicione a nova política como uma linha nova

Os prompts leem o catálogo dinamicamente — você não precisa alterar nenhum prompt.

---

## Dúvidas frequentes

**Qual assistente de IA devo usar?**
Qualquer um que tenha acesso à busca na web ativada. O Prompt 02 depende de busca web para funcionar corretamente. Verifique na interface do assistente se essa função está disponível antes de iniciar a Etapa 4.

**O que fazer se a IA não conseguir abrir um link?**
A IA pode ter limitações para acessar determinados sites. Quando isso acontecer, ela vai indicar `[TREINAMENTO — NÃO VERIFICADO VIA BUSCA]`. Nesse caso, você faz a verificação manual (ver Etapa 5).

**Posso fazer a análise de mais de uma instituição?**
Sim. Crie uma pasta separada para cada instituição e siga o processo desde o início. O catálogo de políticas pode ser compartilhado entre projetos — políticas já verificadas não precisam ser pesquisadas novamente.

**Os documentos gerados têm validade legal?**
Não. Este processo é uma ferramenta de estudo e documentação, não um parecer jurídico ou sanitário.

**Quanto tempo os documentos ficam válidos?**
Enquanto as portarias e leis citadas estiverem vigentes. Recomenda-se reverificar os status do catálogo ao usar análises com mais de um ano.

---

*Versão: 1.0 · Junho de 2026*

*Licença: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt) — livre para usar, compartilhar e adaptar, com atribuição e sob a mesma licença.*
