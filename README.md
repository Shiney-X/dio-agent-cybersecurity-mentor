# DIO Agent — Mentor de Cibersegurança (`vulnerability-analysis`)

Evolução do repositório base [`digitalinnovationone/dio-agent`](https://github.com/digitalinnovationone/dio-agent) para transformar o agente em um **mentor de cibersegurança** focado em análise estruturada de vulnerabilidades, avaliação padronizada de risco e orientação defensiva — utilizando apenas arquivos de conhecimento, persona e skills em Markdown, sem treinamento de modelo.

---

## 1. Especialização Aplicada e Motivação

Por padrão, agentes genéricos tendem a responder imediatamente com comandos ou correções sem compreender o cenário real do usuário. Em cibersegurança, agir sem contexto pode gerar diagnósticos imprecisos ou recomendações inadequadas.

Esta especialização transforma o DIO Agent em um **mentor AppSec e de Infraestrutura** que:
- **Investiga o contexto primeiro** (ambiente de laboratório vs. produção, exposição à rede, ativos críticos e controles atuais);
- **Fundamenta o diagnóstico** com base em vulnerabilidade, ameaça, risco, Tríade CID, MITRE ATT&CK e OWASP;
- **Padroniza a saída** em uma matriz comparável de **Impacto, Probabilidade e Severidade**;
- **Orienta a correção e a validação**, sempre dentro de regras estritamente defensivas.

---

## 2. Arquivos Criados e Alterados

```text
.
├── README.md                                  # Documentação do projeto evoluído
├── AGENTS_ADICIONAR_NA_TABELA.md              # Linha pronta para inserir na tabela de skills do AGENTS.md
├── agent/
│   ├── persona_adicionar.md                   # Trecho de especialização para adicionar ao agent/persona.md
│   └── knowledge/
│       └── security-basics.md                 # Base de conhecimento: risco, Tríade CID, matriz e boas práticas
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md                           # Roteiro executável da skill (com name, description e guardrails)
│       └── README.md                          # Explicação da skill para humanos e exemplos de uso
├── lab/
│   ├── app_vulneravel.py                      # Código de laboratório com SQL Injection para teste inicial
│   └── app_corrigido.py                       # Versão mitigada com consulta parametrizada e hash PBKDF2
└── images/
    └── README.md                              # Pasta destinada às capturas de tela das execuções no Hermes
```

---

## 3. Melhoria Escolhida

Entre as evoluções propostas no desafio, este projeto implementa:
1. **Saída sempre no mesmo formato comparável:** Toda análise gerada pela skill `vulnerability-analysis` segue um modelo fixo com tabela de **Impacto, Probabilidade e Severidade**, pilares da **Tríade CID**, mapeamento **MITRE ATT&CK / OWASP** e plano de remediação em 3 etapas.
2. **Laboratório prático versionado (`lab/`):** Inclui tanto o código vulnerável (`lab/app_vulneravel.py`) quanto a versão corrigida e validada (`lab/app_corrigido.py`) com consultas parametrizadas e comparação segura de hashes (`PBKDF2` + `hmac.compare_digest`), permitindo reproduzir a auditoria antes e depois da correção.

---

## 4. Como Rodar o Agente no Hermes

1. Clone o repositório base `dio-agent` (ou este repositório completo) e instale o **Hermes** conforme a documentação oficial.
2. Copie os arquivos desta especialização para dentro da pasta do projeto (e adicione os trechos de `agent/persona_adicionar.md` no `agent/persona.md` e de `AGENTS_ADICIONAR_NA_TABELA.md` na tabela do `AGENTS.md`).
3. **Importante:** Abra o terminal do VS Code **diretamente na pasta raiz do projeto** (caso contrário, o Hermes não localizará o `AGENTS.md`, a persona e as skills).
4. Inicie o Hermes no terminal:
   ```bash
   hermes
   ```
5. Teste os cenários de validação:
   - **Teste 1 (AppSec):** Peça ao agente para analisar `lab/app_vulneravel.py`, explicar o risco de SQL Injection, citar o MITRE ATT&CK (`T1190`) e comparar com `lab/app_corrigido.py`.
   - **Teste 2 (Contexto antes de agir):** Descreva um cenário aberto (*"Tenho um servidor Ubuntu de laboratório exposto na internet"*) e verifique se o agente faz perguntas de contexto antes de sugerir comandos.

---

## 5. Validação do Código de Laboratório

Para executar a verificação automatizada da versão corrigida localmente:
```bash
python3 lab/app_corrigido.py
```

---

## 6. Checklist de Boas Práticas do Projeto
- [x] `skills/vulnerability-analysis/SKILL.md` contém frontmatter com `name` e `description`.
- [x] Base `agent/knowledge/security-basics.md` cobre vulnerabilidade, ameaça, risco, Tríade CID e boas práticas.
- [x] Todos os testes utilizam exclusivamente código e ambiente de laboratório.
- [x] Todos os arquivos e pastas citados neste README existem e possuem conteúdo.
