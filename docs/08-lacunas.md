# 08. Lacunas: o que este boilerplate ainda não sabe

Revisado em 22/12/2026, depois da leitura das fontes primárias. Ordem: do que mais pode atrapalhar o primeiro projeto ao que menos pode.

## Abertas
1. **Onde o Xenia perde tempo nesta máquina** (o diagnóstico do `02` não foi feito). Sem isso não dá para dizer se o nível 1 do recomp resolve.
2. **Largura real do slot PCIe** nesta máquina (GPU-Z).
3. **RAM e tempo de build do ReXGlue** para um jogo de disco: nenhuma fonte publica. Medir no primeiro build (pico por processo do Clang, tempo total), começando com `-j 2`.
4. **Esforço de um renderizador próprio (nível 2)**: os exemplos (Unleashed, NG2, re:Blue) são de equipes experientes. Único prazo publicado: o renderizador nativo do re:Blue ficou "funcionando e em bom estado em alguns meses", feito pelo criador do ReXGlue.
5. **Tipo B no jogo candidato:** quanto o jogo já caía de fps no 360 original (análises da época citam queda; sem números).
6. **Ferramentas de depuração do ReXGlue** além do overlay ImGui, logs por categoria e o guia "runtime-debugging" do 360tools: falta o equivalente ao oráculo e ao servidor TCP do PS1.
7. **Áudio XMA**: o ReXGlue decodifica por FFmpeg; ports do 360tools ainda marcam "XMA WIP". Custo de CPU desconhecido.
8. **Windows com Clang 22**: o VS 2026 traz Clang 22 só nas versões recentes; conferir espaço em disco e se instala fora do disco do sistema.

## Preenchidas nesta revisão
- ~~Requisitos de build~~: Windows Clang 22+ (VS 2026), Linux Clang 20+ / lld 20 / libstdc++ 13, CMake 3.25+, Ninja (`01`).
- ~~Como obter o executável~~: o ReXGlue extrai e descriptografa XEX/STFS/LZX/AES a partir do dump do usuário; o 360tools tem `extract_iso.py` (XDVDFS) e `extract_stfs.py` para triagem (`01`).
- ~~Como o ReXGlue trata os shaders~~: nível 1 usa o cache de shaders do driver Xenos, assíncrono e guardado em disco por TitleID (`gpu.xenos.store_shaders`, `async_shader_compilation`). Nível 2 converte na compilação com o XenosRecomp (`03`).
- ~~O recomp resolve a GPU?~~: só no nível 2 (renderizador próprio) (`01`, `03`).
- ~~Contornos para a máquina modesta~~: `03-desempenho.md` §4.
- ~~O jogo candidato roda no Xenia?~~: sim, estado `gameplay`, com defeitos gráficos em algumas fases e "exige muitos recursos" (`notas/candidatos.md`).
