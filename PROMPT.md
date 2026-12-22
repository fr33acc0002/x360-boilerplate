# Prompt: etapa 1 de um jogo de Xbox 360 (rascunho)

Rascunho de 22/12/2026, ainda **não usado**. Trocar `<JOGO>`, `<REGIÃO>` e `<CAMINHO DO DUMP>` antes de colar. Abrir o Claude Code numa pasta nova com nome genérico (`recomp/x360-title-a/`).

```
Tenho o "<JOGO>" de Xbox 360 (<REGIÃO>) original, com dump do meu próprio disco em:
<CAMINHO DO DUMP>
Quero avaliar um port nativo para PC por recompilação estática, só para uso pessoal e não comercial. Nada do disco, do executável nem de chaves vai para repositório, docs ou serviço externo. Não baixe executáveis, chaves nem dumps.

Leia antes de qualquer coisa:
- recomp/CLAUDE.md (regras do usuário) e recomp/x360-boilerplate/CLAUDE.md
- recomp/x360-boilerplate/docs/01-estrategia-e-ferramentas.md, 02-diagnostico-antes-do-recomp.md, 03-desempenho.md, 05-problemas-conhecidos.md, 08-lacunas.md e ambiente/1-maquina-4700s.md
- O método de recomp que já funcionou no PS1: recomp/ps1-boilerplate/docs/referencia/ps1-licoes-recompilacao-estatica.md

Regras fixas:
- Responder em português. Nomes de arquivos e pastas sem marca registrada.
- Nada no disco do sistema; sem privilégio de administrador sem me perguntar.
- Não commitar nem dar push sem eu pedir. Status a cada 3 minutos em processos longos.
- Toda afirmação de desempenho com número medido; o resto marcado "não testado".

ETAPA 1: só leitura e planejamento. Não instale, não compile:
1. Me guie pelo diagnóstico do 02 no Xenia Canary e interprete o resultado: o gargalo é CPU, GPU, barramento ou shaders? Diga claramente se o recomp de nível 1 resolve ou se seria preciso o nível 2 (renderizador próprio).
2. Verifique se já existe port deste jogo (heldgames, allrecomps, recompedia, GitHub). Se existir, proponha partir dele.
3. Leia os metadados do dump (ID do título, tamanho do executável, versão, atualizações), sem copiar conteúdo.
4. Confira na documentação oficial (docs.rexglue.com) se os requisitos do 01 mudaram (versão do SDK, Clang) e compare com esta máquina.
5. Liste os riscos deste jogo e as lacunas do 08 que ele afeta.
6. Salve em docs/PLANO.md, crie docs/FEASIBILITY.md, docs/DEVLOG.md e docs/ISSUES.md, e ESPERE minha aprovação.
```
