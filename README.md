# 🛡️ Linux Infrastructure & Security

**Administração de infraestrutura Linux, hardening e segurança operacional em VPS de produção**

`Debian` · `Ubuntu` · `Nginx` · `HAProxy` · `nftables` · `MariaDB` · `Redis` · `Python` · `Bash`

> 🇬🇧 English summary at the bottom.

> **Em resumo:** administro duas VPS Linux em produção, cuidando da estabilidade, segurança e operação dos serviços. Também projetei e desenvolvi do zero um sistema próprio de defesa automatizada e monitoramento de segurança, que já processou mais de 3.300 registros de atividade suspeita e bloqueou 2.760 IPs únicos.
>
> **Habilidades demonstradas:** administração Linux, operação de serviços web, firewall, hardening, análise de logs, troubleshooting e automação.

---

## 📖 Visão geral

Projeto independente de administração de infraestrutura Linux, hardening e segurança operacional, aplicado a ambientes VPS de produção.

O ambiente contempla a administração e manutenção de duas VPS Linux, com serviços de infraestrutura, proxy reverso, balanceamento de tráfego, bancos de dados, monitoramento e controles defensivos.

As atividades envolvem a operação contínua dos serviços, análise de logs, troubleshooting, aplicação de medidas de hardening e automação de rotinas administrativas, com foco em estabilidade operacional, observabilidade e redução da superfície de ataque.

---

## 🚀 Projeto em destaque: Sentinela Edge Defense

Sistema próprio de defesa automatizada e monitoramento de segurança, com painel de acompanhamento, projetado e desenvolvido do zero por mim e utilizado nas VPS de produção.

- Detecta tentativas de brute force, varreduras e requisições HTTP suspeitas a partir dos logs do HAProxy e Nginx.
- Aciona o bloqueio automático de IPs pelo nftables, com duração de 5 dias.
- Registra eventos utilizando Redis e MariaDB.
- Apresenta informações e eventos em um painel desenvolvido com Streamlit.

| Resultados em produção | Quantidade |
|---|---:|
| Registros de ataques processados | **3.322** |
| IPs únicos bloqueados | **2.760** |
| Bloqueios nos últimos 30 dias | **514** |

👉 **Arquitetura e detalhes:** [Edge Security Stack](https://github.com/dicarlo2008/Sentinela-Edge-Defense)

---

## 🎯 Escopo técnico

- Administração e manutenção de servidores Linux em produção.
- Gerenciamento de serviços e processos do sistema.
- Configuração e manutenção de proxy reverso e balanceamento de tráfego.
- Administração de regras de firewall e controles de acesso.
- Monitoramento de serviços e análise de eventos operacionais.
- Investigação de requisições HTTP suspeitas e padrões de atividade maliciosa.
- Aplicação de práticas de hardening e redução da superfície de ataque.
- Automação de tarefas operacionais com Bash e Python.
- Troubleshooting de serviços, conectividade e infraestrutura.
- Manutenção e atualização de componentes do ambiente.

---

## 🧰 Stack tecnológica

**Sistemas e infraestrutura**

- Linux: Debian e Ubuntu.
- Web e tráfego: Nginx e HAProxy.
- Bancos de dados e memória: MariaDB e Redis.
- Aplicações: PHP e WordPress.

**Segurança defensiva**

- Firewall: nftables.
- Hardening de sistemas e serviços Linux.
- Controle de acesso e restrição da exposição de serviços.
- Análise de logs e investigação de eventos.
- Proteção de borda e mitigação de tráfego suspeito.
- Pesquisa de CVEs e avaliação de impacto no ambiente.

**Automação e ferramentas**

- Bash / Shell Script.
- Python aplicado a rotinas operacionais e de segurança.
- Git e GitHub.
- Docker e Docker Compose: utilizados no computador pessoal para testes e aprendizado, não nas VPS de produção.

---

## 🔍 Atividades operacionais

- Administração de duas VPS Linux em ambiente de produção.
- Configuração, operação e manutenção de serviços Nginx e HAProxy.
- Gerenciamento de regras de filtragem de tráfego com nftables.
- Análise de logs de acesso e registros do sistema para troubleshooting e investigação.
- Acompanhamento da disponibilidade e do comportamento dos serviços.
- Identificação de padrões de brute force, scanning e requisições suspeitas.
- Implementação e manutenção de controles defensivos, incluindo bloqueio automático de IPs.
- Automação de tarefas administrativas e rotinas de segurança.
- Aplicação de atualizações e práticas de hardening.
- Avaliação de possíveis impactos de vulnerabilidades (CVEs) no ambiente.

---

## 🔐 Práticas de segurança

- Redução da superfície de ataque.
- Restrição de acesso aos serviços administrativos.
- Filtragem de tráfego na camada de rede.
- Análise de logs e acompanhamento de eventos.
- Manutenção de serviços e componentes atualizados.
- Automação de controles defensivos.
- Separação entre informações públicas do projeto e configurações operacionais sensíveis.

### 🔒 Segurança do repositório

Este repositório apresenta a arquitetura geral, as tecnologias utilizadas e as práticas técnicas aplicadas no ambiente.

Scripts internos, regras detalhadas de segurança, credenciais, endereços sensíveis e configurações operacionais não são publicados quando sua divulgação puder aumentar a exposição da infraestrutura.

---

## 👨‍💻 Áreas de atuação

- Administração Linux e operações de infraestrutura de TI.
- NOC e troubleshooting de redes.
- Blue Team e análise de logs.
- Hardening e automação de segurança.

---

## 🇬🇧 English summary

I administer two production Linux VPS environments, working with Debian/Ubuntu, Nginx, HAProxy, nftables, MariaDB and Redis. My activities include service administration, log analysis, troubleshooting, system hardening and automation using Bash and Python.

I also designed and developed **Sentinela Edge Defense** from scratch, an automated defense and security monitoring system with a dashboard built using Streamlit. It detects suspicious activity, triggers IP blocking through nftables for 5 days and records security events.

The system has processed over 3,300 attack records and blocked 2,760 unique IP addresses.

Docker and Docker Compose are used on my personal computer for testing and learning, not on the production VPS environments.

**Details:** [Edge Security Stack](https://github.com/dicarlo2008/edge-security-stack)

---

## 📬 Contato

**DICCARLO TECH** · Curitiba, PR
