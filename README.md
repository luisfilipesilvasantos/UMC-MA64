# UMC-MA64 — UMC PCIe Memory Accelerator

**Uma placa PCIe com 64 GB de memória própria, gerida pelo UMC, para
dar a um PC normal a experiência de memória unificada de um DGX
Spark: um pool único, sem o utilizador pensar onde os dados estão.**

![Arquitetura da placa PCIe UMC](assets/arquitetura-placa.svg)

## O problema

Quem corre modelos de IA localmente bate sempre na mesma parede: a
VRAM. Uma RTX 5060 Ti tem 16 GB, uma RTX 3060 tem 12 GB, e os
modelos úteis têm 30, 40, 60 GB. Hoje cada aplicação resolve isto
sozinha — offload manual, layer split, quantização agressiva — ou
simplesmente não corre.

Os DGX Spark da NVIDIA resolvem com memória fisicamente unificada de
128 GB. Custam milhares de euros e são uma máquina fechada.

## A ideia

A UMC-MA64 é uma placa PCIe com memória DDR4 própria (64 GB),
controlador FPGA e interface PCIe Gen3 x8. Para o Windows 11 ela
aparece como um dispositivo independente, ao lado das placas
gráficas, com driver próprio (KMDF, DMA, IOCTL, MSI-X).

Ela não finge ser uma GPU e não transforma a sua memória em VRAM
por magia. É um **tier de memória gerido**: o software UMC decide o
que lá reside, com índice de blocos, checksum SHA-256 por bloco,
heat de utilização e prioridades.

![Prioridade dos tiers UMC](assets/tiers.svg)

A hierarquia completa do pool:

| Tier | Memória | Papel |
|---|---|---|
| 0 | RTX 5060 Ti 16 GB (cuda:0) | parte mais quente do modelo |
| 1 | RTX 3060 12 GB (cuda:1) | residência longa |
| 2 | RAM 32 GB do pool | resto residente |
| 3 | **Placa UMC-MA64 64 GB** | capacidade grande, perto das GPUs |
| 4 | Frozen em disco | emergência |

Total gerido: **124 GB** de pool, com a parte certa promovida para a
VRAM antes do compute — seleção por fase e por prompt, não reação
depois do OOM.

## Como os dados se movem

- **DMA**: a placa copia blocos inteiros entre a sua memória e a RAM
  do host sem ocupar o CPU. PCIe Gen3 x8 dá 7,88 GB/s teóricos por
  direção — abaixo da VRAM, muito acima do disco.
- **Índice de blocos**: cada bloco tem código único, tamanho,
  checksum, heat, prioridade e estado. É a técnica de base de
  dados: tudo o que diz respeito a um bloco pendura no seu código,
  e os dados nunca se misturam.
- **Integridade sempre**: checksum antes, escrita, verificação,
  só depois libertar a origem. Em falha, o original fica e o erro é
  reportado. Journal atómico regista cada migração.
- **Honestidade de desempenho**: capacidade soma, velocidade não. O
  que estiver na placa é mais lento que na VRAM; o gestor esconde
  isso com colocação inteligente, não com promessas.

## Hardware proposto

- **FPGA**: AMD Xilinx Kintex UltraScale+ XCKU15P (candidato,
  sujeito a validação no Vivado).
- **Memória**: 32 chips Micron DDR4 16 Gb x8, quatro canais de
  64 bits com 16 GB cada, total 64 GB.
- **Interface**: PCIe Gen3 x8 elétrico, conector x16 mecânico, BAR,
  DMA, MSI/MSI-X.
- **Driver**: Windows KMDF com INF assinado e API para o UMC.
- **Fabrico**: PCBWay, a partir de Gerber, BOM e pick-and-place
  completos. A PCBWay fabrica e monta; não desenha o sistema.

A plataforma de referência (Ryzen 9 5950X, ASUS Prime B450-Plus) não
suporta CXL, por isso a placa usa PCIe convencional com driver
próprio, sem depender de coerência automática.

## Estado do projeto

**Especificação técnica preliminar — não é um projeto pronto para
fabricação.** Não há ainda esquema CAD, Gerber, bitstream, pinout
aprovado nem BOM de compra validada.

O bloqueio principal é provar, no Vivado, quatro controladores MIG
DDR4 de 64 bits no FPGA exato, com bancos de I/O, clocks e timing
fechados. Só depois se congela o esquema.

Regra de libertação: não encomendar PCB nem memória até existirem
projeto Vivado implementado, pinout exportado, MIG validado, esquema
ERC aprovado, layout DRC aprovado, análise de potência e relatórios
de integridade de sinal.

A especificação completa está em
[ESPECIFICACAO-TECNICA.md](ESPECIFICACAO-TECNICA.md).

## Relação com o UMC

A placa é o horizonte de hardware. O cérebro — o gestor UMC — está
a ser provado primeiro em software, no repositório
[multi-gpu-umc](https://github.com/luisfilipesilvasantos/multi-gpu-umc):
pool de 60 GB (5060 Ti 16 + 3060 12 + RAM 32), colocação Strata por
heat, troca de fase frio-primeiro, perfis declarativos, journal
atómico e tier frozen, com testes de aceitação publicados por fase.

Quando o gestor estiver robusto em software, a placa torna física a
mesma experiência. Software primeiro, hardware depois — é também a
ordem certa comercialmente: quem compra, compra a experiência de
memória unificada, não os chips.

## Licença e autoria

Projeto de Luis Filipe Silva Santos. Documentação de conceito
publicada para discussão e desenvolvimento aberto.
