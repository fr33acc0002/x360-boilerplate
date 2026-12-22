# CLAUDE.md (x360-boilerplate)

Este arquivo orienta o Claude Code quando trabalha **dentro de `x360-boilerplate/`**. Complementa `../CLAUDE.md` (regras do usuário). Responder em português.

## O que é esta pasta
Base de conhecimento para recompilação estática de jogos de Xbox 360, análoga ao `../ps1-boilerplate/`. Criada em 22/12/2026, **em fase de pesquisa**: nada foi instalado nem testado. **Não é um projeto de jogo.** Um projeto novo fica fora daqui, com nome genérico (`../x360-title-a/`).

- `README.md`: índice. `PROMPT.md`: rascunho do prompt de etapa 1. `CHECKLIST.md`: passo a passo.
- `docs/`: guia numerado (`01` estratégia e ferramentas, `02` diagnóstico, `03` desempenho, `05` problemas conhecidos, `08` lacunas), `ambiente/`, `referencia/fontes.md` e `notas/` (pessoal, fora do git). Índice em `docs/README.md`.
- Toda fonte nova vai para `docs/referencia/fontes.md`; todo problema resolvido, para `docs/05-problemas-conhecidos.md`; lacuna preenchida, riscada no `08`.

## Regras
- **Medir antes de recompilar.** Antes de qualquer projeto, fazer o diagnóstico de `docs/02-diagnostico-antes-do-recomp.md` no Xenia Canary. Se o gargalo for a GPU ou o barramento, dizer ao usuário que o recomp de nível 1 não resolve e que o nível 2 (renderizador próprio) é trabalho grande.
- **Nada do disco, do executável (`.xex`) nem de chaves** em docs, git ou serviços externos. Só metadados (título, ID, tamanhos, versões). O usuário fornece o dump do próprio disco; o Claude **não baixa** executáveis, chaves nem dumps.
- **Nomes sem marca registrada** em arquivos e pastas novos (`x360-title-a/`, `bugfix-<causa>.md`). O nome desta pasta foi escolhido pelo usuário.
- **Regra de fases (a mesma do psxrecomp):** primeiro o jogo fiel e estável; melhorias (resolução, fps, widescreen) só depois, opcionais e desligadas por padrão.
- **Toda afirmação de desempenho precisa de número medido** (mesma rodada, 3 execuções alternadas) e da origem. Marcar como "não testado" o que vier só de leitura.
- **Ambiente:** nada no disco do sistema e sem privilégio de administrador, salvo pedido do usuário. Compilar com poucos processos em paralelo (a máquina tem 16 GB).
- **Processos longos em segundo plano: status ao usuário a cada 3 minutos** com o Monitor, e o resultado registrado nos `.md`.
- **Notas pessoais em `docs/notas/`**, fora do git (`.gitignore`). Não commitar nem dar push sem pedido. Não usar `/ship` nem `/steward`.
- Cada bug de um projeto vira `docs/bugfix-<causa>.md` (status, sintoma, evidência, causa, correção, verificação), como no PS1.
