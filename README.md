# Matheus Silva

**Infraestrutura, Segurança e Telecom** · SIEM e Fortinet · Active Directory · Google Cloud · IA aplicada

[![LinkedIn](https://img.shields.io/badge/LinkedIn-matheus--s--ti-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/matheus-s-ti)
[![Credly](https://img.shields.io/badge/Credly-certificações-FF6B00?style=flat-square&logo=credly&logoColor=white)](https://www.credly.com/users/matheus-silva.9791122a)
[![E-mail](https://img.shields.io/badge/E--mail-contato-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:matheus.silva.gcp@gmail.com)
[![English](https://img.shields.io/badge/README-English-555555?style=flat-square)](README.en.md)

Trabalho com TI desde 2014, mantendo servidores, redes e telefonia em produção. Administrei o Active Directory de um contact center com cerca de 2.000 estações de trabalho e hoje atuo como analista N2 de telecom e VoIP, com cerca de 500 chamados por mês.

Além dos chamados, criei as ferramentas que o NOC usa no dia a dia: alertas no WhatsApp, base de conhecimento com analisador de logs, um softphone de testes e o servidor que roda tudo isso. Abaixo estão esses projetos e os meus laboratórios de infraestrutura, segurança e nuvem.

---

| 12 anos | ~2.000 | ~500 / mês | 4 ferramentas | 17 labs |
| :---: | :---: | :---: | :---: | :---: |
| em TI, desde 2014 | estações de trabalho no AD (contact center) | chamados N2 de telecom e VoIP | criadas para o NOC | Microsoft e Google Cloud |

---

## Projetos na operação

Ferramentas que criei do zero para o NOC da operadora de telecom onde trabalho. O código é interno; aqui fica o que cada uma entrega.

### Alertas do NOC no WhatsApp

> **Resultado:** a equipe fica sabendo de uma queda de interconexão no celular, na hora, sem precisar estar olhando o painel.

- Liguei os alertas do Grafana a um webhook em Python que envia as mensagens pela Evolution API
- O retorno de cada chamado vai direto no privado de quem o abriu
- Deduplicação para o mesmo alerta não chegar duas vezes; nada exposto à internet

`Grafana` `Python` `Webhook` `Docker` `Evolution API` `Debian`

### Base de conhecimento e analisador de logs

> **Resultado:** casos, procedimentos e avisos da equipe num só lugar, e um analisador que separa o que o log mostra do que é hipótese de diagnóstico.

- Aplicação web em Python (Starlette) com SQLite, acessível só pela rede da empresa
- Coberta por 76 testes automatizados

`Python` `Starlette` `JavaScript` `SQLite` `Testes automatizados` `Debian 12`

### NOC Phone

> **Resultado:** testes de chamada e de qualidade de áudio feitos direto no softphone, sem depender de captura manual de pacotes.

- Softphone desktop escrito do zero em C++17 com Qt 6 e PJSIP
- Gráficos de jitter e perda de pacote; build portátil para Windows

`C++17` `Qt 6` `PJSIP` `Git`

### Servidor Linux das automações

> **Resultado:** uma base única e segura onde rodam as ferramentas acima.

- Debian 12 com os serviços em contêineres Docker
- Firewall com regras por IP e porta, administração por SSH e nada publicado fora da rede da empresa

`Debian 12` `Docker` `Firewall` `SSH`

---

## Laboratórios e projetos pessoais

Montados do zero no meu próprio ambiente, cada um com evidência de execução.

### [soc-blue-team-labs](https://github.com/matheuslab-bit/soc-blue-team-labs)

> **Destaque:** cada caso investigado é fechado com relatório de incidente, linha do tempo e mapeamento MITRE ATT&CK, como num SOC de verdade.

SOC em miniatura no Hyper-V: Windows com Sysmon e Linux enviando logs para o Wazuh, com regras de detecção próprias.

`Wazuh (SIEM)` `Sysmon` `Windows Event Log` `Regras de detecção` `MITRE ATT&CK` `Triagem de alertas` `Resposta a incidentes`

### [microsoft-infra-labs](https://github.com/matheuslab-bit/microsoft-infra-labs)

> **Destaque:** um ambiente Microsoft corporativo inteiro em 10 labs, automatizado com PowerShell.

Active Directory, GPO, servidor de arquivos, backup com restauração testada, monitoramento e segmentação com FortiGate, com os scripts e runbooks que uso no dia a dia.

`Active Directory` `GPO` `DNS` `DHCP` `Servidor de arquivos` `Backup com restauração testada` `Zabbix` `Grafana` `FortiGate`

### [google-cloud-portfolio](https://github.com/matheuslab-bit/google-cloud-portfolio)

> **Destaque:** 7 labs provisionados com Terraform, com VM sem IP público e CI sem chave guardada.

Cada lab foi aplicado no meu próprio projeto do Google Cloud e tem teste documentado.

`VPC` `VM privada via IAP` `State remoto` `Alertas e orçamento` `Cloud Run` `CI sem chave guardada` `Cloud NAT`

### Laboratório de IA local

> **Destaque:** um LLM rodando offline no meu computador, ligado a um agente que executa tarefas.

Gemma 4 servido pelo LM Studio e conectado ao agente OpenClaw, que lê arquivos, executa comandos e automatiza tarefas. Também testei modelos maiores com llama.cpp para entender até onde o meu hardware aguenta.

`LLM local` `Gemma 4` `LM Studio` `llama.cpp` `OpenClaw` `n8n self-hosted`

---

## Certificações

<p align="center">
  <a href="https://www.credly.com/badges/d7a18f9a-feba-4501-8497-ea1139e4c540/public_url"><img src="https://images.credly.com/images/7ca06297-1543-4ed2-b9fc-7f0af8635700/blob" width="100" alt="Fortinet NSE 3" title="Fortinet NSE 3"></a>
  <a href="https://www.credly.com/badges/c3e1afaf-12c9-42da-96c3-9af8376e771e/public_url"><img src="https://images.credly.com/images/453a3ef3-b400-4840-91b1-2f1f5157e015/blob" width="100" alt="FortiGate 7.6 Operator" title="FortiGate 7.6 Operator"></a>
  <a href="https://www.credly.com/badges/731c2073-637e-4058-bad1-660351be848d/public_url"><img src="https://images.credly.com/images/a30952f3-f354-4233-b02a-690ffe95d190/blob" width="100" alt="Fortinet NSE 2" title="Fortinet NSE 2"></a>
  <a href="https://www.credly.com/badges/5aa06903-7ab5-4eba-bcde-f6eb7dfcbe8a/public_url"><img src="https://images.credly.com/images/4fc5467f-f84d-43e6-b823-13b6be3e80f6/blob" width="100" alt="Introduction to the Next Generation Firewall" title="Introduction to the Next Generation Firewall"></a>
  <a href="https://www.credly.com/badges/fa65633c-3712-45e4-a09b-f343c6ad8e16/public_url"><img src="https://images.credly.com/images/0dc7965b-8507-4312-9c12-1add6c50fa49/blob" width="100" alt="Fortinet NSE 1" title="Fortinet NSE 1"></a>
  <a href="https://www.credly.com/badges/f7c92404-5bda-463d-a33c-ae4c5fc6f559/public_url"><img src="https://images.credly.com/images/86f2702d-4c21-4d3a-af71-f581a9e62e12/blob" width="100" alt="Cybersecurity and Cloud Fundamentals" title="Cybersecurity and Cloud Fundamentals"></a>
  <a href="https://www.credly.com/badges/7e325f73-821e-4aa7-880e-a520a6428fed/public_url"><img src="https://images.credly.com/images/d9e8d66f-bd2d-4776-98d9-8be75d83f393/image.png" width="100" alt="PMI Project Management Fundamentals" title="PMI Project Management Fundamentals"></a>
</p>

<p align="center">
  <a href="https://learn.microsoft.com/api/credentials/share/pt-br/MatheusSilva-9260/B75E14075783E890?sharingId=2BF0BCB306789A2F"><img src="https://img.shields.io/badge/Microsoft_Applied_Skills-Microsoft_Entra_ID-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="Microsoft Applied Skills: Microsoft Entra ID"></a>
</p>

| Emissor | Certificação | Ano |
| --- | --- | :---: |
| Fortinet | **NSE 3** · FortiGate 7.6 Operator | 2026 |
| Fortinet | **NSE 2** · Next Generation Firewall | 2026 |
| Fortinet | **NSE 1** · Cybersecurity and Cloud Fundamentals | 2026 |
| Microsoft | **[Applied Skills](https://learn.microsoft.com/api/credentials/share/pt-br/MatheusSilva-9260/B75E14075783E890?sharingId=2BF0BCB306789A2F)** · Identidade e acesso com Microsoft Entra ID | 2026 |
| PMI | **Project Management Fundamentals** · Predictive | 2026 |

---

## Como eu trabalho

| | |
| --- | --- |
| **Automação** | Tarefa repetitiva vira script. Configurações ficam documentadas, com histórico de cada alteração. |
| **Backup testado** | Backup só conta depois de uma restauração bem-sucedida. |
| **Mudança segura** | Toda alteração tem plano de rollback e documentação para quem assumir depois. |
| **Causa raiz** | Chamado fecha quando o problema é resolvido na origem, não quando o sintoma some. |
| **Evidência** | Nos labs, cada etapa concluída tem registro: print, log ou saída de comando. |
| **IA como apoio** | Uso assistentes de IA para acelerar código e documentação. Arquitetura, testes e validação ficam comigo. |

---

## Tecnologias

| Área | O que uso |
| --- | --- |
| **Sistemas operacionais** | Windows Server, Windows 10/11, Linux (Debian, Ubuntu) |
| **Virtualização** | Hyper-V: criação de VMs, checkpoints e backup |
| **Identidade e serviços** | Active Directory, GPO, DNS, DHCP e servidor de arquivos com permissão por grupo |
| **Redes e segurança** | TCP/IP, VLAN, VPN, FortiGate, switches gerenciáveis, acesso sem IP público (IAP) |
| **Monitoramento** | Zabbix, PRTG e Grafana, com alertas por e-mail |
| **Telecom** | SIP e VoIP, diagnóstico de qualidade de voz |
| **Nuvem** | Google Cloud: VPC, Compute Engine, Cloud Storage, Cloud Run, IAM, Monitoring |
| **Automação** | PowerShell, Terraform, JavaScript (Node.js), Bash, Python, Docker e GitHub Actions |
| **IA aplicada** | LLM local (Gemma 4 no LM Studio, llama.cpp), agente OpenClaw, n8n self-hosted |

---

## Estudando agora

- Microsoft Applied Skills **Defend against cyberthreats with Microsoft Defender XDR**
- Segurança: **SC-900**, **SC-200 (Security Operations Analyst)** e **CompTIA Security+**
- Fortinet **NSE 4 – FortiOS Administrator**
- Oracle **OCI Foundations Associate**: curso concluído, falta a prova
- IA: **Azure AI Fundamentals (AI-901)**, depois **AI-103 (Azure AI Apps and Agents Developer)**
- Google Cloud **Associate Cloud Engineer (ACE)** e **ITIL 4 Foundation**
- Auditoria no Windows Server: sincronização de horário, política de auditoria e revisão de acessos
- Execução dos labs Microsoft no Hyper-V, com as evidências de cada um
- Blue Team: detecção e investigação de incidentes no Wazuh, um caso por vez no [soc-blue-team-labs](https://github.com/matheuslab-bit/soc-blue-team-labs)

---

Gosto de conversar sobre infraestrutura, telecom e automação. Me encontre no [LinkedIn](https://linkedin.com/in/matheus-s-ti) ou por [e-mail](mailto:matheus.silva.gcp@gmail.com).
