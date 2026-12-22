# 03. Desempenho: fps baixo e travadas no Xbox 360 (Xenia e recomp)

Pesquisa de 22/12/2026, nas fontes primárias (`referencia/fontes.md`). **Nada medido nesta máquina ainda**: os números citados são das fontes, com a origem ao lado. Mesmo método do `../../ps1-boilerplate/docs/referencia/ps1-enhanced-performace.md`.

## 0. Três problemas diferentes
| Tipo | Sintoma | Causa típica no 360 |
|---|---|---|
| **A. A máquina não dá conta** | fps abaixo do original, o tempo todo | CPU: tradução JIT do Xenia, sincronização de threads. GPU: emulação da EDRAM, resolves, readbacks. Barramento: cópias GPU↔CPU num slot estreito |
| **B. O jogo já era lento no console** | fps cai nos mesmos lugares em que caía no 360 | o próprio jogo. Ex.: Stuntman: Ignition tinha queda de fps no 360 segundo as análises da época (`notas/candidatos.md`) |
| **C. Travadas** | picos isolados de 20-60 ms | compilação de shaders/pipelines na primeira vez; carga síncrona de objetos, partículas e sons (Unleashed: até ~10 ms mesmo em máquina forte) |

Diagnóstico de qual é qual: `02-diagnostico-antes-do-recomp.md`.

## 1. No Xenia (antes de qualquer recomp)
Configurações com efeito conhecido, em `xenia-canary.config.toml` ou por jogo em `config/<TitleID>.config.toml`:

| Configuração | Efeito | Fonte |
|---|---|---|
| `render_target_path_d3d12 = "rtv"` | caminho rápido de render targets. O `rov` é mais exato, mas muito mais lento, e em drivers AMD causa travamentos e crashes do compilador de shaders | wiki de opções do Xenia, FAQ do Canary, relatos em issues |
| `gpu = "vulkan"` | alternativa ao D3D12; o Xenia Edge foca nele | — |
| `d3d12_readback_resolve = false` (padrão) | o `true` sincroniza GPU e CPU no meio do quadro: "impacto enorme". Ligar só se o jogo perder gráficos (ex.: Saints Row 3 precisa de `fast`) | wiki do Xenia; issue do Saints Row (60 → 10 fps) |
| `d3d12_clear_memory_page_state = true` | relatos de menos travadas e de correção de texturas em alguns jogos | issues Saints Row, Ridge Racer 6 |
| escala de resolução 1x | a escala multiplica o custo da EDRAM | — |
| Canary ou Edge, nunca o Xenia master | o master está parado há anos | — |

## 2. No recomp, nível 1 (ReXGlue com a GPU do Xenia)
O que a CPU nativa já ganha de graça, mais as alavancas do SDK (Settings Reference do ReXGlue):

| Alavanca | Para quê |
|---|---|
| **Otimizações do codegen** (`ctr_as_local`, `cr_as_local`, `non_volatile_as_local`, `forward_stack_stores`...) no manifesto | tira registradores do struct de contexto e remove as chamadas de save/restore. No Unleashed: executável ~20 MB menor e "vários ms" a menos por quadro (README do XenonRecomp). **Só ligar depois que o jogo roda certo** |
| `REXGLUE_RECOMP_OPTIMIZATION` (`O0`-`O3`) e preset `release` | nível de otimização do código gerado; Debug não serve para medir |
| `gpu.xenos.async_shader_compilation = true` (padrão) e `gpu.xenos.store_shaders = true` | shaders compilados em segundo plano e guardados em disco: tipo C só na primeira passagem |
| `gpu.{d3d12,vulkan}.pipeline_creation_threads` | threads para criar pipelines (padrão: o driver escolhe) |
| `gpu.vulkan.async_skip_incomplete_frames` | não apresenta quadros com draws pulados enquanto a pipeline compila |
| `gpu.xenos.readback_resolve = "none"` e `readback_memexport_fast` | evitar readbacks síncronos (tipo A de barramento); ligar só se o jogo precisar |
| `gpu.xenos.texture_cache_memory_limit_soft/hard` | limitar a VRAM do cache de texturas (a RX 6600 tem 8 GB) |
| `gpu.resolution_scale_x/y = 1` | sem custo extra de EDRAM |
| `gpu.frame_limit`, `gpu.vsync` | ritmo de quadros |

