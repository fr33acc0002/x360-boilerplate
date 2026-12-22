# Ambiente 1: máquina Windows com AMD 4700S

Avaliação de 22/12/2026, só leitura. É a mesma máquina do título C de PS1 (`../../../ps1-boilerplate/docs/ambiente/4-maquina-windows-atual.md`).

| Item | Valor | Efeito no Xbox 360 |
|---|---|---|
| CPU | AMD 4700S, 8 núcleos / 16 threads (Zen 2, o chip do PS5 com GPU desativada), até ~4 GHz | sobra em núcleos; o ponto fraco é o desempenho de **um** núcleo, que o Unleashed aponta como o primeiro limite nas cenas pesadas |
| RAM | 16 GB (GDDR6 usada como memória do sistema: banda alta, latência alta) | **apertado para compilar**: compilar com 2 a 4 processos (`03-desempenho.md` §4). A latência alta pesa em código com muitos acessos aleatórios |
| GPU | Radeon RX 6600, 8 GB (Vulkan 1.3 e D3D12 completos) | adequada (o Unleashed pede uma HD 7750; o NG2, Vulkan 1.3). No Xenia: **`rtv`, nunca `rov`** |
| Slot da placa de vídeo | **PCIe 2.0 x4** (especificação do kit; **não conferida nesta máquina**). O Tom's Hardware mediu ~1,33 GB/s, contra ~13,4 GB/s num PCIe 3.0 x16 | **suspeito principal** no caminho de GPU emulada (nível 1): cópias GPU↔CPU e uploads por quadro. Contorno no nível 2: dados por quadro em memória do sistema (técnica do NG2) |
| Sistema | Windows 11 | ReXGlue no Windows pede Clang 22 (VS 2026). **Linux também é opção**: o Unleashed relata ganho em cenas presas à CPU no Linux |

## Conferir na máquina
- Largura e geração do slot: GPU-Z, campo "Bus Interface" (por exemplo `PCIe x16 4.0 @ x4 2.0`).
- Memória livre durante uma compilação longa (Gerenciador de Tarefas): pico por processo do Clang.
- Versão do driver AMD (Adrenalin) instalada.

## Experiência do usuário
O usuário já rodou um jogo de 360 no Xenia nesta máquina e o desempenho foi "horrível". Versão do Xenia, configuração e onde estava o gargalo não foram registrados. O próximo passo é o diagnóstico do `02`.
