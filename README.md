# Auditoria de autenticação com Kali Linux e Medusa

Projeto educacional do bootcamp Santander — Cibersegurança do Zero à Prática (DIO), voltado ao estudo de senhas fracas em serviços de rede e aplicações web, utilizando Metasploitable 2 como ambiente intencionalmente vulnerável.

> **Escopo:** exclusivamente máquinas próprias de laboratório. Os registros de reconhecimento são preservados; os cenários de autenticação sem evidências são apresentados como estudo teórico, modalidade prevista no enunciado do desafio.

## Sumário

- [Objetivos](#1-objetivos)
- [Ambiente de laboratório](#2-ambiente-de-laboratório)
- [Ferramentas](#3-ferramentas)
- [Metodologia](#4-metodologia)
- [Cenários de auditoria](#5-cenários-de-auditoria)
- [Resultados e limitações](#6-resultados-e-limitações)
- [Recomendações de mitigação](#7-recomendações-de-mitigação)
- [Conclusão](#8-conclusão)
- [Referências](#9-referências)

**Material complementar:** [Matriz de validação defensiva](docs/matriz-de-validacao.md).

## 1. Objetivos

- Configurar um laboratório virtual isolado.
- Identificar serviços e versões com Nmap.
- Compreender força bruta, ataques de dicionário e password spraying.
- Estudar os riscos de autenticação em FTP, DVWA e SMB.
- Propor controles de prevenção e detecção.

## 2. Ambiente de laboratório

| Componente | Função |
|---|---|
| VirtualBox | Virtualização |
| Kali Linux | Estação de auditoria |
| Metasploitable 2 | Servidor vulnerável de treinamento |
| DVWA | Aplicação web de treinamento |
| Host-only | Modo de rede planejado |
| 192.168.1.6 | Endereço do alvo registrado no projeto original |

![Metasploitable 2](https://github.com/user-attachments/assets/6d7bb6e4-4997-4ab8-8f0a-316a62aac06e)

![Configuração de rede](https://github.com/user-attachments/assets/a882d041-89a2-4526-9853-e61812bf46af)

O modo host-only permite comunicação entre o hospedeiro e as VMs na mesma rede virtual. Para garantir o isolamento, o alvo não deve possuir adaptadores externos adicionais ou encaminhamento de portas para redes externas. O IP privado, isoladamente, não comprova isolamento.

## 3. Ferramentas

| Ferramenta | Finalidade |
|---|---|
| [Nmap](https://nmap.org/) | Identificação de portas e versões de serviços |
| [Medusa](https://www.kali.org/tools/medusa/) | Auditoria de autenticação |
| [enum4linux](https://www.kali.org/tools/enum4linux/) | Levantamento de informações SMB/Samba |
| [DVWA](https://github.com/digininja/DVWA) | Estudo de segurança web |

## 4. Metodologia

<p align="center">
  <img src="images/metodologia.svg" width="850" alt="Ciclo de seis etapas de auditoria de autenticação">
</p>

O ciclo representa a metodologia planejada, não a execução comprovada de todas as etapas. A avaliação começa com a delimitação do escopo, passa pelo reconhecimento e pela análise de autenticação e termina com a validação de evidências e a proposta de controles.

### 4.1. Conectividade

```bash
ping -c 3 192.168.1.6
```

A opção `-c 3` limita o envio a três solicitações ICMP. A ausência de resposta não comprova que a máquina esteja desligada.

![Registro de conectividade](https://github.com/user-attachments/assets/eff8bc6c-d378-4cb3-ba31-a48dcc477eef)

### 4.2. Reconhecimento de serviços

```bash
nmap -sV -p 21,22,80,445,139 192.168.1.6
```

- `-sV`: tenta identificar serviços e versões.
- `-p`: delimita as portas examinadas.
- O último argumento identifica o host de laboratório.

![Reconhecimento](https://github.com/user-attachments/assets/65c444d0-bca5-4c26-8695-25a674621617)

![Análise com Nmap](https://github.com/user-attachments/assets/6fb1009d-c888-4609-9504-3cc4191f61af)

| Porta TCP | Serviço usual | Finalidade |
|---|---|---|
| 21 | FTP | Transferência de arquivos |
| 22 | SSH | Administração remota |
| 80 | HTTP | Aplicações web |
| 139 | NetBIOS Session Service | Sessões legadas |
| 445 | SMB | Compartilhamento de recursos |

As associações são convencionais, não uma transcrição dos resultados. Portas abertas não comprovam vulnerabilidades; a opção `-sV` não equivale à detecção de sistema operacional com `-O`.

## 5. Cenários de auditoria

### 5.1. Conceitos

| Técnica | Característica |
|---|---|
| Força bruta | Tentativa sistemática de combinações |
| Ataque de dicionário | Uso de candidatos previamente definidos |
| Password spraying | Tentativa de poucas senhas contra várias contas |

O [MITRE ATT&CK](https://attack.mitre.org/techniques/T1110/) classifica a tentativa de adivinhar senhas como T1110.001 e o password spraying como T1110.003. Essas categorias auxiliam a organização dos cenários e dos controles defensivos.

Uma avaliação controlada utiliza contas fictícias, escopo delimitado, limites de tentativas, critérios de interrupção e registro de eventos. Wordlists de laboratório devem conter apenas exemplos sintéticos, nunca credenciais reais ou vazadas.

### 5.2. FTP

**Objetivo:** estudar senhas fracas e a exposição do canal de comunicação.

**Análise:** FTP tradicional não protege credenciais ou conteúdo com criptografia nativa. Senhas previsíveis podem facilitar acesso indevido.

**Validação:** verificar autenticação com conta fictícia, registros do servidor e permissões limitadas ao escopo.

**Mitigação:** preferir SFTP ou FTPS, desabilitar acesso anônimo desnecessário, exigir senhas únicas e fortes, limitar tentativas e monitorar logs.

**Situação:** cenário estudado; não há registro que confirme autenticação bem-sucedida.

### 5.3. DVWA

**Objetivo:** compreender a exposição de formulários a tentativas repetidas.

**Análise:** a falta de limitação de tentativas e mensagens que distinguem contas válidas podem ampliar o risco.

**Validação:** observar rejeição de credenciais incorretas, limitação de tentativas e logs. Uma resposta HTTP bem-sucedida não comprova login.

**Mitigação:** limitação progressiva, MFA, mensagens genéricas, armazenamento seguro de senhas e alertas de comportamento anômalo.

**Situação:** estudo teórico, execução não comprovada.

### 5.4. SMB

**Objetivo:** compreender a relação entre exposição de contas, reutilização de senhas e password spraying.

**Análise:** exposição desnecessária de usuários e permissões amplia a superfície de ataque; tentativas distribuídas exigem monitoramento agregado.

**Validação:** revisar políticas, permissões de compartilhamento e registros de falhas em contas fictícias.

**Mitigação:** restringir SMB por firewall, desativar SMBv1 quando possível, limitar enumeração anônima, aplicar menor privilégio e monitorar falhas distribuídas.

**Situação:** estudo teórico, execução não comprovada.

## 6. Resultados e limitações

| Etapa | Situação documental |
|---|---|
| Preparação | Imagens existentes |
| Conectividade | Registro existente |
| Reconhecimento | Comando e imagens existentes |
| FTP | Sem confirmação de acesso |
| DVWA | Estudo teórico |
| SMB | Estudo teórico |
| Mitigação | Recomendações não testadas no alvo |

Não foram realizados novos testes nas VMs durante esta revisão. Não há base para afirmar quais credenciais foram descobertas ou quais controles foram efetivamente implementados. Os registros originais permanecem disponíveis no histórico do Git.

## 7. Recomendações de mitigação

| Prioridade sugerida | Controle | Verificação |
|---|---|---|
| Alta | Isolamento de serviços | Interfaces e firewall |
| Alta | Senhas fortes e exclusivas | Política de credenciais |
| Alta | MFA quando compatível | Configuração de autenticação |
| Alta | Limitação de tentativas | Comportamento após falhas controladas |
| Média | Atualizações e protocolos modernos | Inventário de versões |
| Média | Monitoramento | Logs e alertas por conta e origem |
| Média | Menor privilégio | Permissões |

As prioridades são qualitativas, não uma classificação de vulnerabilidades confirmadas ou CVSS. A [matriz de validação defensiva](docs/matriz-de-validacao.md) detalha o comportamento esperado dos controles e quais evidências devem ser registradas.

## 8. Conclusão

O estudo destaca a importância do reconhecimento antes da auditoria de autenticação. Força bruta, ataques de dicionário e password spraying exploram padrões diferentes, mas têm em comum riscos associados a credenciais previsíveis e controles insuficientes.

Uma auditoria deve separar hipóteses, evidências e conclusões. O reconhecimento constitui a parte prática registrada; os três serviços são complementados pela análise conceitual e pelas recomendações defensivas, conforme a flexibilidade do desafio da DIO.

## 9. Referências

- [Kali Linux — documentação](https://www.kali.org/docs/)
- [GitHub — documentação de Markdown](https://docs.github.com/pt/get-started/writing-on-github)
- [Rapid7 — Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [Metasploitable — download](https://sourceforge.net/projects/metasploitable/)
- [Kali Linux — Medusa](https://www.kali.org/tools/medusa/)
- [Nmap — manual](https://nmap.org/book/man.html)
- [DVWA](https://github.com/digininja/DVWA)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [MITRE ATT&CK — Brute Force](https://attack.mitre.org/techniques/T1110/)

---

Uso exclusivamente educacional e autorizado.