## 3. No recomp, nível 2 (renderizador próprio): o que resolve de verdade a GPU
Técnicas dos dois ports que publicaram números (Unleashed, NG2):
- **Shaders convertidos na compilação** (XenosRecomp → SPIR-V/DXIL dentro do executável): nenhum shader é compilado durante o jogo.
- **Pipelines** feitas a partir de uma **lista gravada jogando** (NG2: 333 pipelines no início); as que faltarem são feitas em segundo plano sem o jogo esperar e entram na lista do usuário (`ng2-pipelines.bin`). O Unleashed faz isso durante a carga dos assets, percorrendo as estruturas de render do jogo: travada de shader "inexistente".
- **Sem emular a EDRAM**: pula as manias do hardware que um PC não precisa; detecta e **pula cópias de textura desnecessárias**; otimiza sombras.
- **Texturas sem bind** (bindless), especialização de shaders, swap chain com espera (menos latência).
- **Para slot PCIe estreito (o caso da 4700S):** o NG2 mede na partida a velocidade de escrita na placa e, num link lento, **mantém em memória do sistema os dados que o jogo manda à GPU a cada quadro**; forçável com `NG2_UPLOAD_HOST=1`. É a técnica a copiar.
- Taxa de quadros acima da original exige consertar a física/lógica presa ao fps (Unleashed e NG2 ainda têm falhas em 120 fps).

## 4. Contornar na máquina modesta (4700S, 16 GB, RX 6600)
**Para compilar (16 GB de RAM):**
- Compilar com **2 a 4 processos** (`cmake --build ... -j 3`); cada arquivo gerado tem ~1 MiB de C++, e o Clang em `-O2` deve gastar bem mais memória que isso por arquivo (estimativa, não medida). Medir o pico no primeiro build e ajustar. Se faltar memória, reduzir `--max_file_size_bytes` do codegen.
- Usar o SDK **pré-compilado** (release do GitHub) em vez de compilar o SDK do zero.
- Build incremental: o codegen só reescreve arquivos que mudaram; não apagar a pasta de build à toa.
- Arquivo de paginação grande no SSD como rede de segurança (não como regra: deixa tudo lento).
- **Linux nesta máquina**: o Unleashed relata ganho em cenas presas à CPU e menos travadas no Linux (agendador lida melhor com a sincronização intensa de threads dos jogos de 360). O ReXGlue e o NG2 têm build Linux.

**Para rodar:**
- RX 6600: no Xenia, **`rtv`, nunca `rov`**; testar Vulkan.
- O slot PCIe 2.0 x4 (~1,33 GB/s medidos pelo Tom's Hardware, contra ~13,4 GB/s num PCIe 3.0 x16) é o gargalo provável do caminho de GPU emulada (nível 1). Contornos: readbacks desligados, resolução 1x, cache de texturas limitado e, no nível 2, dados por quadro em memória do sistema (técnica do NG2).
- CPU Zen 2 a 3,6-4,0 GHz e latência alta da GDDR6 usada como RAM: o Unleashed diz que as cenas pesadas pedem **bom desempenho de um núcleo**; esperar que o tipo A de CPU apareça antes da GPU.
- Fechar overlays que interceptam o present (Afterburner/RivaTuner): o NG2 relata ritmo de quadros ruim com eles.

## 5. Ordem sugerida
1. Diagnóstico no Xenia (`02`), com `rtv` e readbacks desligados.
2. Se o tipo for **B**, nem recomp nem máquina melhor resolvem sem mexer no jogo (fase de melhoria).
3. Nível 1 do recomp; medir no mesmo trecho que o Xenia (3 execuções alternadas).
4. Ligar as otimizações do codegen; medir de novo.
5. Só então avaliar o nível 2, começando pela técnica do upload em memória do sistema.
