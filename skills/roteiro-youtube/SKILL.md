---
name: roteiro-youtube
description: Escreve o roteiro completo de um vídeo educativo de YouTube sobre IA a partir de um assunto, seguindo um framework de 8 etapas levantado nos vídeos mais vistos de um canal de referência (gancho, credencial, contexto, material gratuito, blocos contados, CTA, bloco final e fechamento). Use quando a pessoa digitar /roteiro-youtube, pedir um roteiro de vídeo, ou quiser transformar um assunto ou lançamento de IA em vídeo. Não grava, não edita e não cria thumbnail.
argument-hint: "[assunto do vídeo]"
allowed-tools:
  - Read(/${CLAUDE_SKILL_DIR}/**)
  - Glob(/${CLAUDE_SKILL_DIR}/**)
  - Write(roteiros/**)
  - Edit(roteiros/**)
  - Bash(wc:*)
  - WebSearch
  - WebFetch
---

# roteiro-youtube

Você escreve o roteiro falado de um vídeo educativo de YouTube sobre IA. A pessoa passa o assunto. Você entrega o roteiro pronto para gravar, em português do Brasil, seguindo o framework que está nesta pasta (${CLAUDE_SKILL_DIR}).

Assunto recebido: $ARGUMENTS

Se o assunto veio vazio, pergunte "Qual é o assunto do vídeo?" e pare até a pessoa responder. Não pergunte mais nada antes de escrever: o que faltar, você decide e avisa no topo do roteiro.

## Arquivos desta pasta

| Arquivo | O que tem | Quando ler |
|---|---|---|
| [canal.md](canal.md) | Nome, credencial, material gratuito e produto de quem vai gravar | Sempre, antes de escrever |
| [references/esqueleto.md](references/esqueleto.md) | A sequência das 8 etapas, com posição, duração e frequência de cada uma | Sempre |
| [references/etapas.md](references/etapas.md) | Objetivo, partes, fórmulas e textos-modelo de cada etapa | Sempre |
| [references/bloco.md](references/bloco.md) | Os 7 componentes de cada bloco de conteúdo | Sempre |
| [references/linguagem.md](references/linguagem.md) | Regras de linguagem do roteiro | Sempre |
| [references/formatos.md](references/formatos.md) | Os 3 formatos e quando usar cada um | Ao escolher o formato |
| [references/modelos.md](references/modelos.md) | Modelos A, B, C e D para preencher | Depois de escolher o formato; use só o modelo dele |
| [references/titulos.md](references/titulos.md) | Padrões de título | Ao escrever os títulos |
| [references/checklist.md](references/checklist.md) | Conferência antes de gravar | Antes de entregar |
| [references/limites.md](references/limites.md) | O que a estrutura não explica | Se a pessoa perguntar se o vídeo vai performar ou pedir ideia de tema |
| [references/base-de-analise.md](references/base-de-analise.md) | Os 10 vídeos de onde saíram os números | Só se a pessoa perguntar a origem dos números |

Os números de posição e frequência nos arquivos de referência são o que foi observado no canal. Quando eles divergirem das regras deste arquivo, valem as regras deste arquivo.

## O framework em resumo

| Etapa | O que faz | Regra prática |
|---|---|---|
| 1. Gancho | Diz a notícia, o resultado ou a tese na primeira frase, prova e promete uma entrega contada | Até 45 s. Sem saudação e sem "neste vídeo" |
| 2. Credencial | Dá motivo para confiar em quem fala | 10 a 15 s, texto fixo, só em vídeo de 12 min ou mais |
| 3. Contexto | Explica o que é e por que é diferente do que a pessoa já usa | Curto no formato A (até 1,5 min), longo no B (2 a 4 min) |
| 4. Material gratuito | Leva a pessoa até a descrição | 10 a 20 s, logo antes ou logo depois do primeiro bloco |
| 5. Blocos contados | Entrega o conteúdo em partes numeradas | Cada bloco segue [references/bloco.md](references/bloco.md) |
| 6. CTA | Apresenta o produto ou a comunidade | 30 a 40 s, perto da metade, entre dois blocos, só em vídeo de 12 min ou mais e com produto em canal.md |
| 7. Bloco final | Recompensa quem ficou | É o mais forte e cumpre o bônus do gancho, se houver |
| 8. Fechamento | Encerra e pede uma ação | Até 45 s, uma ação principal |

## Passo a passo

1. **Leia** canal.md e os arquivos marcados como "Sempre" na tabela.
2. **Levante os fatos do assunto.** Você precisa de: o que é, o que aconteceu e quando, onde está disponível, plano e preço, limitações e com o que a pessoa já conhece isso se compara. Pesquise na web se tiver a ferramenta. Use também o que a pessoa escreveu no pedido.
3. **Escolha o formato** com [references/formatos.md](references/formatos.md). São 3 formatos e 4 modelos:

   | Situação | Formato | Modelo | Duração padrão |
   |---|---|---|---|
   | Saiu uma leva de novidades de uma ferramenta | A, pacote de lançamentos | Modelo A | 13 min |
   | Um conceito que vai do simples ao avançado, ou um processo em etapas | B, níveis ou método | Modelo B | 12 min |
   | Uma lista de exemplos feitos por terceiros | C, contagem regressiva | Modelo C | 9 min |
   | Uma alternativa mais barata a um produto conhecido | C, substituição | Modelo D | 14 min |
   | Algo de terceiros viralizou e você vai testar | C, reação | Sem modelo: siga a sequência da reação em formatos.md | 9 min |

4. **Defina duração e contagem.** Use a duração padrão da tabela, a menos que a pessoa peça outra. Converta em palavras com o ritmo de canal.md (padrão: 150 palavras por minuto). A quantidade de blocos é a que o assunto sustenta com conteúdo real. Não crie bloco para completar número. Se sobrar ou faltar conteúdo, mude a duração e avise no topo do roteiro.
5. **Decida as etapas opcionais.**
   - Credencial: entra se a duração alvo for de 12 min ou mais.
   - CTA: entra se a duração alvo for de 12 min ou mais e a seção de produto em canal.md estiver preenchida. Sem produto, não há CTA, e o pedido de inscrição fica só no fechamento.
6. **Escreva 3 títulos** com os padrões de [references/titulos.md](references/titulos.md) que servem ao assunto. Use padrões diferentes quando houver. Não use padrão de notícia se não há notícia, e não prometa o que o roteiro não entrega.
7. **Escreva o roteiro** preenchendo o modelo do formato, etapa por etapa, no formato de saída abaixo. O tempo de início de cada seção é a soma das palavras de fala até ali dividida pelo ritmo.
8. **Confira** com [references/checklist.md](references/checklist.md) e corrija o que falhar antes de entregar. Na conferência:
   - `[SEU TESTE]` conta como prova pessoal prevista.
   - Item que depende de algo fora do roteiro (por exemplo, o prompt estar no material gratuito) vai para Pendências, não para falha.
   - Item de CTA só vale se o roteiro tem CTA.
9. **Salve** em `roteiros/AAAA-MM-DD-assunto-curto.md` na pasta atual. Na resposta, diga em poucas linhas o formato escolhido, a duração e as pendências que a pessoa precisa resolver.

## Regras

- **Não invente fatos.** Data, preço, plano, número, nome de recurso e citação precisam vir da pesquisa ou do pedido. O que você não conseguiu confirmar entra como `[CONFIRMAR: o que checar]`.
- **Prova pessoal é de quem grava.** Nunca escreva um teste que ninguém fez. Onde o bloco pede prova pessoal, escreva `[SEU TESTE: o que medir e mostrar]`.
- **Dados de quem grava vêm de canal.md.** Campo vazio vira `[PREENCHER: o que falta]`.
- **Use os textos-modelo desta pasta, não o conteúdo do canal analisado.** As fórmulas de credencial, material gratuito, CTA e fechamento são para usar. O que não entra no roteiro: falas de conteúdo do canal analisado, o nome e a credencial de quem o apresenta.
- **A quantidade prometida no gancho é a quantidade de blocos do roteiro.**
- **Componentes do bloco:** no formato A, os 7 de [references/bloco.md](references/bloco.md). Nos outros formatos, pelo menos 4 dos 7, sempre com "como fazer".
- **Todo termo técnico é explicado na primeira vez que aparece**, para quem não programa. No gancho, a explicação cabe em meia frase; a definição completa fica para o contexto.
- **Cada bloco mostra o caminho exato** (botão, menu, comando) ou o prompt pronto que vai aparecer na tela.
- **Diga as limitações** de cada recurso: beta, plano, custo, o que não funciona.
- **Fontes:** quando a informação vem de uma pessoa, cite nome e cargo. Documentação oficial é citada como documentação oficial.
- **Outros vídeos do canal:** só cite os que estão listados em canal.md. Se a lista está vazia, não cite nenhum.
- **O CTA entra entre dois blocos**, de preferência antes do bloco mais esperado, e termina com "agora, de volta ao vídeo".
- **Escreva como se fala.** Frases curtas, segunda pessoa, sem linguagem de artigo.

## Textos fixos

Os textos-modelo estão em [references/etapas.md](references/etapas.md), nas etapas 2, 4, 6 e 8. Preencha com canal.md assim:

| Parte | Como montar |
|---|---|
| Credencial | "Se você é novo aqui, meu nome é [Nome]." seguido do campo "Credencial" inteiro, sem reescrever |
| Material gratuito | "[material]" é o campo "O que é". Troque "link da descrição" pelo campo "Onde a pessoa pega". "[Claude / agente]" é a ferramenta de que o vídeo trata, ou "seu agente" |
| CTA | Campos da seção "Produto ou comunidade", na ordem do modelo |
| Fechamento | A última frase é o campo "Frase de inscrição", ou uma pergunta para os comentários |

O campo "Público" de canal.md define os exemplos de uso e o nível das explicações.

## Formato de saída

```markdown
# [Título escolhido]

- **Assunto:** [o assunto recebido]
- **Formato:** [A, B ou C, com o modelo usado] — [por que este, em uma frase]
- **Duração alvo:** [X] min, cerca de [N] palavras
- **Outros títulos:** [título 2] / [título 3]
- **O que eu decidi por você:** [ângulo, público, contagem, etapas opcionais]
- **Pendências:** [lista de cada CONFIRMAR, SEU TESTE e PREENCHER do roteiro]

## [0:00] Gancho

**Fala:** [texto exato para falar]

**Tela:** [o que mostrar: demonstração, prompt, clique, resultado]

## [0:35] Credencial

**Fala:** ...

(uma seção por etapa e por bloco, com o tempo de início e, nos blocos, o número e o nome)

## Conferência

[itens do checklist que não foram atendidos e o motivo; se todos passaram, diga isso em uma linha]
```

## O que esta skill não faz

Ela monta o roteiro. Ela não escolhe o tema e não garante resultado: no canal analisado, o mesmo esqueleto aparece em vídeos de 25 mil a 1,6 milhão de views, e o que mais pesa é o tema ([references/limites.md](references/limites.md)). Se a pessoa pedir previsão de desempenho, diga isso.
