# Fontes (consultadas em 22/12/2026)

## Ferramentas (primárias)
- ReXGlue SDK: [repositório](https://github.com/rexglue/rexglue-sdk) (v0.15.0, 13/12/2026), [documentação](https://docs.rexglue.com) (fontes em `docs/site/pages/` do repositório). Páginas lidas: `getting-started`, `devices/graphics`, `reference/cvars`, `reference/cmake`, `codegen/codegen-pipeline`, `codegen/variants`, `running-benchmarks`.
- [XenonRecomp](https://github.com/hedge-dev/XenonRecomp): seções de otimizações, setjmp, mid-asm hooks, requisitos (Clang 18+, CMake 3.20+).
- [XenosRecomp](https://github.com/hedge-dev/XenosRecomp): tradução de shaders e limitações.
- [360tools (sp00nznet)](https://github.com/sp00nznet/360tools): kit e playbook em volta do ReXGlue v0.8.0+.
- Xenia: [opções](https://github.com/xenia-project/xenia/wiki/Options), [compatibilidade (master)](https://github.com/xenia-project/game-compatibility/issues), [compatibilidade (Canary)](https://github.com/xenia-canary/game-compatibility/issues), [FAQ do Canary](https://git.shuri.gg/ShuriZma/xenia-canary/src/commit/83e11ad9e9eb8b42d549b1a860a38803acf195d0/FAQ.md), [Xenia Edge](https://github.com/has207/xenia-edge).

## Ports usados como referência
- [Unleashed Recompiled](https://github.com/hedge-dev/UnleashedRecomp): requisitos mínimos, renderizador de alto desempenho, compilação de pipelines, FAQ de desempenho, travadas inevitáveis, falhas em fps alto.
- [Ninja Gaiden II Recompiled (gamboozino/ng2recomp)](https://github.com/gamboozino/ng2recomp): tabela de desempenho contra o Xenia Edge (Steam Deck), pipelines, `NG2_UPLOAD_HOST`, requisitos de build. Há divergência de autoria entre fontes (TheSaltTrader / "Ninja's Dawn"); não confirmado qual é o repositório oficial.
- [readonlymemo: entrevista técnica do re:Blue](https://readonlymemo.com/reblue-recompilation-blue-dragon-technical-interview/) (30/08/2026): renderizador nativo em "alguns meses"; RenderDoc para comparar com o original; menus de debug do jogo; as ferramentas de mod foram "provavelmente mais difíceis que toda a recompilação". Repositório: [zolaware/reblue](https://github.com/zolaware/reblue).

## Panorama e notícias
- [heldgames: ReXGlue explicado](https://heldgames.com/guides/xbox-360-recompilation-rexglue), [lista de jogos de 360 recompilados](https://heldgames.com/guides/xbox-360-recompiled-games-list)
- [readonlymemo: entrevista com o criador do ReXGlue](https://readonlymemo.com/rexglue-xbox-360-recompilation-interview/) (29/03/2026)
- [allrecomps](https://allrecomps.com/consoles/xbox-360/), [recompedia](https://recompedia.com/platform/xbox360), [portedgames](https://portedgames.com/recompiled-games/xbox-360/), [recompsoftware](https://recompsoftware.com/p/rexglue/)
- [Tom's Hardware: Sonic Unleashed Recompiled](https://www.tomshardware.com/video-games/xbox/full-xbox-360-decompilation-for-pc-debuts-with-sonic-unleashed-recompiled)
- [Notebookcheck: estreia do ReXGlue](https://www.notebookcheck.net/ReXGlue-SDK-debut-sparks-Xbox-360-to-PC-ports-for-Blue-Dragon-more.1231442.0.html)

## Hardware
- [Tom's Hardware: análise do AMD 4700S](https://www.tomshardware.com/reviews/amd-4700s-desktop-kit-review-ps5-cpu/5): PCIe 2.0 x4, ~1,33 GB/s no teste de banda do 3DMark contra ~13,43 GB/s num 4750G com PCIe 3.0.
- [Tom's Hardware: RX 6400 perde ~14% em PCIe 3.0 x4](https://www.tomshardware.com/news/radeon-rx-6400-suffers-14-performance-loss-over-pcie-30)

## Xenia: configurações por jogo (issues)
- [Saints Row: The Third (#161)](https://github.com/xenia-canary/game-compatibility/issues/161), [Saints Row IV (#757)](https://github.com/xenia-canary/game-compatibility/issues/757), [Ridge Racer 6 (#156)](https://github.com/xenia-canary/game-compatibility/issues/156)

## Jogo candidato (ver `../notas/candidatos.md`)
- Xenia: [Canary #415](https://github.com/xenia-canary/game-compatibility/issues/415), [master #294](https://github.com/xenia-project/game-compatibility/issues/294) (estado `gameplay`, Havok, DemonWare)
- [MobyGames: ficha técnica (360)](https://www.mobygames.com/game/xbox360/stuntman-ignition/techinfo), [Xbox Marketplace](https://marketplace.xbox.com/Product/66acd000-77fe-1000-9115-d802545107f4?nosplash=1), [GameZone: análise](https://gamezone.com/?p=101592), [Metacritic](https://legacy.prod.metacritic.com/game/xbox-360/stuntman-ignition/critic-reviews)

## Não confiáveis (não usar como número)
- tech-insider.org (comparações Xenia/Canary/Edge sem medições).
