# 01. Estratégia e ferramentas (Xbox 360)

Pesquisa de 22/12/2026, lida nas fontes primárias (READMEs e documentação oficial). **Nada foi instalado nem testado.** Fontes completas em `referencia/fontes.md`.

## Ferramentas
| Ferramenta | O que é | Versão / situação (dez/2026) |
|---|---|---|
| **ReXGlue SDK** (`rexglue/rexglue-sdk`) | Recompilador + runtime. `rexglue init` cria o projeto, `rexglue codegen` converte o XEX em C++, o CMake compila. Kernel (XboxKrnl/XAM/XBDM), sistema de arquivos e GPU derivados do Xenia. Lê XEX/STFS/LZX/AES sozinho (extrai e descriptografa a partir do dump do usuário). Entrada por SDL3, áudio XMA por FFmpeg, overlay ImGui, ritmo de quadros embutido | **v0.15.0** (13/12/2026); "early development", a API muda entre versões. Docs: docs.rexglue.com |
| **XenonRecomp** (`hedge-dev`) | O recompilador original de PowerPC→C++ (Unleashed Recompiled). Base da análise e das traduções do ReXGlue | ainda usado em ports antigos (Lost Odyssey); para projeto novo, o ReXGlue o substitui |
| **XenosRecomp** (`hedge-dev`) | Converte os **shaders** do 360 para HLSL e depois DXIL/SPIR-V **na compilação**, sem compilar shader durante o jogo | incompleto: feito sob medida para o Sonic Unleashed (constantes inteiras, alguns samplers e memexport não implementados) |
| **plume** | Camada Vulkan/D3D12 do renderizador próprio do Unleashed; o port do NG2 usa um fork | usada junto com o XenosRecomp |
| **360tools** (`sp00nznet`) | Kit de terceiros em volta do ReXGlue: triagem em lote (`recomp_harness.py`), `xex_info.py`, modelos de stubs e hooks | MIT; alvo ReXGlue ≥ v0.8.0 |
| **Xenia Canary** | Emulador mantido (JIT). Onde se testa o jogo antes de decidir | builds frequentes |
| **Xenia Edge** (`has207`) | Fork do Canary focado em Vulkan e Linux; o port do NG2 compara-se a ele | desde ago/2026 |

### Requisitos de build do ReXGlue (docs oficiais, `getting-started`)
| Sistema | Compilador | Extras |
|---|---|---|
| Windows | **Clang 22+** (Visual Studio 2026 com "C++ Clang Compiler for Windows", ou LLVM 22) | CMake 3.25+, Ninja; shell "x64 Developer PowerShell" |
| Linux | **Clang 20+**, lld 20, `g++-13`/`libstdc++-13-dev` (o SDK pré-compilado é feito contra libstdc++ 13) | GTK3, X11/Wayland, ALSA/Pulse/PipeWire `-dev`; **não** precisa do Vulkan SDK |

O código gerado é dividido em arquivos de ~1 MiB (`--max_file_size_bytes`) e só os alterados são recompilados. Quanto de RAM e de tempo o build precisa: **não publicado**.

### Fluxo (docs oficiais)
1. `rexglue init --project-name <nome> --project-root <pasta>`; copiar os arquivos do jogo para `<pasta>/assets` (o manifesto aponta `assets/default.xex`).
2. `cmake --preset win-amd64` e `cmake --build --preset win-amd64-release` (o build chama o codegen).
3. Erros `UnresolvedCall`: acrescentar o endereço em `[entrypoint.functions]` do manifesto e repetir. Faltas de importação do kernel: stubs. Particularidades do jogo: hooks `ReXApp` (`OnPreSetup`, `OnPostLoadXexImage`...).
4. Rodar: `<exe> --title.game_root=assets`. Configurações viram `--nome=valor` (ex.: `--gpu.vsync=false`).

## O que o recomp resolve, em dois níveis
Correção de 22/12/2026: a primeira versão deste arquivo dizia que o recomp não resolve a GPU. Isso só vale para o nível 1.

| Nível | CPU | GPU | Exemplo | Esforço |
|---|---|---|---|---|
| **1. ReXGlue puro** | nativa (sem JIT) | **a mesma emulação do Xenia** (driver Xenos D3D12/Vulkan: EDRAM, resolves, readbacks, cache de shaders em disco) | maioria dos ports | o "normal": stubs, hooks, manifesto |
| **2. ReXGlue + renderizador próprio** | nativa | o jogo é desenhado direto em Vulkan/D3D12, com shaders convertidos na compilação (XenosRecomp) e as funções de render do jogo substituídas por hooks | **Unleashed Recompiled**, **NG2 Recompiled**, **re:Blue** | muito maior: entender como o jogo usa a GPU, função por função (re:Blue: "alguns meses" para o renderizador, pelo criador do ReXGlue) |

O nível 2 é o que dá os números bons: no Steam Deck, o NG2 recompilado roda a 60,0 fps (1% baixo 57,4, pior quadro 18 ms), contra 55,4 fps (1% baixo 20,3, pior quadro 56 ms, 380 quadros acima de 20 ms) no Xenia Edge, com **metade da CPU e da GPU** (26% contra 50% e 52% contra 84%) (README do NG2, medido pelo autor). O ReXGlue já prevê isso: os cabeçalhos `rex/xenos/texture.h` e `fetch.h` servem para um renderizador próprio ler texturas e estado do jogo.

**Estratégia:** começar no nível 1 (jogo fiel e estável), medir e só então decidir se o nível 2 compensa (é fase de melhoria, pela regra de fases).

## O que existe publicado (dezembro de 2026)
- Com ReXGlue (heldgames): Blue Dragon (re:Blue), Ninja Gaiden II (0.9.11), Banjo-Kazooie: Nuts & Bolts, Crackdown 2, Ace Combat 6 (retirado em 3/12/2026, segundo uma lista), GoldenEye 007 (XBLA), Spider-Man: Edge of Time, Fable 2, três Guitar Hero.
- Com o 360tools (sp00nznet): The Simpsons Arcade, Vigilante 8 Arcade, Guitar Hero II, Crazy Taxi (XBLA) jogáveis; Saints Row em planejamento.
- Conselho do 360tools para o primeiro projeto: **XBLA, simples (arcade, 2D, 3D pequeno), sem Xbox Live**. "Extração e codegen são minutos; o runtime é o trabalho."
- Contagens entre ~70 e ~150 projetos de 360, conforme o site. Todos pedem os arquivos de uma cópia do próprio usuário.

## Diferenças em relação ao psxrecomp (PS1)
| | PS1 (psxrecomp) | Xbox 360 (ReXGlue) |
|---|---|---|
| CPU | MIPS, 1 núcleo, 33 MHz | PowerPC, 3 núcleos / 6 threads, 3,2 GHz, big-endian, VMX128 |
| GPU | simples; renderizador próprio do framework | Xenos (emulada pelo código do Xenia), com EDRAM e shaders; ou renderizador próprio (nível 2) |
| Executável | lido direto do disco | `default.xex` criptografado e comprimido; o ReXGlue extrai e descriptografa a partir do dump |
| Compilador | gcc (nos títulos A e B) | **só Clang** (o código usa intrínsecos do Clang) |
| Maturidade | framework com regras, oráculo e muitos ports | SDK em 0.x, API mudando; docs boas |
| Nosso conhecimento | `../ps1-boilerplate/` (4 títulos) | nenhum projeto ainda |

O que vale levar do PS1: o método (medir antes de levantar hipóteses, documentar na hora, um `bugfix-*.md` por bug, corrigir no núcleo, regra de fases). Patches e scripts do PS1 não servem aqui.
