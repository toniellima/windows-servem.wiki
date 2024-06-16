
# Para configurar os serviços de páginas Web (IIS) e o FTP é necessário, além da instalação dos componentes, a configuração desses serviços em termos de personalização.

## Instalação dos serviços.
Nessa interface do Server Manager e no Dashboard, clique em Manage na parte superior direita e avance em ‘Add Roles and Features’.
![features](https://github.com/toniellima/windows-servem/assets/117127841/5b3f09d3-7999-4668-974a-dad0ab3fb592)

À primeira vista, serão mostradas informações do assistente de configuração de papéis, recursos e serviços.
![recursos do serviço](https://github.com/toniellima/windows-servem/assets/117127841/7c14d1c0-e9ce-4e8a-917b-144ed9b3aa67)
Selecione 'Instalação baseada em função ou recurso' e continue a configuração.
![selecione](https://github.com/toniellima/windows-servem/assets/117127841/d91e0d3a-6216-4884-b4a5-8d883832483c)

Nesse momento escolha agora qual será o servidor, diante do pacote de servidores, que receberá a instalação.
![selecionar o pacote](https://github.com/toniellima/windows-servem/assets/117127841/67351ac7-c955-470b-8bd1-fb7dc6d877ca)
agora desce para abaixo e marque o 'Web Server (IIS)', continue em 'Next' e clique em 'Add features' na janela que irá aparecer. Caso escolha um novo recurso, marque-o e dê 'Próximo'.
![web server](https://github.com/toniellima/windows-servem/assets/117127841/8300d828-22d8-4281-9b31-6559708dd237)
Aqui finalizando essa etapa, aparecerá um conjunto de informações sobre o Servidor Web e o serviço IIS.
![finalizando etapa](https://github.com/toniellima/windows-servem/assets/117127841/cb5a32cd-6db0-4118-9276-5966db34ee71)

Prosseguindo, role o cursor para baixo e marque o Servidor FTP para também instalar o serviço de FTP no servidor. Confirme e dê 'Próximo'.
![FTP EXTENSILIBY](https://github.com/toniellima/windows-servem/assets/117127841/4ab83746-401d-4170-b49b-1a173cb6d85c)

Nesse momento da instalação, é importante lembrar de exportar as configurações para algum caminho no servidor. Basta dar um 'Instalar'.
![install](https://github.com/toniellima/windows-servem/assets/117127841/b94e1030-e85a-44c8-927e-8bf15d5b9d99)

Agora abri Internet Explorer, e pode testar o serviço Web com o site padrão do Windows Server. Só precisa inserir o endereço IP fixo do servidor. A tela abaixo indica o correto funcionamento do serviço.
![tela do windows](https://github.com/toniellima/windows-servem/assets/117127841/48b80244-6c61-4c18-abe7-6c38d068b633)

#CONTINUANDO CONFIGURAÇÃO.
Prosseguindo, volte ao Dashboard, vá agora em ‘Ferramentas’ e clique em ‘Gerenciador de Serviços de Informações da Internet (IIS)’.
![gerenciador de tarefas](https://github.com/toniellima/windows-servem/assets/117127841/564845cf-61bf-4af2-89e7-310380190d7e)

Continuando as configurações, selecionando o servidor no lado esquerdo, teremos uma interface abaixo para configuração de diversos serviços.
![home](https://github.com/toniellima/windows-servem/assets/117127841/81e33d2b-ac0c-4ea1-8f85-cbd706dff109)

Nessa parte vamos adicionar um site, vá ao lado direito em clique em 'Adicionar site'. Você pode alterar o nome do site, o caminho do conteúdo e o protocolo (http ou https).
![adicionar site](https://github.com/toniellima/windows-servem/assets/117127841/fec6ab40-83d9-449a-aa60-fa0b59f4d8f5)

Aqui também no lado direito, podemos criar um site FTP em 'Adicionar site FTP'. Aparecerá uma tela para também configurar coisas como nome e caminho do conteúdo.
![caminho](https://github.com/toniellima/windows-servem/assets/117127841/b2b7be57-b205-4d89-94a3-7327509dd28a)
Vamos pra próxima janela, é possível escolher 'Sem SSL' para caso não haja um certificado. Em um servidor em produção, entretanto, é muito importante a inserção de um certificado SSL para se ter uma comunicação bem segura.
![segurança](https://github.com/toniellima/windows-servem/assets/117127841/f3bbbb8a-3218-4359-aa0d-bd86219dd28a)
Definição de autenticação, a autenticação poderá ser definida como 'Anônimo' e 'Básico' com autorização para 'Todos os usuários'. As permissões são dadas para leitura (Read).
![autenticação](https://github.com/toniellima/windows-servem/assets/117127841/05f12ec4-0c0b-494a-938e-ea5ff0a46f1c)
Agora voltando a tela de configuração de serviços, também podemos ajustar restrições quanto às tentativas de logon ao FTP.
![restrições](https://github.com/toniellima/windows-servem/assets/117127841/42d759d5-6eec-434c-8a47-e3e9badc3974)
podemos habilitar as restrições, também modificando as tentativas máximas e o tempo de espera.
![configurando restrições](https://github.com/toniellima/windows-servem/assets/117127841/26076803-7f53-440a-905c-dea3f23e7f76)









