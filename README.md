
# Caderno de Estudos — Cibersegurança e Linux

Repositório dedicado às minhas anotações práticas, comandos e resumos de laboratórios realizados na plataforma **TryHackMe**.

---

## 1. Segurança Ofensiva vs. Defensiva (Conceitos Iniciais)

### Segurança Ofensiva (Pentest)
* **Enumeração de Diretórios (`dirb`):** Ferramenta de linha de comando que testa listas de palavras (*wordlists*) no final de uma URL (`http://site.thm`) para identificar diretórios e páginas ocultas.
  * `CODE: 200` — Página encontrada e acessível (ex.: `/bank-transfer`).
  * `CODE: 301` — Diretório existente com redirecionamento (ex.: `/images`).
* **Segurança por Obscuridade:** Apenas ocultar o link de uma página no menu principal não impede o acesso direto pela URL. A mitigação exige **autenticação (login)** e controle de acesso adequado.
* **Pesquisa de Vulnerabilidades (CVE e PoC):**
  * **CVE:** Identificador padrão de vulnerabilidades públicas conhecidas (ex.: `CVE-2026-1337`).
  * **PoC (*Proof of Concept*):** Script ou código de demonstração (ex.: `exploit.py`) usado para comprovar a existência de uma falha.

### Segurança Defensiva (SOC)
* **SOC (*Security Operations Center*):** Equipe responsável pelo monitoramento contínuo, detecção, investigação e resposta a incidentes de segurança.
* **Força Bruta (*Bruteforcing*):** Tentativa automatizada de obter acesso testando múltiplas combinações de credenciais em formulários de autenticação.
* **Inteligência de Ameaças (*Threat Intelligence*):** Coleta, análise e registro de indicadores de comprometimento (IP de origem, grupo atacante, página alvo e vetor de ataque) para bloqueio e prevenção de incidentes futuros.

---

## 2. Fundamentos de Linux (Parte 1)

### Conceitos do Terminal
* **Terminal (CLI):** Interface de linha de comando utilizada para administração de sistemas e execução de ferramentas sem interface gráfica.
* **Case Sensitive:** O sistema diferencia caracteres **MAIÚSCULOS** de **minúsculos** (`THM` é diferente de `thm`).
* **Atalhos úteis:**
  * `Ctrl + C` — Interrompe um processo em execução no terminal.
  * `Tab` — Autocompleta nomes de arquivos e diretórios.

### Comandos Básicos
| Comando | Significado | Função | Exemplo |
| :--- | :--- | :--- | :--- |
| `whoami` | *Who am I?* | Exibe o usuário atualmente logado no sistema. | `whoami` |
| `echo` | Ecoar | Imprime textos ou variáveis na saída padrão (use aspas para frases). | `echo "hello world"` |
| `sudo` | *Superuser Do* | Executa comandos com privilégios de superusuário (administrador). | `sudo dirb http://alvo.thm` |

### Navegação e Leitura de Arquivos
| Comando | Significado | Função | Exemplo |
| :--- | :--- | :--- | :--- |
| `ls` | *List* | Lista arquivos e diretórios do local atual. | `ls` |
| `cd` | *Change Directory* | Altera o diretório atual de trabalho. | `cd folder1` |
| `pwd` | *Print Working Directory* | Exibe o caminho absoluto do diretório atual. | `pwd` |
| `cat` | *Concatenate* | Lê e exibe o conteúdo de arquivos de texto no terminal. | `cat passwords.txt` |

### Pesquisa e Filtragem
| Comando | Função | Exemplo |
| :--- | :--- | :--- |
| `find` | Localiza arquivos pelo nome dentro da árvore de diretórios. | `find -name passwords.txt` |
| `grep` | Filtra padrões ou palavras específicas dentro de arquivos (muito usado na análise de logs). | `grep "THM" access.log` |

> **Nota:** A flag `-i` (`grep -i "thm" access.log`) ignora a distinção entre maiúsculas e minúsculas durante a busca.

### Operadores de Redirecionamento e Controle
| Operador | Função | Comportamento | Exemplo |
| :--- | :--- | :--- | :--- |
| `&` | Segundo plano (*Background*) | Executa o comando em segundo plano, liberando o prompt imediatamente. | `comando &` |
| `&&` | Encadeamento condicional | Executa o segundo comando somente após a conclusão bem-sucedida do primeiro. | `comando1 && comando2` |
| `>` | Redirecionamento (Sobrescrever) | Grava a saída do comando em um arquivo, substituindo o conteúdo existente. | `echo "TryHackMe" > thm` |
| `>>` | Redirecionamento (Anexar) | Adiciona a saída do comando ao final de um arquivo sem apagar o conteúdo anterior. | `echo "thm" >> thm` |


 ---

## 2. Linux Fundamentals Part 2

* **Navegação e Sistema de Ficheiros (`Task 5`):** `THM{FILESYSTEM}`
* **Operações e Cópia de Ficheiros (`Task 6`):** `THM{COPY-MASTER}`
* **Privilégios e Troca de Utilizador (`Task 7`):** `THM{SU_USER2}`

---

## 3. Forensics Labs — Hardware Triage (`CB-0047`)

* **Flag:** `THM{c0ld_b00t_c0mpl3t3}`
* **Lições de Triagem:**
  * Evitar discos mecânicos (`HDD`) no arranque para garantir desempenho adequado.
  * Validar compatibilidade de componentes para evitar falhas de `POST`.
  * Garantir conectividade de rede funcional.
  * Adequar o perfil de hardware à carga de trabalho exigida pela tarefa.

---

## 4. Forensics Labs — Vídeo, Rede e Perfil (`BR-2047`)

### Task 1 — Reparação de Vídeo 4K (`Video Processor`)
* **Gargalos de Hardware:**
  * **Portátil:** falhou por não ter capacidade térmica/sustentada para processamento pesado de vídeo 4K.
  * **Desktop comum:** falhou por não possuir poder gráfico suficiente.
  * **Estação adequada (GPU dedicada):** processamento concluído com sucesso (`1920x1440`, `29.97 FPS`, `8-bit`, `H.264`, duração `00:00:29:22`, `892` frames)[cite: 4].
* **Evidência Visual:** `CAM 07 - OFFICE` registada em `2025-05-18 21:43:27` (frame `123/892`), mostrando adulteração física num gabinete de PC[cite: 4].

### Correlação de Rede (`office-server`)
* **Comando executado:** `grep "21:43" /var/log/network.log`[cite: 5]
* **Indicador de Compromisso (IoC):** `Hacker IP: 197.45.82.16`[cite: 5]

### Task 3 — Recuperação de Perfil de Navegador (`evidence_alias.txt`)
* **Método:** aquisição forense no local (*meeting room*) ligando um portátil a bateria diretamente ao computador danificado[cite: 6].
* **Metadados do Processo:** Caso `BR-2047`, data `11-05-2025`, equipa `Forensics Unit 7`[cite: 7].
* **Indicador Extraído:** `Hacker Alias: GHOST FOX` (anexado ao *case file*)[cite: 7].

