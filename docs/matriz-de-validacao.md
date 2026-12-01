# Matriz de validação defensiva

Material complementar ao [relatório principal](../README.md). Esta matriz descreve critérios de avaliação para um laboratório autorizado. Não constitui registro de testes executados.

## Critérios de avaliação

| Cenário | Controle | Comportamento esperado | Evidência a registrar |
|---|---|---|---|
| FTP | Transporte protegido | Credenciais não trafegam em texto claro | Configuração do serviço e protocolo utilizado |
| FTP | Menor privilégio | Conta de teste acessa somente recursos autorizados | Permissões da conta e do diretório |
| DVWA | Limitação de tentativas | Repetição de falhas aciona proteção proporcional | Eventos de autenticação e resposta da aplicação |
| DVWA | Mensagens genéricas | Erros não revelam se uma conta existe | Respostas de autenticação sem dados pessoais |
| SMB | Restrição de acesso | Compartilhamentos acessíveis apenas por contas autorizadas | Configuração de permissões e registros do serviço |
| SMB | Monitoramento agregado | Falhas distribuídas entre contas geram sinal para investigação | Eventos correlacionados, sem senhas ou conteúdo sensível |

## Interpretação de sinais

Uma falha isolada pode representar erro de digitação. Falhas repetidas em uma conta ou distribuídas entre diversas contas podem indicar abuso, mas exigem investigação contextual. A presença de um alerta não demonstra, por si só, que houve comprometimento.

## Modelo de registro

| Campo | Preenchimento |
|---|---|
| Identificador | Identificação do cenário |
| Data e ambiente | Data real da avaliação e VM utilizada |
| Controle | Medida defensiva avaliada |
| Resultado observado | Comportamento efetivamente registrado |
| Evidência | Captura ou log sanitizado |
| Situação | Não testado, inconclusivo, conforme ou não conforme |
| Próxima ação | Ajuste ou investigação proposta |

Nenhum resultado prático adicional foi preenchido porque não foram disponibilizados registros suficientes. Não publique senhas, dados pessoais ou informações de terceiros.

## Referências

- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [MITRE ATT&CK — T1110](https://attack.mitre.org/techniques/T1110/)
