## Configuração Inicial.
Nesse veremos os primeiros passos a se tomar ao iniciar o servidor pela primeira vez, as configurações que são desejáveis quando iniciamos um servidor Windows, por exemplo, trocar o nome do servidor, colocar IP fixo etc.

# TROCAR O NOME DO SERVIDOR.
Ao clicar no icone do Windows no canto inferior esquerdo, iremos em Server Manager.Em seguida iremos alterar o nome do nosso servidor, para isso iremos na barra lateral direito e clicamos em Local Server.
![TROCAR O NOME](https://github.com/toniellima/windows-servem/assets/117127841/81ad0a59-bdc6-4ee8-ae45-111cee5c3496)
Clique no nome do computador logo na frente de Computer Name .
![NOME SERVIDOR](https://github.com/toniellima/windows-servem/assets/117127841/4861bd49-ccba-4ff4-bde4-d1a20c7f5b94)
Uma nova janela deve ser aberta e nessa janela clicaremos em Alterar .
![NOME SERVIDOR](https://github.com/toniellima/windows-servem/assets/117127841/ea2d4037-1718-4d26-82ba-250127a1d4be)
Em Computer Name colocaremos o nome do servidor que queremos, neste caso usaremos TONIEL LIMA e damos Ok.
![TROCA](https://github.com/toniellima/windows-servem/assets/117127841/b591493e-0d7c-42e6-9748-61c3b48437cb)

# Atualização do sistema.
Para garantir as correções de bugs e brechas de segurança, que são dadas pelas atualizações do sistema, é preciso acessar o Windows Update no Server Manager. Para isso, basta clicar ao lado do ‘Windows Update’ na parte principal da interface. Depois disso tudo, basta confirmar ‘Instalar agora’ e reiniciar a máquina.
![ATUALIZAÇÃO](https://github.com/toniellima/windows-servem/assets/117127841/51d138ee-f039-4fed-a91a-e7747b8917a0)
# Definir endereço IP.
Na interface principal do Server Manager, clique na parte azul ao lado de ‘Ethernet’.
![ETHERNET](https://github.com/toniellima/windows-servem/assets/117127841/2ecca004-aa4d-4d9a-b2dd-48bcaf551855)

Nas configurações do adaptador, clique com o botão direito na interface de rede principal.
![TELA ethernet](https://github.com/toniellima/windows-servem/assets/117127841/3963fabc-4d73-4653-a306-e43833f38e8c)
Com isso, vá em 'Properties'.
![tela properties](https://github.com/toniellima/windows-servem/assets/117127841/e46da3fe-0338-4c6b-a639-d98236dadf8e)
.
![TROCA](https://github.com/toniellima/windows-servem/assets/117127841/88f8fd97-d55d-439c-87f4-080a8f695c29)

No entanto,indo nas configurações do Protocolo IPv4, foi alterada o IP manualmente para '192.168.122.2' e a máscara de rede para '255.255.255.0', com o default gateway sendo '192.168.122.1' e o servidor de DNS sendo o próprio endereço do servidor.
![trocando IP manualmente](https://github.com/toniellima/windows-servem/assets/117127841/57f06470-0358-4bd3-acd8-12d29e53941e)


