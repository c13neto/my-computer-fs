# 🖥️ My Computer From Scratch (Nand2Tetris)

Bem-vindo ao meu repositório do **Nand2Tetris**! Este projeto documenta a minha jornada para construir um computador moderno do zero absoluto — desde as portas lógicas NAND até o hardware completo, montador (Assembler), máquina virtual (VM), compilador, sistema operacional e, por fim, rodar o jogo **Pong** em um ecossistema 100% construído por mim.

Este projeto é baseado no curso e livro *The Elements of Computing Systems (Nand2Tetris)*, por Noam Nisan e Shimon Schocken.

## 🎯 Objetivo & Retomada

A proposta é completar os 12 projetos do curso divididos em duas grandes fases, construindo uma visão completa de como cada camada de abstração funciona na Ciência da Computação:

- **Parte 1 (Hardware — Projetos 01 a 06):** Portas lógicas, aritmética booleana, memória, linguagem de máquina, arquitetura da CPU Hack e Assembler.
- **Parte 2 (Software — Projetos 07 a 12):** Máquina Virtual, linguagem Jack, Compilador e Sistema Operacional.

> **Status atual:** Em andamento — retomando a jornada a partir do **Projeto 04 (Linguagem de Máquina / Assembly Hack)**, com os Projetos 01, 02 e 03 concluídos e validados.

## 🛠️ Tecnologias Utilizadas

- **Hardware:** HDL (*Hardware Description Language*)
- **Linguagem de Máquina:** Assembly Hack
- **Software Base (Assembler, VM, Compilador):** Python / C++
- **Linguagem de Alto Nível:** Jack (linguagem orientada a objetos do curso)
- **Testes & Emulação:** Nand2Tetris Software Suite (Java JRE)

## 🗂️ Estrutura do Repositório & Progresso

### Parte 1: Construindo o Hardware (A Máquina Hack)

- [x] **Projeto 01:** Lógica Booleana (Portas lógicas básicas e multi-bit)
- [x] **Projeto 02:** Aritmética Booleana (Half/Full Adders e a Unidade Lógica Aritmética — ALU)
- [x] **Projeto 03:** Lógica Sequencial (Flip-Flops, Registradores, RAM e Program Counter)
- [ ] **Projeto 04:** Linguagem de Máquina (Programação em Assembly Hack)
- [ ] **Projeto 05:** Arquitetura do Computador (Integração da CPU e Memória)
- [ ] **Projeto 06:** Montador / Assembler (Tradutor de Assembly para Código Binário)

### Parte 2: Construindo a Hierarquia de Software

- [ ] **Projeto 07:** Máquina Virtual I (Aritmética de Pilha)
- [ ] **Projeto 08:** Máquina Virtual II (Controle de Fluxo e Sub-rotinas)
- [ ] **Projeto 09:** Linguagem de Alto Nível (Desenvolvimento de uma aplicação em Jack)
- [ ] **Projeto 10:** Compilador I (Analisador Léxico e Sintático / Parser)
- [ ] **Projeto 11:** Compilador II (Geração de Código VM)
- [ ] **Projeto 12:** Sistema Operacional (Bibliotecas básicas: Math, Memory, Screen, etc.)

## 🚀 Como testar localmente

Para rodar os testes de hardware e simulações, você precisará da **Nand2Tetris Software Suite** (incluída em `nand2tetris/tools/`) e do **Java (JRE)** instalado no seu sistema.

1. Clone o repositório:
   ```bash
   git clone https://github.com/c13neto/my-computer-fs.git
   cd my-computer-fs
   ```
2. Abra os arquivos `.hdl` em `nand2tetris/projects/` no seu editor de preferência (recomendado VS Code com a extensão Nand2Tetris).
3. Execute o `HardwareSimulator.sh` (Linux/macOS) ou `HardwareSimulator.bat` (Windows) dentro de `nand2tetris/tools/`.
4. Carregue o chip que deseja testar e seu respectivo arquivo `.tst` para validar a implementação.

> [!WARNING]
> **Nota de Integridade Acadêmica:** Os códigos aqui presentes refletem as minhas próprias soluções. Se você é um estudante atual do curso Nand2Tetris, tente resolver os projetos por conta própria antes de consultar as respostas.
