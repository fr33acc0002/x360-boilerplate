# Checklist: jogo de Xbox 360 (rascunho de 22/12/2026)

## Antes de decidir
- [ ] Rodar o jogo no **Xenia Canary** e fazer os 4 testes de `docs/02-diagnostico-antes-do-recomp.md`
- [ ] Anotar o gargalo (CPU, GPU, barramento ou shaders) em `docs/notas/`
- [ ] Conferir no GPU-Z a largura do slot PCIe da placa de vídeo
- [ ] Procurar port existente (heldgames, allrecomps, recompedia, GitHub)
- [ ] **Decisão:** o gargalo é a CPU? Então o nível 1 basta. GPU ou barramento? Só o nível 2 (renderizador próprio) resolve: decidir com o usuário se vale. Tipo B (o jogo já era lento)? Nenhum recomp fiel resolve

## Etapa 1 (só leitura)
- [ ] Criar a pasta do projeto com nome genérico (`../x360-title-a/`)
- [ ] Colar o `PROMPT.md` preenchido
- [ ] Ler os metadados do dump (sem copiar conteúdo)
- [ ] Levantar os requisitos atuais do ReXGlue e comparar com a máquina
- [ ] `docs/PLANO.md`, `FEASIBILITY.md`, `DEVLOG.md`, `ISSUES.md` criados; aprovação do usuário

## Depois (a definir com o primeiro projeto)
- [ ] Instalar o ambiente fora do disco do sistema
- [ ] Primeiro build; critério de pronto por fases (boot, menu, primeira fase, X minutos sem crash)
- [ ] Medir contra o Xenia no mesmo trecho
- [ ] Ligar as otimizações do codegen (`*_as_local`, `forward_stack_stores`) e medir de novo (`docs/03-desempenho.md`)
- [ ] Registrar o pico de RAM e o tempo do build (lacuna "RAM e tempo de build" do `08`)
- [ ] Levar as lições gerais para `docs/` deste boilerplate e riscar itens do `08-lacunas.md`
