# Desafio-Metasploit-2

## 1. Introdução

Neste desafio eu irei simular ataques de força bruta em um laboratório vunerável configurado em um ambiente controlado, e documentar o passo a passo a seguir 

## 2. Objetivos

Antes de começarmos atacar algo, primeiros precisamos analisar e investigar o terreno antes de enviar nossas tropas aliadas, ou seja, precisamos descobrir com quem estamos lidando: com uma empresa, uma instituição pública, uma residência ou um orgão público.

Como estamos acessando tal sistema: Seja interagindo com uma página web, acessando um wifi ou pedindo uma pizza por uma tela de pedidos no shopping.

E com base nisso podemos nos fazer diversas perguntas: Qual será o modelo de sistema desse dispositivo? Qual será o endereço de rede dele? E se ele tiver outros serviços além da página web?

Então neste laboratório Irei documentar tudo, desde de o reconhecimento até o login validado.

## 3. Ambiente de Laboratório

Para a simulação, eu usarei uma máquina virtual propositalmente vunerável, popularmente conhecida como Metasploitable 2, um ambiente de teste projetado para testar vulnerabilidades comuns de forma segura e local.

<img width="100%" height="500" alt="image" src="https://github.com/user-attachments/assets/6d7bb6e4-4997-4ab8-8f0a-316a62aac06e" />

Link para Download: https://sourceforge.net/projects/metasploitable/<br>
Documentação: https://docs.rapid7.com/metasploit/metasploitable-2/

E para a minha total segurança, eu irei isolar a rede do laboratório da minha rede pessoal, garantindo que tenhamos uma rede local privada sem conexão com a rede internet e com a minha rede residencial.

Para isso, no VirtualBox, Mudaremos o Adaptador de rede para <b>Placa de Rede Exclusiva de hospedeiro (host-only)</b>

<img width="100%" height="500" alt="Configuração-de-rede-01" src="https://github.com/user-attachments/assets/a882d041-89a2-4526-9853-e61812bf46af" />

Utilizarei também uma Máquina Virtual com Kali Linux para executar os testes.

## 4. Ferramentas Utilizadas
<ul>
  <li><a href="https://nmap.org/">NMAP</a> ("Network Mapper") - Vamos utilizar ele para descobrir quais são os serviços disponiveis do nosso alvo </li>
  <li><a href="https://www.kali.org/tools/medusa/">Medusa</a> - Esta é a ferramenta de Ataque de Força-Bruta para testar varios logins de usuário e senha possiveis</li>
  <li><a href="https://labs.portcullis.co.uk/tools/enum4linux/">enum4linux</a> - Ele serve para enumerar informações de sistemas Windows e Samba.</li>
</ul>

## 5. Metodologia
<!---->
Primeiro iremos dar um **ping** na máquina alvo testar sua conectividade com a nossa.

<img width="100%" height="500" alt="image" src="https://github.com/user-attachments/assets/eff8bc6c-d378-4cb3-ba31-a48dcc477eef" />

```apache
ping -c 3 192.168.1.6
```

<hr>

E após confirmamos que a máquina está ativa na rede, precisamos investigar mais sobre o nosso alvo fazendo um scan de Enumeração de serviços, e para isso utilizaremos o **NMAP**:

<img width="100%" height="500" alt="image" src="https://github.com/user-attachments/assets/65c444d0-bca5-4c26-8695-25a674621617" />


```apache
nmap -sV -p 21,22,80,445,139 192.168.1.6
```

<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/6fb1009d-c888-4609-9504-3cc4191f61af" />

<hr>

Fizemos a etapa do reconhecimento do alvo, descobrimos portas abertas e suas respectivas versões, o endereço MAC da máquina e o Sistema operacionl Linux. Já podemos começar os testes.

## 6. Testes de Segurança
### 6.1. FTP

Vamos utilizar o Medusa para acessar o serviço FTP:

```apache
medusa -h 192.168.1.6 -U users.txt -P pass.txt -M ftp -t 6 | grep "sucess"
```

### 6.2. DVWA
### 6.3. SMB

## 7. Resultados

## 8. Recomendações de Mitigação

## 9. Conclusão

## 10. Referências
