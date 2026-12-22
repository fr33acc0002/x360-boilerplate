# 05. Problemas conhecidos e soluções

Coletado em 22/12/2026 das docs do ReXGlue, do 360tools, dos READMEs do XenonRecomp, XenosRecomp, Unleashed e NG2, e de issues do Xenia. **Nada reproduzido aqui ainda.** Fontes em `referencia/fontes.md`.

## Build e codegen
| Problema | Solução | Fonte |
|---|---|---|
| `UnresolvedCall: bl 0x... has a target in no function` (codegen não escreve nada) | acrescentar o endereço em `[entrypoint.functions]` (`{}` marca início; `size = 0x...` quando o fim não é achado). O `recomp_harness.py` do 360tools resolve muitos sozinho | docs ReXGlue; 360tools |
| Função não encontrada: chamada indireta, virtual sem RTTI, callback | o codegen acha vtables pela RTTI; os outros casos entram à mão no manifesto | docs ReXGlue |
| Erros de "millicode" (helpers de save/restore de registradores) | ver "Restore Exits and Millicode" no `codegen-pipeline` | docs ReXGlue |
| Tabelas de salto (`switch`) não detectadas | declarar no manifesto (seção de jump tables); variam entre compiladores/jogos | XenonRecomp; docs ReXGlue |
| `setjmp`/`longjmp` | apontar os endereços no manifesto; são redirecionados para versões nativas | XenonRecomp |
| `ReXGlue requires Clang 22 or newer on Windows` | atualizar o VS 2026 ou instalar LLVM 22+ | docs ReXGlue |
| Linux: SDK feito com libstdc++ 13 e projeto com 14 | instalar `g++-13` e `libstdc++-13-dev` ou compilar o SDK com o compilador do projeto (`REXSDK_DIR`) | docs ReXGlue |
| `Could not find ... "rexglue"` | reinstalar o SDK ou `-DCMAKE_PREFIX_PATH=<install>` | docs ReXGlue |
| Projeto feito com SDK antigo (`generated/rexglue.cmake ... earlier SDK`) | fazer as duas edições que a mensagem lista ("Updating a Project") | docs ReXGlue |
| Windows: fontes com symlink do libmspack | "materializar" os symlinks antes do build do SDK | 360tools |
| Erros de link por importação do kernel ausente | stub em `stubs.cpp` (modelo e guia `STUBS.md` no 360tools). Pela regra do PS1: stub de verdade ou erro fatal, nunca `return 0` silencioso | 360tools |
| `extract_pe.py` falha em algumas compressões | deixar o próprio ReXGlue extrair (ele descomprime internamente) | 360tools |
| Otimizações do codegen quebram o jogo | ligar só depois de o jogo rodar certo; `non_volatile_as_local` pode ler zero em "live-ins" | XenonRecomp; docs ReXGlue |
| Jogo com várias regiões/versões de executável | tabelas `[variant.<nome>]` no manifesto | docs ReXGlue |

## Execução
| Problema | Solução | Fonte |
|---|---|---|
| `--game_data_root was not provided` | passar `--title.game_root=<pasta ou imagem de disco>` | docs ReXGlue |
| Gráficos faltando (efeitos que leem o resultado de um render) | `gpu.xenos.readback_resolve = "fast"` ou `"some"` (custa sincronização) | docs ReXGlue; Xenia |
| Texturas erradas / travadas | `gpu.xenos.clear_memory_page_state = true` (padrão no ReXGlue) | Xenia (issues) |
| Artefatos breves em efeito novo | é a compilação assíncrona de shaders; some depois que o cache enche | docs ReXGlue; NG2 |
| Vídeo que não abre trava o jogo (o jogo trata como disco ruim) | implementar a decodificação (FFmpeg) ou tratar no hook | NG2 (known issues) |
| MMIO (ex.: decodificação XMA pelo hardware) | não implementado no XenonRecomp; o ReXGlue tem XMA por FFmpeg | XenonRecomp; 360tools |
| Xbox Live / conquistas | stubs; jogos sem Live dão menos trabalho | 360tools |
| Falhas em fps alto (física e lógica presas ao fps original) | travar no fps original na fase fiel; consertar caso a caso na fase de melhorias | Unleashed; NG2 |
| Ritmo irregular a 60 fps estáveis | fechar overlays que interceptam o present (Afterburner/RivaTuner) | NG2 |
| "Inicia mas crasha" | guia `docs/runtime-debugging.md` do 360tools; overlay ImGui do SDK; logs por categoria | 360tools; docs ReXGlue |

## Xenia (para o diagnóstico)
| Problema | Solução | Fonte |
|---|---|---|
| Lento / crash do compilador de shaders em AMD | `render_target_path_d3d12 = "rtv"` (não `rov`) | FAQ do Canary; issues |
| Queda brusca de fps depois de mudar configuração | voltar `readback_resolve` para desligado | issue Saints Row |
| Configuração diferente por jogo | `config/<TitleID>.config.toml` | Xenia |
| Trava na tela de carga / ciclo infinito de carga (jogos antigos) | `[CPU] break_on_debugbreak = false` e `[Memory] protect_zero = false` | issue #294 do Xenia (2020) |
| Muitos erros de *texture fetch* no log e crash "Graphics Device lost" | `gpu_allow_invalid_fetch_constants = true` (no ReXGlue: `gpu.xenos.allow_invalid_fetch_constants`) adia o crash; não corrige o desenho | issue #294 do Xenia (2023) |

## Shaders no nível 2 (XenosRecomp)
Limitações declaradas no README: constantes inteiras não implementadas; indexação dinâmica de constantes em vários operandos pode falhar; fluxo de controle complexo pouco testado; alguns tipos de sampler sem suporte; cubemaps sem filtro linear entre faces; memexport ausente; posições de vértice no Vulkan fixas para o Unleashed. **Cada jogo vai exigir mexer no XenosRecomp.**
