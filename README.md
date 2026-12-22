# Pedro Henrique Ferrante Prado

Analista de Sistemas em formação em Defesa Cibernética na FIAP, com foco em **segurança da informação**: detecção e resposta a incidentes, forense, pentest, segurança web e mobile e desenvolvimento seguro com apoio de IA.

Busco vaga júnior ou estágio em cibersegurança e segurança da informação: SOC, resposta a incidentes, pentest, AppSec ou automação com IA.

- Portfólio: https://ferranteabc.github.io/meu-portfolio/
- LinkedIn: https://www.linkedin.com/in/pedro-henrique-ferrante-prado-128123230/
- Contato e currículo em PDF: https://ferranteabc.github.io/meu-portfolio/#contato

## Em destaque: Merreca

App Android de controle de gastos, offline e com banco cifrado. Projeto pessoal, desenvolvido com apoio de IA (Claude Code).

**Em breve na Google Play.** Hoje roda como APK no Android, em uso diário.

- **O que faz:** contas e cartões com fatura e parcelas, limites por categoria, gastos fixos, agenda de boletos com lembretes, relatórios e widget na tela inicial.
- **Como foi construído:** React Native, Expo e TypeScript, SQLite com migrações versionadas e um módulo nativo em Kotlin que lança compras a partir dos avisos de apps de banco, com a permissão do usuário.
- **Assistente por texto:** entende "uber 27" ou "tênis 600 em 3x" com um interpretador de regras próprio, sem API nem modelo de IA pago.
- **Segurança:** SQLCipher com chave no Android Keystore, backup em AES-256-GCM, biometria ou PIN e modelo de ameaças STRIDE com 16 ameaças.

[Ver o código e o modelo de ameaças](https://github.com/FerranteAbc/merreca)

## O que está documentado aqui

Todos os testes foram feitos em laboratório próprio, em ambiente de homologação da faculdade ou em plataformas de CTF. Cada repositório tem comandos, evidências e write-ups.

| Repositório | O que é |
| :--- | :--- |
| [lab-soc-wazuh](https://github.com/FerranteAbc/lab-soc-wazuh) | Laboratório de detecção com Wazuh (SIEM) no Hyper-V: força bruta SSH detectada e mapeada para MITRE ATT&CK, com bloqueio do IP por resposta ativa logo após o login. |
| [merreca](https://github.com/FerranteAbc/merreca) | App Android de controle de gastos em React Native e TypeScript, feito com apoio de IA (Claude Code): banco cifrado com SQLCipher, modelo de ameaças STRIDE e roteiro de pentest do APK. |
| [CTF-Fase-4-Web-Mobile-Exploitation](https://github.com/FerranteAbc/CTF-Fase-4-Web-Mobile-Exploitation) | CTF FIAP Web & Mobile Exploitation: 20 desafios, 10 de análise estática de APK e 10 sobre testes de segurança de aplicações. |
| [Cyber-Defense-Project](https://github.com/FerranteAbc/Cyber-Defense-Project) | Avaliação de segurança de uma aplicação web em homologação (FIAP Challenge 2026): 4 achados classificados em CVSS v3.1, plano de correção e critério de reteste. |
| [Global-Solution-CTF-Forense-DFIR](https://github.com/FerranteAbc/Global-Solution-CTF-Forense-DFIR) | CTF Global Solution FIAP (3º semestre): 15 desafios de forense digital e resposta a incidentes, com logs Sysmon, memória (Volatility 3), disco ext2/ext3 e NTFS e imagens AD1. |
| [FIAP-CTF-Write-ups-Solu-es-de-Ciberseguran-a](https://github.com/FerranteAbc/FIAP-CTF-Write-ups-Solu-es-de-Ciberseguran-a) | CTF Trilha 1 (9 desafios de OSINT, threat intelligence e forense de redes, com mapeamento para MITRE ATT&CK), Wargames 2TDCOR (20 desafios de pentest, protocolos e forense) e laboratório com Kali Linux e Metasploitable 2. |
| [Global-Solution-CTF-Wargames](https://github.com/FerranteAbc/Global-Solution-CTF-Wargames) | CTF Global Solution FIAP: 15 desafios resolvidos, com um write-up por desafio (forense de rede, firmware, análise de scripts, criptografia e esteganografia). |
| [Firmware-Reversing-IoT-Security-Forensics](https://github.com/FerranteAbc/Firmware-Reversing-IoT-Security-Forensics) | Segurança IoT e engenharia reversa de firmware com OWASP IoTGoat: 8 desafios de auditoria embarcada e forense digital. |
| [meu-portfolio](https://github.com/FerranteAbc/meu-portfolio) | Código do meu portfólio: site estático, sem rastreadores, com política de segurança de conteúdo (CSP) restritiva. |

## O que eu faço

- **Detecção:** triagem de logs de autenticação, de acesso web e de eventos do Windows (`.evtx`, incluindo Sysmon) para achar força bruta, varreduras automatizadas e movimentação lateral. SIEM com Wazuh, Snort e Suricata em laboratório.
- **Análise e forense:** inspeção de pacotes com Wireshark e tshark (exfiltração por DNS e HTTP POST, C2, Evil Twin em 802.11), perícia de e-mail (SPF, DKIM e DMARC) e de arquivos, forense de disco (ext2/ext3 e NTFS) e de memória com Volatility 3.
- **Threat intelligence:** IoCs até as TTPs (Pirâmide da Dor), mapeamento para MITRE ATT&CK e leitura de intrusões pela Cyber Kill Chain.
- **Pentest, web e mobile:** reconhecimento, enumeração, exploração controlada, quebra de credenciais e análise estática de APK.
- **Desenvolvimento seguro:** modelagem de ameaças (STRIDE), criptografia de dados em repouso e desenvolvimento assistido por IA.
- **Contenção e hardening:** cada achado com prioridade, correção e critério de reteste.

Exemplo de triagem, tirado dos meus write-ups (IPs com mais falhas de login SSH):

```bash
grep "Failed password" /var/log/auth.log \
  | awk '{print $(NF-3)}' \
  | sort | uniq -c | sort -nr
```

## Ferramentas

Wazuh, Wireshark, tshark, tcpdump, Snort, Suricata, Sysmon, Volatility 3, The Sleuth Kit, Nmap, Gobuster, Dirsearch, Nikto, Metasploit, Hydra, John the Ripper, binwalk, Androguard, CyberChef, ExifTool, Python, Bash, PowerShell, TypeScript, Claude Code e Git.
