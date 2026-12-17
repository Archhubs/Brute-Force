# Kali linux e Medusa| Brute Force
 Aqui sera mostrado como é feito o ataque de brute force com Kali e a ferramenta medusa em diferentes protocolos como: FTP, HTTP e SMB. 
 >[!note]
  **Ataques de força bruta** consiste em tentativas de login até encontrar as credenciais correta para o acesso ao alvo, em muitos casos os atacantes utilizam credencias vazadas.

>[!warning]
  **Tudo que será demonstrado aqui foi feito em local controlado.**

## 👾 Começo
 **Ataque de Força Bruta em serviço FTP.**
   

Para iniciar deve-se verificar se o alvo esta ativo, o comando para isso será o `ping`.
> O `ping` junto com o parâmetro `-c` mandará pacotes específicos para o alvo, veja a imagem abaixo.
       <img width="514" height="152" alt="Capturar1" src="https://github.com/user-attachments/assets/99736760-18a8-4918-bc47-e514e4868084" />   \
Os pacotes mandados foram recebidos, isso diz que o alvo esta conectado.

 A etapa seguinte será a verificação de serviços, para ver se tem algum serviço em aberto. A ferramenta para isso sera o `Nmap`.
 >[!note]
 O `Nmap` é uma ferramenta que faz varredura e enumeração de serviços(portas). Usaremos o Nmap com alguns parâmetros o `-sV` para verificar a versão dos serviços e o `-p` para mostra quais portas queremos verificar. Veja como ficou abaixo.

<img width="388" height="27" alt="Capturarco" src="https://github.com/user-attachments/assets/f4736ad0-0db5-4b26-bb83-0dd89943edee" />

O Veja como ficou o resultado abaixo.


<img width="653" height="280" alt="Capturar2" src="https://github.com/user-attachments/assets/7bef7d75-14c6-4459-bc62-02e0be6a6888" />

É visto que os serviços estão aberto e que as versões deles estão desatualizados isto é perigoso.

Você pode entra diretamente para testar, você ira digitar `ftp [ip address]`. Veja abaixo.

<img width="277" height="147" alt="foty" src="https://github.com/user-attachments/assets/502c8c36-2493-4b06-b97b-a8b9e894a7e1" />

É necessário o nome de usuário e a senha, mas não temos essas credenciais e agora?, agora entra a próxima etapa, testar nomes e senhas comuns com a ferramenta <ins>medusa</ins> em um ataque de brute force.

Iniciaremos criando uma wordlist de senhas e nomes, usaremos o comando `echo` mais o parametro `-e` passando depois pra um arquivo `.txt`.  </br> 

Ficando assim: 
| Comando | 
|----------|
|`echo -e  'user\nmsfadmin\nadmin\nroot' > usuario.txt`|
|`echo -e '123456\nadmin\nmasfadmin\nWelcome123' > senhas.txt`|

Com a wordlist criada vamos agora fazer o ataque de força bruta com medusa.
>[!note]
A ferramenta medusa ela é responsável por fazer ataques de força bruta, o ataque de força bruta consiste em múltiplas autenticações para verificar qual credencial é a correta.

 Usaremos alguns parâmetros, o `-h` para indicar o alvo, `-U` a lista de usuarios, o `-P` e a lista de senhas, `-M` o serviço a ser testado e o `-t` indica quantas tentativas deve fazer. Fica assim `medusa -h 192.168.56.101 -U usuario.txt -P senhas.txt -M ftp -t 6`.

 <img width="1262" height="320" alt="resultmedusa" src="https://github.com/user-attachments/assets/a01d2fe8-84e1-4aed-bb56-a1f0a8c4bde2" />

 🎉 conseguimos, achamos a senha para o acesso, agora é só testar ela, basta usar `ftp` mais o host alvo/endereço de ip: `ftp 192.168.56.101`. 

 
Ficando assim:
 <img width="344" height="164" alt="entering in server" src="https://github.com/user-attachments/assets/f20e20a3-6b0e-4847-a1f0-14a5c0f0859e" />


 # 👽 Meio
  **Ataque de brute force em serviço HTTP/formulários web**

   ‼️ **Agora iremos ver como funciona uma ataque de força bruta em formulários web**
   
 - Usaremos um site que já é vulnerável para esses testes, o `DVWA`, para acessar digite [`http://ip host/dvwa/login.php`]. Veja abaixo:
  <img width="553" height="363" alt="dvwa" src="https://github.com/user-attachments/assets/5c7c3d99-32ca-4be3-9217-2b2801b15075" />

**VAMOS PRATICAR**

Temos que acessar, mas não temos credenciais, iremos usar a wordlist que criamos, acrescentando mais no file de senhas, ficando[`echo -e 'password\nadmin\nmsfadmin\nqwerty\n123456' > passwd.txt`].

