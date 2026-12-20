# youtube-content-framework

Framework de roteiro para vídeos educativos de IA no YouTube, e uma skill do Claude Code que escreve o roteiro a partir de um assunto.

O framework foi levantado nos 10 vídeos mais vistos de um canal de referência sobre IA (dados de 20/12/2026) e conferido contra as legendas e os capítulos de cada vídeo. Ele descreve a estrutura dos roteiros: gancho, credencial, contexto, material gratuito, blocos contados, CTA, bloco final e fechamento.

## O que tem aqui

| Caminho | O que é |
|---|---|
| `framework-roteiro.html` | O framework completo em uma página, para ler no navegador |
| `skills/roteiro-youtube/SKILL.md` | A skill: o que fazer, passo a passo, regras e formato de saída |
| `skills/roteiro-youtube/canal.md` | Perfil de quem grava (nome, credencial, material gratuito, produto). Vem em branco |
| `skills/roteiro-youtube/references/` | O framework em markdown, um arquivo por parte |

## Instalar a skill

Copie a pasta da skill para as skills do Claude Code:

```bash
cp -r skills/roteiro-youtube ~/.claude/skills/
```

Depois preencha `~/.claude/skills/roteiro-youtube/canal.md`. Campo vazio vira um marcador `[PREENCHER]` no roteiro.

## Usar

No Claude Code:

```text
/roteiro-youtube o assunto do vídeo
```

A skill escolhe o formato, escreve três títulos e o roteiro com fala e tela para cada trecho, confere com o checklist e salva em `roteiros/AAAA-MM-DD-assunto.md` na pasta atual.

O roteiro sai com três tipos de marcador para você resolver antes de gravar:

- `[PREENCHER]`: dado seu que falta no `canal.md`.
- `[CONFIRMAR]`: fato que a pesquisa não confirmou.
- `[SEU TESTE]`: prova pessoal que só você pode fazer e medir.

## Limites

O framework resolve a montagem do roteiro. Ele não escolhe o tema e não garante resultado: no canal analisado, o mesmo esqueleto aparece em vídeos de 25 mil a 1,6 milhão de views, e o que mais pesa é o tema. Os detalhes estão em `skills/roteiro-youtube/references/limites.md`.

Os exemplos citados nos arquivos são resumos, não trechos literais dos vídeos.
