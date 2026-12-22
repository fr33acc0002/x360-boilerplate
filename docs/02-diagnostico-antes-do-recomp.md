# 02. Diagnóstico antes do recomp: onde o Xenia perde tempo

Escrito em 22/12/2026. **Procedimento ainda não executado.** Objetivo: decidir, em ~15 min de testes, se um recomp pode deixar o jogo jogável nesta máquina.

## Por que fazer isto primeiro
O recomp de nível 1 (ReXGlue puro) só tira o custo da CPU; a parte gráfica é a mesma do Xenia. Só o nível 2 (renderizador próprio, como Unleashed e NG2) tira o custo da GPU, com muito mais trabalho (`01-estrategia-e-ferramentas.md`). O diagnóstico diz qual nível seria preciso.

## Preparação
- Usar o **Xenia Canary**, não o Xenia original, que está parado há anos.
- Escala de resolução 1x. Nada de melhorias ligadas.
- Jogar sempre o **mesmo trecho**, já passado uma vez (com o cache de shaders cheio), e medir em jogo, nunca em menu ou vídeo.
- Medidor: o fps do próprio Xenia e o Gerenciador de Tarefas (aba Desempenho, com a CPU em "processadores lógicos" e a GPU em "3D" e "Cópia").

## Testes
| # | Teste | O que anotar |
|---|---|---|
| 1 | Configuração padrão (D3D12) | fps no trecho; uso de cada núcleo; uso da GPU (3D e Cópia) |
| 2 | `render_target_path_d3d12 = "rtv"` e `d3d12_readback_resolve = false` no `xenia-canary.config.toml` | fps. O ROV é lento e instável em AMD; readback ligado sincroniza GPU e CPU no meio do quadro |
| 3 | `gpu = "vulkan"` | fps |
| 4 | Repetir o trecho duas vezes seguidas | se a segunda é bem mais fluida, as travadas eram compilação de shaders |

## Como ler o resultado
| Sintoma | Gargalo provável | O recomp ajuda? |
|---|---|---|
| Um ou dois núcleos em ~100%, GPU folgada | CPU (tradução do código) | **sim**, é o que o recomp remove |
| GPU (3D) perto de 100% | GPU (emulação da EDRAM, shaders) | nível 1 **não**; nível 2 sim. Antes, tentar `rtv`/Vulkan e escala 1x |
| GPU e CPU folgadas, fps baixo, "Cópia" alta | barramento: cópias entre GPU e CPU num slot estreito (ver `ambiente/1-maquina-4700s.md`) | nível 1 **não**; nível 2 pode (dados por quadro em memória do sistema, técnica do NG2). Antes, conferir readbacks desligados |
| Travadas só em cenas novas, fluido na segunda passagem | compilação de shaders | nível 1 pouco (mesmo cache em disco, assíncrono); nível 2 sim (shaders na compilação + lista de pipelines) |
| fps cai nos mesmos lugares em que caía no console original | o próprio jogo (tipo B, `03-desempenho.md`) | não, sem mexer no jogo |
| Fluido depois da troca para `rtv` ou Vulkan | configuração | dispensa o recomp para jogar |

## Registro
Cada teste vira uma linha num `docs/notas/<jogo-generico>-xenia.md` (local): versão do Xenia, configuração, trecho, fps, uso de CPU e GPU. Depois, o resumo genérico (o que funcionou para qual tipo de gargalo) volta para este arquivo.
