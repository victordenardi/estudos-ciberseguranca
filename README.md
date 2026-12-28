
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

