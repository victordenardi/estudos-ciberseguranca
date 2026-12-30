```text
├── README.md
├── labs/
│   ├── linux-fundamentals-part-2.md
│   ├── forensics-cb-0047.md
│   └── forensics-br-2047.md
└── templates/
    └── incident-note.md
# Caderno de Estudos — Cibersegurança e Linux

Registros práticos de laboratórios do **TryHackMe**, com foco em linha de comando Linux, triagem de hardware e correlação inicial de evidências.

## Laboratórios Documentados
- [Linux Fundamentals Part 2](labs/linux-fundamentals-part-2.md) — navegação, cópia e troca de contexto de usuário (`THM{FILESYSTEM}`, `THM{COPY-MASTER}`, `THM{SU_USER2}`).
- [Forensics Labs — CB-0047](labs/forensics-cb-0047.md) — triagem de hardware e boot (`THM{c0ld_b00t_c0mpl3t3}`).
- [Forensics Labs — BR-2047](labs/forensics-br-2047.md) — gargalos de processamento 4K, filtro em `network.log` (`197.45.82.16`) e coleta de perfil (`GHOST FOX`).

## Base Técnica
- **Sistemas:** Linux (CLI, permissões, redirecionamento) e Windows.
- **Linguagens / Scripts:** Python, Java, JavaScript, C#.
- **Foco atual:** Defesa Cibernética e resposta/análise inicial.
- # Linux Fundamentals Part 2

## Escopo
Consolidação das tarefas finais da sala (Tasks 5, 6 e 7).

## Evidências e Flags
- **Task 5 (Filesystem):** `THM{FILESYSTEM}` — verificação de estrutura e caminhos.
- **Task 6 (Operações de arquivo):** `THM{COPY-MASTER}` — cópia e manipulação sem perda de contexto.
- **Task 7 (Troca de usuário):** `THM{SU_USER2}` — validação de sessão e privilégios.

## Próxima melhoria
Adicionar os comandos exatos usados em cada task e o erro comum que travou a resolução.
# Forensics Labs — Caso CB-0047

## Resumo
Triagem de hardware voltada a evitar falhas de inicialização e gargalos antes da coleta.

## Decisões Aplicadas
- Evitar `HDD` mecânico como unidade principal de boot na triagem.
- Conferir compatibilidade de componentes para prevenir falha de `POST`.
- Validar conectividade de rede antes de prosseguir.
- Alinhar o perfil da máquina à carga de trabalho.

## Resultado
- Flag registrada: `THM{c0ld_b00t_c0mpl3t3}`
- # Forensics Labs — Caso BR-2047

## Timeline e Correlação
- **Vídeo (`CAM 07 - OFFICE`):** `2025-05-18 21:43:27` (frame `123/892`, `1920x1440`, `29.97 FPS`, `8-bit`, `H.264`, `892` frames) — registro de intervenção física em gabinete.
- **Rede (`office-server`):** `grep "21:43" /var/log/network.log` → `197.45.82.16`.
- **Perfil (`evidence_alias.txt`):** coleta local na *meeting room* com notebook na bateria conectado ao gabinete danificado; caso `BR-2047` (`11-05-2025`, `Forensics Unit 7`), alias `GHOST FOX`.

## Gargalos Observados
- **Notebook:** abortou reparo 4K por limitação térmica/sustentada.
- **Desktop comum:** sem capacidade gráfica suficiente para o reparo.
- **Workstation (GPU dedicada):** concluiu o processamento do lote.
- # Caso / Lab: <ID ou Nome>

- **Data:** YYYY-MM-DD
- **Ambiente / Host:**
- **Hipótese inicial:**

## Comandos Executados
```bash
# comando
IP / Hash / Usuário / Caminho:
### Como aplicar de uma vez no terminal
```bash
mkdir -p labs templates
git status
  git add README.md labs/ templates/
git commit -m "refactor(repo): split README into labs/ index and add incident template"
git push
