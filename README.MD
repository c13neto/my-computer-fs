# 🖥️ Nand to Tetris in 30 Days Challenge

Bem-vindo ao meu repositório do Nand2Tetris! Este projeto documenta a minha jornada intensiva de 30 dias para construir um computador moderno do zero absoluto — desde as portas lógicas NAND até o hardware completo, montador, máquina virtual, compilador, sistema operacional e, finalmente, um jogo rodando no topo de tudo isso.

Este desafio é baseado no curso e livro The Elements of Computing Systems (Nand2Tetris) por Noam Nisan e Shimon Schocken.

## 🎯 O Desafio de 30 Dias

A proposta é dividir os 12 projetos do curso em blocos diários de estudo e codificação (cerca de 3 a 5 horas/dia). A recompensa? Ter a visão completa e ininterrupta de como a abstração funciona na ciência da computação.

**Parte 1 (Hardware): Dias 01 ao 13.**

**Parte 2 (Software): Dias 14 ao 30.**

A Comemoração: Dia 31 (05/09/2026) - Rodar o jogo Pong compilado e executado em um ecossistema 100% criado por mim.

## 🛠️ Tecnologias Utilizadas

Hardware: HDL (Hardware Description Language)

Software Base (Assembler, VM, Compilador): [Sua Linguagem Aqui, ex: Python 3 / Java / C++]

Linguagem de Alto Nível: Jack (Linguagem orientada a objetos do curso)

Testes & Emulação: Nand2Tetris Software Suite (Java JRE)

## 🗂️ Estrutura do Repositório & Progresso

### Parte 1: Construindo o Hardware (A Máquina Hack)

- [x] Projeto 01: Lógica Booleana (Portas lógicas básicas e multi-bit)

- [x] Projeto 02: Aritmética Booleana (Half/Full Adders e a Unidade Lógica Aritmética - ALU)

- [x] Projeto 03: Lógica Sequencial (Flip-Flops, Registradores, RAM e Program Counter)

- [ ] Projeto 04: Linguagem de Máquina (Programação em Assembly Hack)

- [ ] Projeto 05: Arquitetura do Computador (Integração da CPU e Memória)

- [ ] Projeto 06: Montador / Assembler (Tradutor de Assembly para Código Binário)

### Parte 2: Construindo a Hierarquia de Software

- [ ] Projeto 07: Máquina Virtual I (Aritmética de Pilha)

- [ ] Projeto 08: Máquina Virtual II (Controle de Fluxo e Sub-rotinas)

- [ ] Projeto 09: Linguagem de Alto Nível (Desenvolvimento de uma aplicação em Jack)

- [ ] Projeto 10: Compilador I (Analisador Léxico e Sintático / Parser)

- [ ] Projeto 11: Compilador II (Geração de Código VM)

- [ ] Projeto 12: Sistema Operacional (Bibliotecas básicas: Math, Memory, Screen, etc.)

## 🚀 Como testar localmente

Para rodar os testes de hardware e simulações, você precisará da Nand2Tetris Software Suite e do Java instalado no seu sistema.

Clone o repositório:
```
git clone https://github.com/[seu-usuario]/nand2tetris-30-days.git
```

Abra os arquivos .hdl em seu editor de texto (recomendo VS Code com a extensão Nand2Tetris).

Use o Hardware Simulator.bat (ou .sh no Linux/Mac) da suíte oficial.

Carregue o chip que deseja testar e seu respectivo arquivo .tst para validar a implementação.

> [!WARNING]
> Nota de Integridade Acadêmica: Os códigos aqui presentes refletem as minhas próprias soluções. Se você é um estudante atual do curso Nand2Tetris, por favor, tente resolver os projetos por conta própria antes de consultar as respostas.