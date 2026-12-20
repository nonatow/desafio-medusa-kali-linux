# Simulando um ataque de força bruta com Medusa e Kali Linux

Projeto prático de cibersegurança desenvolvido para a DIO. O objetivo é compreender riscos de credenciais fracas, serviços expostos e controles insuficientes de autenticação, registrando evidências reais em um laboratório virtual.

> Escopo educacional: testes restritos às máquinas virtuais próprias em rede Host-Only. Nenhum sistema externo foi testado.

## Ferramentas

VirtualBox · Kali Linux · Metasploitable 2 · Nmap · Medusa 2.3 · DVWA · Hydra 9.7 · enum4linux

## 1. Ambiente e conectividade

Foram utilizadas duas máquinas virtuais no VirtualBox, em rede Host-Only: Kali Linux (`192.168.56.102`) e Metasploitable 2 (`192.168.56.101`). O ping bidirecional apresentou 0% de perda de pacotes.

![Evidência 01 — ambiente](images/01-ambiente.png)

## 2. Reconhecimento e wordlists

O Nmap identificou as quatro portas abertas abaixo. Foram preparadas listas de teste com sete usuários e oito senhas, além de uma lista reduzida para validação FTP.

| Porta | Serviço | Versão identificada |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 80 | HTTP | Apache 2.2.8 |
| 139 e 445 | SMB | Samba 3.X–4.X |

![Evidência 02 — nmap](images/02-nmap.png)

![Evidência 03 — wordlists](images/03-wordlists.png)

## 3. Auditoria de autenticação FTP

O Medusa 2.3 identificou a credencial padrão da conta de laboratório `msfadmin`. Foram realizados dois testes: um com listas de usuários e senhas e outro com usuário definido. A autenticação também foi validada manualmente. O teste com listas foi interrompido após o primeiro sucesso; não representa uma auditoria exaustiva.

![Evidência 04 — ftp-listas](images/04-ftp-listas.png)

![Evidência 05 — ftp-validacao](images/05-ftp-validacao.png)

## 4. Autenticação web — DVWA

O DVWA foi configurado em Low. A autenticação manual válida foi confirmada, assim como a rejeição de credenciais incorretas. O formulário transmite credenciais via GET e a resposta de falha retorna HTTP 200, portanto o status HTTP não comprova sucesso.

![Evidência 06 — dvwa-configuracao](images/06-dvwa-configuracao.png)

![Evidência 07 — dvwa-login-sucesso](images/07-dvwa-login-sucesso.png)

![Evidência 08 — dvwa-login-falha](images/08-dvwa-login-falha.png)

![Evidência 09 — dvwa-network](images/09-dvwa-network.png)

![Evidência 10 — dvwa-html](images/10-dvwa-html.png)

## 4.1. Controles de autenticação

Após sucessivas tentativas manuais nos níveis Low e Medium, não foi observado bloqueio ou CAPTCHA e o login válido continuou funcionando. O código PHP apresentado utiliza MD5 e funções mysql_* obsoletas; não contém contador de falhas ou atraso explícito. O tempo de resposta não foi medido.

![Evidência 11 — dvwa-low](images/11-dvwa-low.png)

![Evidência 12 — dvwa-medium](images/12-dvwa-medium.png)

## 4.2. Teste automatizado com Hydra

O Hydra 9.7 executou um teste com oito senhas previstas e retornou `0 valid password found`. Como a credencial válida foi confirmada manualmente e a aplicação utiliza sessão PHP, a ausência de uma sessão autenticada é uma hipótese para o resultado negativo, não uma causa comprovada. O teste automatizado permanece inconclusivo.

![Evidência 13 — hydra-resultado](images/13-hydra-resultado.png)

## 5. Enumeração SMB

O enum4linux concluiu a enumeração de usuários, grupos, SIDs e compartilhamentos. Foi identificado Samba 3.0.20-Debian. O compartilhamento `tmp` permitiu mapeamento e listagem sem credenciais informadas; a permissão de escrita não foi confirmada. Outros compartilhamentos apresentaram acesso negado ou indisponível. O password spraying não foi realizado.

![Evidência 14 — smb-compartilhamentos](images/14-smb-compartilhamentos.png)

![Evidência 15 — smb-usuarios](images/15-smb-usuarios.png)

## 6. Medidas de mitigação

| Risco | Recomendação |
|---|---|
| Credenciais padrão e fracas | Senhas fortes e exclusivas, troca de padrões e MFA quando disponível |
| FTP sem criptografia | Substituir por SFTP e restringir acesso |
| Tentativas repetidas | Limitação de taxa, bloqueios proporcionais e monitoramento |
| Credenciais na URL | POST com HTTPS e proteção dos logs |
| MD5 para senhas | Argon2id ou bcrypt com salt |
| Consultas SQL concatenadas | Consultas parametrizadas com PDO ou MySQLi |
| Exposição SMB | Desativar SMB1, atualizar Samba e restringir acesso anônimo |

## 7. Resultados e limitações

| Atividade | Resultado |
|---|---|
| Ambiente e reconhecimento | Concluídos |
| FTP com Medusa | Credencial válida identificada |
| DVWA manual | Sucesso e falha confirmados |
| Hydra | Inconclusivo |
| Enumeração SMB | Concluída |
| Password spraying | Não realizado |

## Conclusão

O laboratório demonstrou a importância de substituir credenciais padrão, limitar tentativas de autenticação, proteger informações transmitidas pela rede e restringir a exposição de serviços. Os resultados foram registrados conforme observados, incluindo as limitações do teste web automatizado e a atividade de password spraying não executada.

## Referências

- [DIO](https://www.dio.me/)
- [Kali Linux](https://www.kali.org/)
- [Nmap](https://nmap.org/)
- [DVWA](https://github.com/digininja/DVWA)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
