# Matheus Silva

**Infraestrutura, Telecom e Segurança** · Windows Server, Redes e VoIP · Google Cloud · Blue Team

Há 12 anos mantenho servidores, redes e telefonia funcionando em produção. Administrei o Active Directory de um contact center com cerca de 2.000 posições de atendimento e hoje, como analista N2 de telecom e VoIP, resolvo cerca de 500 chamados por mês, sempre indo até a causa raiz.

Aqui ficam os meus laboratórios: ambientes montados do zero, automatizados, versionados no Git e testados. O que já foi executado fica separado do que ainda é só código.

[LinkedIn](https://linkedin.com/in/matheus-s-ti) · [Credly](https://www.credly.com/users/matheus-silva.9791122a) · [E-mail](mailto:matheus.silva.gcp@gmail.com) · [English](README.en.md)

---

| 12 anos | ~2.000 | ~500 / mês | 17 labs |
| :---: | :---: | :---: | :---: |
| em TI, desde 2014 | posições no AD que administrei | chamados N2 de telecom e VoIP | Microsoft e Google Cloud |

---

## Certificações

| Certificação | Emissor | Data |
| --- | --- | --- |
| **NSE 3 Certified in Cybersecurity** (FortiGate 7.6 Operator) | Fortinet | dez 2026 |
| **NSE 2 Certified in Cybersecurity** (Introduction to the Next Generation Firewall) | Fortinet | dez 2026 |
| **NSE 1 Certified in Cybersecurity** (Cybersecurity and Cloud Fundamentals) | Fortinet | dez 2026 |
| **[Applied Skills: identidades e acesso com Microsoft Entra](https://learn.microsoft.com/api/credentials/share/pt-br/MatheusSilva-9260/B75E14075783E890?sharingId=2BF0BCB306789A2F)** | Microsoft | dez 2026 |
| **Fundamentos do Gerenciamento de Projetos** (Predictive) | PMI | dez 2026 |

As da Fortinet e do PMI são verificáveis no meu [perfil do Credly](https://www.credly.com/users/matheus-silva.9791122a); a da Microsoft, pelo link na tabela.

---

## Projetos

### 🛡️ [soc-blue-team-labs](https://github.com/matheuslab-bit/soc-blue-team-labs)

Um SOC em miniatura no Hyper-V: Windows com Sysmon e Linux enviando logs para o Wazuh, regras de detecção próprias e cada caso investigado fechado com relatório de incidente, linha do tempo e mapeamento MITRE ATT&CK.

`Wazuh (SIEM)` `Sysmon` `Windows Event Log` `Regras de detecção` `MITRE ATT&CK` `Triagem de alertas` `Resposta a incidentes`

### 🏢 [microsoft-infra-labs](https://github.com/matheuslab-bit/microsoft-infra-labs)

O ambiente Microsoft de uma empresa, montado do zero no Hyper-V em 10 labs e automatizado com PowerShell. Traz também os scripts e os runbooks que uso no dia a dia.

`Active Directory` `GPO` `DNS` `DHCP` `Servidor de arquivos` `Backup com restauração testada` `Zabbix` `Grafana` `FortiGate`

### ☁️ [google-cloud-portfolio](https://github.com/matheuslab-bit/google-cloud-portfolio)

7 labs de Google Cloud com Terraform, implantados no meu próprio projeto e com o teste de cada um registrado.

`VPC` `VM privada via IAP` `State remoto` `Alertas e orçamento` `Cloud Run` `CI sem chave guardada` `Cloud NAT`

---

## Como eu trabalho

- **Se a tarefa se repete, vira script.** Se muda o ambiente, fica versionada no Git.
- **Backup só vale com teste de restauração.**
- **Toda mudança tem plano de volta** e um runbook para quem vier depois.
- **O chamado termina na causa raiz,** não no sintoma.
- **"Feito" quer dizer "com prova":** nos labs, o que está marcado como executado tem evidência.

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

---

## Estudando agora

- Fortinet **NSE 4 – FortiOS Administrator**
- Google Cloud **Associate Cloud Engineer (ACE)** e **ITIL 4 Foundation**
- Rastreabilidade e auditoria: horário sincronizado, política de auditoria e revisão de acessos
- Execução dos labs Microsoft no Hyper-V, com as evidências de cada um
- Blue Team: detecção e investigação de incidentes no Wazuh, um caso por vez no [soc-blue-team-labs](https://github.com/matheuslab-bit/soc-blue-team-labs)

---

Gosto de conversar sobre infraestrutura, telecom e automação. Me encontre no [LinkedIn](https://linkedin.com/in/matheus-s-ti) ou por [e-mail](mailto:matheus.silva.gcp@gmail.com).