Passaremos agora para ferramenta medusa. Mudaremos pouca coisa, [`medusa -h [host/ip] -U [file user] -P [file password] -M [serviço a ser usado] -m PAGE: '/dvwa/login.php' -m FORM: 'username=^USER^&password=^PASS^&Login=Login' -m 'Fail=Login failed' -t 6`]. Se tiver tudo certo, mostrara a conta certa.

>[!important]
Dara varias contas encontradas, então para verificar se deu certo veja se tem uma conta com o usuário `admin` e a senha `password`.


# 👻 Fim
 **Ataque em serviço SMB**

 Neste tópico iremos fazer uma enumeração e um ataque de password spraying no serviço SMB. 
 >[!note]
 SMB(Server Message Block) é um protocolo que compartilha dados, autentica usuários e faz a comunicação de maquinas Windows e Linux via samba. </br> Password Spraying é uma técnica de ataque furtivo a senhas, consiste em pegar uma única senha e testar a vários usuarios.

**Hora da prática**

* Vamos fazer uma enumeração para ver os usuários presentes, usaremos o comando `enum4linux` com o parametro `-a` o `ip/host` e passaremos para um `.txt`. Ficando: `enum4linux -a 192.168.56.101 | tee enum4_output.txt`.
* Para ler o arquivo utilize o comando `less` e o nome dele. [`less enum4_output.txt`], mostrará varias informações dentre ela uma lista de usuário é ela que queremos.

<img width="224" height="534" alt="result usernames" src="https://github.com/user-attachments/assets/86a130ab-f055-4105-b968-0422169621b2" />

Agora criaremos uma wordlist nova com certos nomes e senhas comuns veja: <img width="431" height="19" alt="nw wrdl" src="https://github.com/user-attachments/assets/e5ff8b1b-f20f-4472-9a6c-1902f81a18fa" />

<img width="569" height="22" alt="spray senhas" src="https://github.com/user-attachments/assets/6b3956d9-d4ca-4bd5-b96f-5e0464acfbff" />

Com tudo pronto vamos para o ataque, usaremos a ferramenta medusa modificando pouca coisa nela.
[`medusa -h [ip/host] -U [file users] -P [file passwords] -M [service] -t [threads simultaneas] -T[hosts simultaneos]`. Resultado:

<img width="676" height="25" alt="attk smb" src="https://github.com/user-attachments/assets/f784bd08-dea8-4386-9022-7e8ee26f16b9" /> 

Agora é só executar que mostrará o resultado.

<img width="823" height="475" alt="capture" src="https://github.com/user-attachments/assets/85acb866-d882-4d1c-a146-8da6e8325bda" /> 

🎉 E vualá encontramos um acesso, agora é só testar usando `smbclient`. Veja:

<img width="745" height="308" alt="into in zone" src="https://github.com/user-attachments/assets/735da062-681a-4aef-b09e-2e7baf54e630" /> 

# ♟ Finalização

 Vimos como funciona ataque de força bruta em vários serviços e setores, aprendemos que uma mau configuração pode sacrificar um servidor ou uma empresa, mas não se preocupe há maneiras de mitigar esses erros e irei descrever alguns.
 | Formas de mitigação | Dica |
 | ------ | ------|
 | 1. Usar senhas fortes e longas | Troque á cada 1 a 2 anos a senha, em caso de vazamento troque rápido |
 | 2. Usar MFA, autenticação de multifator| Use em qualquer aplicação para ter mais segurança |
 | 3. Faça auditorias regulares | Use á ferramenta medusa para testar se a aplicação esta vulneravel |
 | 4. Configure bloqueio de ip | Bem útil para as aplicações quando há tentativas anômalas de login | 
 | 5. Segmentação da rede | Ajuda a não deixar serviços expostos |
 | 6. Conscientize | Se aprofunde mais em como se comportar virtualmente |
 
 E é isso são bem simples as maneiras de mitigação, mas são sempre ignoradas pela maioria das pessoas.

 # 📚 Recursos utilizados
* [Metasploitable](https://sourceforge.net/projects/metasploitable/)
* Maquinas virtuais, uma com Kali outra com Metasploitable.
* Http://dvwa/login.php
* [Kali linux](https://www.kali.org/)

 # 🖥 Comandos/Ferramentas Linux Usados
 | comandos/ferramentas | parâmetros | 
 | ---- | ---- | 
 | - Ping  | `-c` |
 | - Nmap | `-sV` e `-p` |
 | - Medusa  | `-h`, `-U`, `-P`, `-M`, `-m`, `-T` e `-t` |
 | - Enum4linux | `-a` |
 | - Less | Lê arquivos |
 | - Echo | `-e`|

# 📈 Créditos
* Plataforma de aprendizagem [DIO](www.dio.me)
