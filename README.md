# Caderno de Estudos — Cibersegurança e Linux

Anotações práticas, comandos e registros de laboratórios realizados na plataforma **TryHackMe** (estudos de Linux, triagem de hardware e análise forense).

## Sumário
- [1. Segurança Ofensiva vs. Defensiva](#1-segurança-ofensiva-vs-defensiva-conceitos-iniciais)
- [2. Fundamentos de Linux (Parte 1)](#2-fundamentos-de-linux-parte-1)
- [3. Linux Fundamentals Part 2](#3-linux-fundamentals-part-2)
- [4. Forensics Labs — Hardware Triage (`CB-0047`)](#4-forensics-labs--hardware-triage-cb-0047)
- [5. Forensics Labs — Vídeo, Rede e Perfil (`BR-2047`)](#5-forensics-labs--vídeo-rede-e-perfil-br-2047)

---

## 1. Segurança Ofensiva vs. Defensiva (Conceitos Iniciais)

### Segurança Ofensiva (Pentest)
- **Enumeração de Diretórios (`dirb`):** Ferramenta de linha de comando que testa listas de palavras (*wordlists*) no final de uma URL (`http://site.thm`) para identificar diretórios e páginas ocultas.
  - `CODE: 200` — Página encontrada e acessível (ex.: `/bank-transfer`).
  - `CODE: 301` — Diretório existente com redirecionamento (ex.: `/images`).
- **Segurança por Obscuridade:** Ocultar um link no menu não impede acesso direto pela URL; a proteção real exige autenticação e controle de acesso.
- **Pesquisa de Vulnerabilidades (CVE e PoC):**
  - **CVE:** Identificador padrão de vulnerabilidades públicas conhecidas (ex.: `CVE-2026-1337`).
  - **PoC (*Proof of Concept*):** Script ou demonstração (ex.: `exploit.py`) usada para validar a existência da falha.

### Segurança Defensiva (SOC)
- **SOC (*Security Operations Center*):** Equipe responsável por monitoramento contínuo, detecção, investigação e resposta a incidentes.
- **Força Bruta (*Bruteforcing*):** Tentativa automatizada de autenticação testando combinações de credenciais.
- **Inteligência de Ameaças (*Threat Intelligence*):** Coleta e correlação de indicadores de comprometimento (IP, alvo, vetor, atribuição) para bloqueio e prevenção.

---

## 2. Fundamentos de Linux (Parte 1)

### Conceitos do Terminal
- **Terminal (CLI):** Interface de linha de comando para administração e automação sem depender de GUI.
- **Case Sensitive:** Diferencia maiúsculas de minúsculas (`THM` != `thm`).
- **Atalhos úteis:**
  - `Ctrl + C` — Interrompe o processo em execução.
  - `Tab` — Autocompleta caminhos e nomes de arquivos.

### Comandos Básicos
| Comando | Significado | Função | Exemplo |
| :--- | :--- | :--- | :--- |
| `whoami` | *Who am I?* | Exibe o usuário atual da sessão. | `whoami` |
| `echo` | Ecoar | Imprime textos ou variáveis na saída padrão. | `echo "hello world"` |
| `sudo` | *Superuser Do* | Executa comandos com privilégios elevados. | `sudo dirb http://alvo.thm` |

### Navegação e Leitura de Arquivos
| Comando | Significado | Função | Exemplo |
| :--- | :--- | :--- | :--- |
| `ls` | *List* | Lista arquivos e diretórios. | `ls` |
| `cd` | *Change Directory* | Troca o diretório atual. | `cd folder1` |
| `pwd` | *Print Working Directory* | Mostra o caminho absoluto atual. | `pwd` |
| `cat` | *Concatenate* | Exibe o conteúdo de arquivos de texto. | `cat passwords.txt` |

### Pesquisa e Filtragem
| Comando | Função | Exemplo |
| :--- | :--- | :--- |
| `find` | Localiza arquivos por nome na árvore de diretórios. | `find -name passwords.txt` |
| `grep` | Filtra padrões ou linhas em arquivos e logs. | `grep "THM" access.log` |

> **Nota:** `grep -i` ignora diferença entre maiúsculas e minúsculas.

### Operadores de Redirecionamento e Controle
| Operador | Função | Comportamento | Exemplo |
| :--- | :--- | :--- | :--- |
| `&` | Background | Roda o comando em segundo plano e libera o prompt. | `comando &` |
| `&&` | Encadeamento condicional | Executa o próximo comando apenas se o anterior retornar sucesso. | `comando1 && comando2` |
| `>` | Sobrescrever | Grava a saída no arquivo substituindo o conteúdo anterior. | `echo "TryHackMe" > thm` |
| `>>` | Anexar | Adiciona a saída ao final do arquivo preservando o conteúdo. | `echo "thm" >> thm` |

---

## 3. Linux Fundamentals Part 2

- **Task 5 (Sistema de arquivos e navegação):** `THM{FILESYSTEM}`
- **Task 6 (Cópia e manipulação de arquivos):** `THM{COPY-MASTER}`
- **Task 7 (Troca de usuário e contexto de privilégios):** `THM{SU_USER2}`

---

## 4. Forensics Labs — Hardware Triage (`CB-0047`)

- **Flag:** `THM{c0ld_b00t_c0mpl3t3}`
- **Pontos de triagem aplicados:**
  - Evitar HDD mecânico no boot quando o objetivo é resposta rápida de triagem.
  - Conferir compatibilidade de peças para evitar falhas de POST.
  - Validar conectividade de rede antes da coleta/análise.
  - Alinhar a máquina ao tipo de carga (evitando gargalos de CPU/GPU/I/O).

---

## 5. Forensics Labs — Vídeo, Rede e Perfil (`BR-2047`)

### Task 1 — Reparo de Vídeo 4K (`Video Processor`)
- **Testes de capacidade:**
  - **Notebook:** falhou por limitação térmica/sustentada em carga 4K.
  - **Desktop comum:** falhou por falta de poder gráfico para o reparo.
  - **Workstation (GPU dedicada):** concluiu o processamento (`1920x1440`, `29.97 FPS`, `8-bit`, `H.264`, `00:00:29:22`, `892` frames).
- **Evidência:** `CAM 07 - OFFICE` em `2025-05-18 21:43:27` (frame `123/892`), registrando intervenção física em gabinete de PC.

### Correlação de Rede (`office-server`)
- **Comando:** `grep "21:43" /var/log/network.log`
- **IoC:** `197.45.82.16` (IP associado à janela da intrusão).

### Task 3 — Recuperação de Perfil de Navegador (`evidence_alias.txt`)
- **Aquisição:** coleta local na *meeting room* com notebook na bateria conectado ao gabinete danificado (sem movimentar o equipamento).
- **Metadados:** Caso `BR-2047`, data `11-05-2025`, equipe `Forensics Unit 7`.
- **Achado:** `GHOST FOX` (registrado no *case file*).
