# x360-boilerplate: conhecimento e modelo para recompilação estática de Xbox 360

Criado em 22/12/2026, análogo ao `../ps1-boilerplate/`. **Fase de pesquisa: nada foi instalado, compilado nem testado.** Guarda a pesquisa inicial (ferramentas, desempenho, problemas conhecidos, fontes). Patches, scripts e template entram quando houver um primeiro projeto.

## Por onde começar
0. **`CLAUDE.md`**: regras para trabalhar aqui.
1. **`docs/02-diagnostico-antes-do-recomp.md`**: o primeiro passo, que é descobrir no Xenia se o gargalo é a CPU, a GPU, o barramento ou o próprio jogo.
2. **`PROMPT.md`** (rascunho): etapa 1 de um jogo novo, só leitura e planejamento.
3. **`CHECKLIST.md`**: o passo a passo marcável.

## Estrutura
| Pasta / arquivo | Conteúdo |
|---|---|
| `docs/README.md` | índice de `docs/` |
| `docs/01-estrategia-e-ferramentas.md` | ferramentas (ReXGlue v0.15, XenonRecomp, XenosRecomp, 360tools, Xenia), requisitos de build, fluxo, os dois níveis de recomp |
| `docs/02-diagnostico-antes-do-recomp.md` | testes no Xenia Canary para decidir se vale o recomp |
| `docs/03-desempenho.md` | fps baixo e travadas: tipos A/B/C, configurações do Xenia e do ReXGlue, técnicas dos ports, contornos para a máquina modesta |
| `docs/05-problemas-conhecidos.md` | problemas de build, codegen, execução e Xenia com a solução e a fonte |
| `docs/08-lacunas.md` | o que ainda não se sabe |
| `docs/ambiente/1-maquina-4700s.md` | a máquina Windows (AMD 4700S, 16 GB, RX 6600) e os limites dela para o 360 |
| `docs/referencia/fontes.md` | todas as fontes consultadas, por assunto |
| `docs/notas/` | **local, fora do git**: notas pessoais (jogos candidatos, experiências do usuário) |

## Diferença principal para o PS1
No PS1, o recomp tira a emulação da CPU e o resto do hardware é simples. No 360, o ReXGlue puro (nível 1) tira a emulação da CPU, mas **a GPU continua sendo a do Xenia** (EDRAM, resolves, cópias entre GPU e CPU). Para tirar o custo da GPU é preciso um renderizador próprio (nível 2, como Unleashed e NG2), um trabalho bem maior. Ver `docs/01` e `docs/03`.

Nada aqui contém conteúdo de disco, executável (`.xex`) nem chaves. Uso pessoal e não comercial.
