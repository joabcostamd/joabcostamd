<!-- ================================================================== -->
<!-- ARQUIVO GERADO por claude-harness/kit/gerar_claude_md_app.py.       -->
<!-- Nao edite fora do bloco LOCAL: a proxima geracao reescreve o resto. -->
<!-- Saida DETERMINISTICA: sem data, sem hora, sem contador de maquina.  -->
<!-- ================================================================== -->

# joabcostamd

> ## 🎮 O que eu faço Sou médico oftalmologista, DJ de Tech House e desenvolvedor de software e jogos. Uso **inteligência artificial** (Claude Code) para criar ferramentas e jogos profissionais — unindo saúde, música, tecnologia e criatividade.

## Este projeto FAZ PARTE do harness -- mas nem toda regra dele e daqui

Ele esta em `apps/`, entao o harness governa: o `CLAUDE.md` acima e
gerado, o `.sota/continuity.md` e semeado, o `portao_docs.py` roda no
pre-commit e no fim de cada sessao, e o `.gitattributes` e cobrado.

O que **nao** vem junto sao as regras de **jogo**. Este projeto e
**de pilha nao identificada**, e o `CLAUDE.md` da raiz do ecossistema -- herdado
por proximidade de pasta -- fala de `agent_verify.gd`, `--headless`,
MCP godot-ai e custo de quadro a 60 Hz. **Nada disso existe aqui.**

Regra que nao se aplica e pior que regra nenhuma: ela parece
autoridade, e a sessao gasta tempo procurando um portao que nunca foi
instalado.

| do harness | vale aqui? |
|---|---|
| chave de API so em variavel de ambiente, nunca no repositorio | **sim**, sempre |
| `.gitattributes` com regra de fim de linha (duas maquinas) | **sim** |
| convencao de nome de repositorio (`CONVENCAO.md`) | **sim** |
| medir antes de afirmar; controle em toda medicao (M-1, M-3) | **sim**, e vale para qualquer codigo |
| **antes de verificar ou testar qualquer coisa, ver se isso já foi feito** (§4.11): o resultado que ainda vale se usa, com a data; chave vencida diz "não sei", e não "mudou" (leia o diff antes de refazer); rodada longa que repetiria o já medido, só com o sim do Joab; o teste mira só o que está sendo feito | **sim**, sempre |
| portao frio do Godot, `agent_verify.gd`, `.verify/` | **nao** |
| MCP godot-ai, editor aberto, regra 4.2 | **nao** |
| `.sota/continuity.md` -- onde paramos | **sim** |
| **CI do GitHub so quando o Joab manda** (D-0035): nenhum workflow em `push`, `pull_request` ou agenda, so `workflow_dispatch` (publicacao por tag fica); depois de enviar nao ha execucao para esperar, vale o teste local; rodar so antes de publicar ou a pedido | **sim**, sempre |
| `portao_docs.py` no pre-commit e no fim da sessao | **sim** |
| `CONCEITO.md` antes de codigo (regra 1) | **nao** — e regra de jogo |

O metodo esta em [`claude-harness/APRENDIZADOS.md`](../../claude-harness/APRENDIZADOS.md) e vale para todo codigo. As armadilhas de
Windows e PowerShell do `claude-harness/CLAUDE.md` tambem -- a maquina e a mesma.

## Contado dos arquivos

| o que | quanto |
|---|---|
| pilha | nao identificada |
| documentos `.md` | 4 |
| suites de teste | **nenhuma encontrada** |

Numero que muda a cada rodagem nao entra aqui: seria ruido no git, e as duas
maquinas passariam a conflitar por nada.

## Como rodar o teste

Pilha nao identificada, entao nao sei qual e o comando de teste aqui.
**Isso e `nao sei`, nao `nao tem`** (M-31). Escreva o comando no bloco
LOCAL abaixo.

## O que mora onde

| arquivo | o que guarda |
|---|---|
| `AGENTS.md` (este; o `CLAUDE.md` so o importa) | o que e verdade sobre o projeto + ponteiros. **Gerado** |
| `README.md` | o que o projeto e, para quem chega de fora |
| `.sota/continuity.md` | onde paramos e qual e a proxima acao |
| `claude-harness/APRENDIZADOS.md` | metodo (M-xx) — vale para TODO projeto |
| `claude-harness/CONVENCAO.md` | nome de repositorio e estrutura interna |

Licao que serve para outro projeto vai para o `APRENDIZADOS.md` do harness,
nunca para ca: aqui ela ficaria presa neste repositorio.

---

<!-- LOCAL:INICIO -->

## 10. Notas so deste jogo

> **Migrado do `CLAUDE.md` que existia aqui, escrito a mao.** O gerador nao
> apaga texto de gente: passou o arquivo antigo inteiro para dentro do bloco
> local, que ele nunca reescreve. Revise -- parte disto pode ja estar dita, e
> melhor, nas secoes geradas acima; o que sobreviver a revisao fica aqui.

# Este repositório é o perfil do GitHub. Só isso.

`joabcostamd/joabcostamd` é o repositório especial cujo `README.md` vira a página
que aparece em **github.com/joabcostamd**. Ele não guarda código.

## Não coloque nada aqui

Se você está com um arquivo na mão e não sabe onde botar, **não é aqui**:

| O que é | Onde mora |
|---|---|
| um jogo | repositório próprio, `game-<nome>` |
| um app | repositório próprio, `app-<nome>` |
| régua, ferramenta, skill, modelo de projeto | `claude-harness` |
| estudo, protótipo, pesquisa | `claude-harness` |

Este repositório já foi depósito uma vez: jogos, régua, ferramentas e perfil no mesmo
lugar. Cada jogo acabou com duas cópias, e a daqui envelheceu sem ninguém notar — o
`picross` daqui tinha 148 arquivos enquanto o `game-picross` já tinha 443.

## O que pode mudar aqui

- `README.md` — o perfil público
- `PORTFOLIO.md` — o que existe e em que estado

Texto, e só. Sem Godot, sem CI, sem script.

<!-- LOCAL:FIM -->
