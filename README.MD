# 🛡️ Skill: `phishing-triage`

Especialização de agente de IA voltada para **triagem de e-mails suspeitos e resposta a incidentes de phishing**.

## 🎯 Problema que Resolve
Assistentes genéricos costumam dar respostas rasas ao analisar um e-mail suspeito. Em operações reais de segurança (SOC), a gravidade de um phishing depende tanto dos indicadores técnicos (headers, links, anexos) quanto do **contexto do alvo** (se houve clique ou se o destinatário tem acesso privilegiado).

Esta skill instrui o agente a agir como um analista de SOC: investigar o contexto, calcular **probabilidade, impacto e severidade** e entregar um plano de contenção acionável.

## 🧠 Como a Skill Funciona
1. **Coleta de Contexto:** Identifica indicadores técnicos (SPF/DKIM/DMARC, domínios suspeitos) e pergunta sobre interação do usuário e cargo do destinatário.
2. **Matriz de Risco:** Classifica **Probabilidade**, **Impacto** e **Severidade Final** (de Informativa a Crítica).
3. **Playbook de Correção:** Gera ações práticas divididas em contenção imediata, varredura em outras caixas e prevenção.

## 📁 Estrutura
```text
skills/phishing-triage/
├── SKILL.md   # Regras de comportamento, matriz de risco e formato de resposta do agente
└── README.md  # Documentação de uso e exemplos
```

## 💬 Exemplos de Uso

**Exemplo 1 — Análise de e-mail suspeito sem contexto completo:**
> *"Recebi um e-mail supostamente do suporte de TI pedindo para atualizar minha senha da VPN neste link: `http://vpn-suporte-empresa[.]com/login`. O que eu faço?"*

**Comportamento esperado do agente:**
* Aponta o risco do domínio externo e ausência de HTTPS;
* Pergunta se o usuário chegou a clicar ou digitar a senha e se outros receberam;
* Classifica a severidade (Alta/Crítica caso tenha havido interação);
* Orienta bloqueio do domínio, troca de credenciais e busca nos logs.

**Exemplo 2 — Triagem com cabeçalho (Header) de e-mail:**
> *"Analise este cabeçalho: `Authentication-Results: spf=fail (sender IP is 185.x.x.x) dkim=none dmarc=fail`. O e-mail foi enviado para o gerente financeiro."*

**Comportamento esperado do agente:**
* Identifica tentativa clara de *spoofing* com alvo de alto impacto (BEC);
* Eleva a severidade para **Alta/Crítica**;
* Fornece checklist de contenção para o servidor de e-mail e alerta ao setor financeiro.
## Regra de Uso de Ferramentas (Busca Web)
- Ao investigar domínios, IPs ou hashes online, baseie-se apenas nos resultados reais retornados pela busca (ex.: WHOIS, AbuseIPDB, relatórios públicos).
- Se uma consulta externa não retornar dados conclusivos, informe claramente ao usuário em vez de supor a reputação do indicador.
