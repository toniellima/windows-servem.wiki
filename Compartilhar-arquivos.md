## Instalação.
Na página principal e em 'Gerenciar' clique em 'Adicionar funções e recursos'.
![tela inicial](https://github.com/toniellima/windows-servem/assets/117127841/9f87f4b0-c152-40fc-99eb-9c8d3afbf387)
Em seguida, selecione a primeira opção para 'Role-based ...'.
![opção selecionada](https://github.com/toniellima/windows-servem/assets/117127841/c2a300ff-4fc3-4809-930b-0c330340da8c)
Selecione o servidor que irá receber a instalação.
![selecionar servidor](https://github.com/toniellima/windows-servem/assets/117127841/77cc3d15-add0-4d02-9abb-ff139cd868f9)
Verificando as opções abaixo, marque 'File Server' e 'File Server Resource Manager' em 'File and Storage Services' e dê 'Next'.
![file server](https://github.com/toniellima/windows-servem/assets/117127841/cff15eeb-0701-457c-ac79-59fb32a2fce7)
Agora só clica em 'Instalar' para inicializar a instalação.
![instalar](https://github.com/toniellima/windows-servem/assets/117127841/77227f7a-f8f1-491a-8a65-324851882d79)

# Configuração.
Nessa tela na parte principal e em 'Ferramentas', vai em 'File Server Resource Manager' para ir à tela de gerenciamento do serviço.
![iniciando config](https://github.com/toniellima/windows-servem/assets/117127841/5ceb0a62-506a-4ade-b36e-f1e5b33de87b)
Abrirá essa tela de gerenciamento com essa aparência.
![tela](https://github.com/toniellima/windows-servem/assets/117127841/43d0cb1e-375e-4fe0-a38a-e5cdf4fb2a61)
Do lado esquerdo e vá em 'Modelos de tela de arquivo' que aparecerá algumas opções de bloqueio.
![modelo de tela](https://github.com/toniellima/windows-servem/assets/117127841/74b49203-5901-4d37-8123-b537421b3365)
olhando a opção principal do Server Manager, é preciso ir em 'Serviços de Arquivo e Armazenamento' para iniciar a configuração de compartilhamento.
![server 1](https://github.com/toniellima/windows-servem/assets/117127841/8a01ea39-2499-41e4-b874-7357c87654d4)
Clicando aqui em ‘Shares’ irá pra seguinte tela.
![shares](https://github.com/toniellima/windows-servem/assets/117127841/6a7eb05a-6afd-4f76-8881-4682bd6ba2c9)
Clica em 'Para criar um compartilhamento de arquivo, inicie o Assistente de Novo Compartilhamento'. Selecione então Compartilhamento SMB - Avançado.
![novo share](https://github.com/toniellima/windows-servem/assets/117127841/944d7082-13ad-4cb8-af3f-b32f8b64cacd)
Clicando na opção 'Caminho personalizado', coloque um caminho personalizado para o compartilhamento.
![share personalizada](https://github.com/toniellima/windows-servem/assets/117127841/997e08d8-f7b5-424a-bea7-c9115e0ff8d3)
Informe o nome do compartilhamento e uma descrição possível.
![share ifma](https://github.com/toniellima/windows-servem/assets/117127841/8964b55c-6ce0-4282-9e25-bf4f06cd79f6)
Nessa tela, marque ‘Permitir cache de compartilhamento’ e ‘Criptografar acesso aos dados’.
![marcar](https://github.com/toniellima/windows-servem/assets/117127841/b7cbaa6f-9f63-4ff3-8b79-8584891d1d36)
Agora clique em 'Personalizar permissões'.
![permissões](https://github.com/toniellima/windows-servem/assets/117127841/fc4946b1-8143-4be0-a79e-7580c76f23c8)
Clica em ‘Desativar herança’. Depois de confirmar, vamos agora em ‘Adicionar’.
![desativa herança](https://github.com/toniellima/windows-servem/assets/117127841/e9c3ff77-8882-415e-a9c7-f24972354e02)
Clicando em 'Selecionar principal'.
![principal](https://github.com/toniellima/windows-servem/assets/117127841/bde55002-082b-46c1-9ba9-33ebf7817775)
Clica 'Avançado'.
![avançado](https://github.com/toniellima/windows-servem/assets/117127841/fe0fa4a0-f0a9-418e-a5f5-c8716e3ef23c)
Use ‘Encontrar agora’ e role até achar ‘Administrador’. Clique em OK.
![administrador](https://github.com/toniellima/windows-servem/assets/117127841/de1276e7-e2e3-45dc-a165-a6caf5ef878e)
vai ficar assim:
![adm](https://github.com/toniellima/windows-servem/assets/117127841/3dcfe529-5a03-44e3-a4e2-236a46e7fd5f)
Agora dê 'Controle total' e dê OK.
![controle total](https://github.com/toniellima/windows-servem/assets/117127841/2220cd8d-23bc-4d3e-b896-32bf2a6b3bd4)
Refazendo o mesmo processo, mas agora para ‘Usuários’ na tela final, temos a segunda aparência. Dê Aplicar e OK.
![controll ursers](https://github.com/toniellima/windows-servem/assets/117127841/c55a9135-6c3b-453e-8d41-8b7fdc5dbbd6)
Clica 'Next', mais três vezes.
![permiç](https://github.com/toniellima/windows-servem/assets/117127841/4e1d9293-f8ac-4ef0-8dda-285d3497e8a6)
![perm 2](https://github.com/toniellima/windows-servem/assets/117127841/24bb05c6-ddd8-4a48-8bef-0c06dd3de7f8)
![perm 3](https://github.com/toniellima/windows-servem/assets/117127841/0881d748-ce75-4c42-bdd1-7e11963ea497)
Agora na tela de resumo, confirme com um 'Criar'.
![criar](https://github.com/toniellima/windows-servem/assets/117127841/1b04d08b-83e1-4424-b614-12c51be98d67)
Confirme se a tela da interface de compartilhamento está assim.
![resultado tela](https://github.com/toniellima/windows-servem/assets/117127841/1355b7fd-7be4-4612-80b0-8a23e28a6d3b)









