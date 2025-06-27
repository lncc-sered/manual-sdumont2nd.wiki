# OPEN ONDEMAND
## Índice

- [Open OnDemand: A Sua Porta de Entrada para Supercomputadores](#open-ondemand-a-sua-porta-de-entrada-para-supercomputadores)
  - [Introdução](#introdução)
  - [Para que ele é usado?](#para-que-ele-é-usado)
  - [Por que é importante?](#por-que-é-importante)
- [Como usar o Open OnDemand - OOD](#como-usar-o-open-ondemand---ood)
  - [Compreendendo o layout base do OOD](#compreendendo-o-layout-base-do-ood)
  - [Frame superior ou Barra de Menus](#frame-superior-ou-barra-de-menus)
  - [Gerenciando arquivos no OOD](#gerenciando-arquivos-no-ood)
 
# =EM CONSTRUÇÃO=
Página oficial e documentação do desenvolvedor no link → [Open OnDemand](https://openondemand.org/)

## Open OnDemand: A Sua Porta de Entrada para Supercomputadores##
### Introdução: 
Open OnDemand é uma ferramenta que facilita o acesso a supercomputadores e ambientes de computação de alto desempenho (HPC) por meio de um portal web simples e intuitivo. Em vez de exigir que o usuário saiba usar comandos complicados ou instale programas específicos, o Open OnDemand permite que você utilize esses recursos avançados diretamente do navegador de internet (como o Chrome, Firefox, Safari, etc.), seja no computador, tablet ou até no celular.<br /> 

#### Para que ele é usado?
O Open OnDemand é usado principalmente por estudantes, pesquisadores e profissionais que precisam rodar programas pesados, analisar grandes volumes de dados ou realizar simulações científicas. Com ele, é possível:
- Gerenciar arquivos: criar, mover, copiar, enviar e baixar arquivos entre o seu computador e o ambiente HPC, tudo através de uma interface parecida com a de pastas do seu sistema operacional;
- Submeter e acompanhar tarefas (jobs): você pode enviar trabalhos para serem processados nos supercomputadores e acompanhar o andamento desses trabalhos de forma visual, sem precisar digitar comandos;
- Usar aplicativos interativos: acessar ferramentas como Jupyter Notebook, MATLAB, RStudio e até mesmo uma área de trabalho gráfica, tudo rodando nos servidores potentes do HPC, mas visualizado no seu navegador;
- Acessar terminal: se precisar, também é possível abrir um terminal para comandos avançados, mas sem sair do navegado.


#### Por que é importante?

- Em termos de praticidade:  Antes do Open OnDemand, acessar supercomputadores era algo restrito a quem tinha experiência com linhas de comando e configurações técnicas. Agora, "qualquer pessoa" com uma conta pode começar a usar esses recursos rapidamente, com poucos cliques, tornando a computação de alto dsempenho muito mais acessível e democrática.<br />

- Em termos de desempenho:  O Open OnDemand pode oferecer uma experiência gráfica mais rápida e estável do que o uso tradicional do SSH com encaminhamento X11 (ssh -X), especialmente para aplicações gráficas rodando em ambientes de HPC. Enquanto o ssh -X transmite a interface gráfica diretamente do servidor para o computador do usuário, o que pode resultar em lentidão, alta latência e baixa qualidade gráfica (principalmente em conexões distantes ou instáveis), o Open OnDemand utiliza tecnologias como VNC ou outros protocolos otimizados para acesso remoto a desktops e aplicações gráficas. Isso permite que a interface gráfica seja acessada via navegador, com melhor desempenho e menor latência, já que a renderização da interface é feita no servidor e transmitida de forma mais eficiente para o usuário.<br />
Além disso, o Open OnDemand foi projetado para facilitar o uso de aplicações gráficas interativas em clusters, como Jupyter, RStudio, MATLAB, Visual Studio Code, entre outros, tornando o acesso mais fluido e menos dependente da qualidade da conexão do usuário.<br />
<br />
Referências:<br />
1. [https://onlinelibrary.wiley.com/doi/10.1002/cpe.6114 Open OnDemand: State of the platform, project, and the future]<br />
2. [https://joss.theoj.org/papers/10.21105/joss.00622 Open OnDemand: A web-based client portal for HPC centers]

## Como usar o Open OnDemand - OOD 
Tenha em mente que será necessário previamente ter um usuário cadastrado no supercomputador Sdumont2nd, Para acessar o portal Open On Demand. 

Inicialmente em seu navegador como Chrome, Firefox, Safari, etc. Acesse o link -> [Portal de login do ODD no Sdumont2nd](https://ondemand-auth.sdumont2nd.lncc.br)<br />
Você será direcionado para o a área de login do usuário como mostrado na figura 1:

![image](https://github.com/user-attachments/assets/a786e03f-b6ee-426a-9b2c-549245c1b495) <br />
Figura 1 - Portal de Login de Usuário Sdumont2nd
<br />
<br />
Informe os campos "UserName" com seu nome de usuário previamente cadastrado no Sdumont2nd. <br />
Em seguida digite sua senha no campo "Password" e clique em "Sign in"

Caso a autenticação seja bem sucedida, você será direcionado para o portal efetivo do OOD. Como mostrado na figura 2 (Layout do portal)

### Compreendendo o layout base do OOD
O layout base do OOD é dividido em 2 frames (quadros). Frames superior e Médio, como observado na figura 2.

![layout](https://github.com/user-attachments/assets/899a53a0-14d6-4ee9-ab6b-b9282b65213e) <br />
Figura 2 - Layout Base do OOD.

### Frame superior ou Barra de Menus; 
- Em nosso caso, a Barra de Menus é visível na parte superior da pagina, em forma longitudinal de cor cinza. Como mostrado na figura 3:<br />
![image](https://github.com/user-attachments/assets/02d9d90a-dc06-4694-a1c2-fe5a43fb44b3)
Figura 3 - Frame superior. Menu de aplicações. 

Esses menus organizam as principais funções do Open OnDemand, tornando o uso do ambiente HPC mais acessível e intuitivo para usuários de diferentes níveis de experiência. Abaixo na Tabela 1, uma breve descrição de cada um dos menus da barra superior do Open OnDemand (OOD), listados da esquerda para a direita:


| Menu                | Botão                            | Descrição |
|---------------------|----------------------------------|-----------|
| **Open OnDemand**   |![image](https://github.com/user-attachments/assets/039476d2-5358-41ab-95ce-ce8404508e3a) | Este é o link para a página principal ou dashboard do portal. Clicando aqui, você retorna à tela inicial do Open OnDemand, onde pode acessar rapidamente as principais funcionalidades e informações do sistema. |
| **Files (Arquivos)** |![files](https://github.com/user-attachments/assets/4fb67175-0429-43d4-a5d8-16bc32c5f6db)| Fornece uma interface para gerenciar seus arquivos armazenados no ambiente HPC. Você pode navegar, criar, editar, copiar, mover, enviar (upload) e baixar (download) arquivos diretamente pelo navegador, sem precisar usar comandos no terminal. |
| **Jobs (Tarefas)** |![jobs](https://github.com/user-attachments/assets/9ffedf07-f07b-4b01-9595-4d9ada61123b)| Aqui você pode submeter novos trabalhos (jobs) para serem processados no cluster, acompanhar o status dos jobs em execução, ver os resultados e cancelar tarefas se necessário. O Job Composer facilita a criação dos scripts de execução, tornando o processo mais intuitivo. |
| **Clusters** |![Clusters](https://github.com/user-attachments/assets/850a3dae-8515-4a09-b9c3-d05161772490)| Oferece acesso a terminais Linux via navegador, permitindo que você execute comandos diretamente no cluster, como se estivesse usando um terminal SSH tradicional, mas sem sair do ambiente web.|
| **Interactive Apps (Aplicativos Interativos)** |![interactive_apps](https://github.com/user-attachments/assets/354ded23-612b-422c-81c1-385a63d703ca)|Permite iniciar e gerenciar aplicações gráficas e interativas que rodam no cluster, como Jupyter Notebook, RStudio, MATLAB, VS Code, entre outros. Você configura os recursos necessários (tempo, memória, CPUs) e lança a aplicação, que abre em uma nova aba do navegador.|
| **My Interactive Sessions (Minhas Sessões Interativas)** |![image](https://github.com/user-attachments/assets/e926321b-8fa6-4678-87fe-4a02b1c83652)| Mostra uma lista das sessões interativas que você iniciou, com informações sobre status, recursos alocados e tempo restante. A partir daqui, você pode conectar-se às sessões ativas, visualizar detalhes ou encerrar sessões que não precisa mais.|
| **Help (Ajuda)** |![image](https://github.com/user-attachments/assets/91b89a40-7511-406c-8eb8-8d302a9a48b6)| Fornece acesso a documentação, tutoriais, FAQs e suporte relacionados ao uso do Open OnDemand. É o local para tirar dúvidas e aprender mais sobre as funcionalidades da plataforma. |
| **Logged in as [usuário]** |![image](https://github.com/user-attachments/assets/a9725994-dd73-4151-bdea-310d7482974f)| Exibe o nome do usuário atualmente logado no sistema, confirmando a identidade da conta que está sendo usada para acessar o portal. |
| **Log Out (Sair)** |![image](https://github.com/user-attachments/assets/52e11acc-3b87-4b19-8521-7634494f8306)| Permite encerrar sua sessão no Open OnDemand com segurança, desconectando sua conta do portal e protegendo seus dados. |


### Gerenciando arquivos no OOD

Como mostrado na Tabela 1 o menu "Files" irá revelar o botão ![image](https://github.com/user-attachments/assets/bcb25f17-acd7-45dd-a506-5ea1ce90fb4f). <br />
Ao clicar, você será direcionado para o seu diretório _"HOME"_ , utilizando o gerenciador de arquivos por uma "Interface Gráfica do Usuário", como mostrado na Figura 3 abaixo:

![image](https://github.com/user-attachments/assets/7246b753-59a8-4ac3-a585-37a8994c37ac)
Figura 3 - Menu File, Sub menu Home Directory. 

Observe que neste exemplo existem dois diretórios. O primeiro "downloads" e autoria do usuário. O segundo "ondemand" é gerado pelo próprio OOD. Ele contém informações valiosas para o OOD funcionar. Não apague ou altere este diretório ou arquivos internos a não ser que saiba exatamente o que está fazendo. 

Ainda no sub menu _"Home Directory"_. No frame central, é possível observar uma série de botões com funcionalidades específicas, descritas na tabela 2:

Tabela 2 - Função dos botões disponíveis na área de gestão de arquivos de Usuário
| Ícone                                                                                   |                                     scrição |
|-----------------------------------------------------------------------------------------|---------------------------------------------|
|![image](https://github.com/user-attachments/assets/2dbee02e-fcf6-4d26-8400-6b9824d7f7aa)|Abre um terminal na pasta atual, permitindo executar comandos diretamente no cluster, como se estivesse usando um terminal SSH.|
|![image](https://github.com/user-attachments/assets/6ac7577e-75f2-4941-b63f-be5797ba5fdb)|Atualiza o conteúdo da pasta atual, útil para visualizar arquivos recém-criados ou modificados.| 
|![image](https://github.com/user-attachments/assets/162e0787-eaaa-4798-822c-cde87df56995)|Cria um novo arquivo na pasta atual. Você escolhe o nome e pode editar o conteúdo diretamente no navegador.|
|![image](https://github.com/user-attachments/assets/5c5b0d91-4556-4f06-bb15-faba0c6a8eec)|Cria uma nova pasta (diretório) dentro da pasta atual.|
|![image](https://github.com/user-attachments/assets/2b8ed67d-5ef3-4b1b-8f65-47a16b890a72)|Envia (faz upload de) arquivos do seu computador local para o sistema de arquivos do cluster, na pasta atual.|
|![image](https://github.com/user-attachments/assets/fd0ec8b7-f3bd-4ab6-a605-b17b84b5232d)|Baixa (faz download de) arquivos selecionados do ambiente do cluster para o seu computador local.|
|![image](https://github.com/user-attachments/assets/811a1dcc-a3bc-4f20-8216-75d4eb63bfc3)|Copia ou move arquivos/pastas selecionados para outro local dentro do sistema de arquivos do cluster.|
|![image](https://github.com/user-attachments/assets/e1f68431-2769-44e9-86fe-76a3bf16bc77)|Exclui arquivos ou pastas selecionadas permanentemente. Atenção: geralmente não há lixeira, a exclusão é definitiva.|

Para realizar modificações em arquivos existentes como mover, copiar, colar ou deletar. Observe a caixa de marcação ao lado de cada arquivo ou diretório. Você deve marcar o arquivo que deseja realizar alguma das ações anteriormente descitas, Como no exemplo da Figura 4 abaixo:


![delete_file](https://github.com/user-attachments/assets/0bfb7cb9-c56b-494f-b93a-ad9519dada07)
Figura 4 -  Marcação de arquivos ou diretórios para tomada de ações.

Feito isso você pode clicar em um dos botões da tabela 2 para uma tomada de ação. Por exemplo, para apagar o diretório download, bastaria clicar em ![image](https://github.com/user-attachments/assets/e1f68431-2769-44e9-86fe-76a3bf16bc77) .

### Usando aplicativos interativos no OOD

Para utilizar as aplicações gráficas disponíveis no Sdumont2nd.<br />
Navegue até a aba "Interactive Apps". Como no exemplo abaixo da figura 5, e escolha sua aplicação.

![interative_jupyter](https://github.com/user-attachments/assets/f20c1123-760c-451e-b49a-93aefd9f3ad9)

Figura 5 - Execução de aplicações gráficas no OOD. Destacado em vermelho o programa Jupyter, que será utilizado em nosso exemplo. <br />


Você será direcionado para o menu de seleção de recursos. Como exemplificado na figura 6:<br />
![image](https://github.com/user-attachments/assets/8b70960b-f5a6-4ddf-a9cb-533ca8a8423c) <br />
Figura 6 - Painel de seleção de recursos que será utilizado pelo programa Jupyter.

Na Figura 6 é possível escolher entre 8 menus alguns parâmetros fundamentais para a execução do programa ou função escolhida. Para que haja o uso "racional" dos recursos do Sdumont2nd, tenha em mente o quanto de recursos você deseja utilizar. Entenda melhor o que cada um deste menus significa observando a table 3 abaixo:

Tabela 3 - Descrição resumida da função de cada uma dos menus de seleção de recursos do Sdumond2nd no OOD.  

| Campo/Opção                | Descrição                                                                 |
|----------------------------|---------------------------------------------------------------------------|
| **Jupyter Instance**       | Seleciona a imagem do container (ex: `jupyatos/20221227`) com o ambiente pré-configurado. |
| **Jupyter Lab/Notebook**   | Escolhe entre Jupyter Lab (interface moderna) ou Notebook (interface clássica). |
| **Account**                | Conta/projeto (`prjssi`) que será debitada pelos recursos utilizados.     |
| **Partition**              | Partição do cluster onde o job rodará (ex: `lncc-h100` para GPUs NVIDIA H100). |
| **Number of hours**        | Tempo máximo de execução (em horas). Após expirar, a sessão é encerrada.  |
| **Number of CPU cores**    | Quantidade de núcleos de CPU alocados (aumenta capacidade de processamento). |
| **Total Memory to allocate** | Memória RAM (em MB) reservada para a sessão (importante para datasets grandes). |
| **Number of GPUs**         | Quantidade de GPUs solicitadas (0 = apenas CPU; >0 habilita aceleração GPU). |
| **Email notification**     | Se marcado, envia email quando a sessão estiver ativa para execução.                  |


Após a escolha dos recursos, clique no botão azul "Launch" na parte inferior da tela. <br />
Mas o que realmente está sendo feito ao clicar no botão azul "Launch"? 

1. Submissão do Job: Ao clicar em "Launch", o Open OnDemand envia uma requisição ao Slurm (gerenciador de filas) com os parâmetros selecionados (CPU, memória, GPU, tempo, etc.).

2. Fila de Espera: O Slurm coloca o job na fila apropriada (baseada na partição, como lncc-h100) e aguarda até que os recursos solicitados estejam disponíveis.

3. Alocação de Recursos: Quando os recursos são liberados, o Slurm aloca os núcleos de CPU, memória e GPUs solicitados para o job.

4. Inicialização do Jupyter: O container do Jupyter é iniciado com os recursos alocados, e um link para acessar a interface é gerado.

5. Notificação (opcional): Se ativado, um email é enviado confirmando que a sessão está pronta.

Em outras palavras. O processo é semelhante a submeter um script Slurm manualmente, mas o Open OnDemand automatiza a configuração e o acesso.


Com os recursos do sistema reservados na fila do Slurm. Você verá uma que agora a pagina foi atualizada, informando o "status" da sua solicitação. <br />
Como mostrado na Figura 7 abaixo:

![image](https://github.com/user-attachments/assets/83b5ebf4-2f74-454d-9a48-f375d3cfb8d2)<br />
Figura 7 - Tela de "status" da requisição de recursos e reservada no gerenciador de filas Slurm. Para execução do programa exemplo Jupyter. 

É possível observar 3 campos principais. 

- Created at (Criando em): indicador do momento em que o recurso solicitado foi reservado e alocado no sistema de filas. 
- Time Remaining (Tempo restante): Contabiliza por quanto tempo o usuário ainda pode usufruir dos recursos computacionais solicitados para a execução do programa selecionado. Em nosso exemplo o usuário ainda pode utilizar o Jupyter por 1 hora, assim que a sessão estiver ativa. 
- Session ID (Identificados da Sessão): Um identificador único gerado para facilitar a rastreabilidade da sessão criada. Geralmente é utilizado para facilita a busca de informação sobre a sessão, como arquivos de log e afins. 

Logo abaixo é possível observar também a mensagem "your session is currently starting... Please be patient as this process can take a few mintus" que em tradução livre significa "Sua sessão está começando... Por favor, seja paciente, pois esse processo pode levar alguns minutos". <br />
Este tempo de espera irá depender do volume de ocupação dos recursos computacionais de Sdumont2nd. <br />
Então, seja paciente, este tempo de espera pode ser de segundos ou minutos. Para acelerar o processo de alerta, você pode atualizar a pagina web em seu navegador pressionando a tecla "F5".

Assim que o recuso computacional no Sdumont2nd estiver disponível note que a tela de "status" será atualizada para o padrão mostrado na figura 8 abaixo. <br />
O Slurm irá executar sua tarefa e disponibilizar o link para acesso do Jupyter. Perceba que no campo "Time Remaining" agora é observado 59min, indicando que o processo já está em curso. <br />
![image](https://github.com/user-attachments/assets/01c7bbff-3c02-4b6c-98e4-3a4b0f90253f)<br />
Figura 8 - Tela de "status" atualizada, mostrando que agora o Jupyter já está sendo executado utilizando os recursos solicitados.

Para poder acessar a interface gráfica o Jupyter clique no botão azul "Connect to Jupyter".
![image](https://github.com/user-attachments/assets/d5abd62f-0bac-4d66-b9f4-38a3ea595bf7)

Após isso, uma nova aba em seu navegador será aberta automaticamente. <br /> 
E você será direcionado para o portal do OOD que contem a interface do programa Jupyter. Como mostrado na Figura 9 abaixo:

![image](https://github.com/user-attachments/assets/540f46f7-7fa4-4f0f-a6ac-5fa0ebefbe27)<br />
Figura 9 - _Layout_ do programa Jupyter gerenciado pelo OOD via WEB. 

No caso do Jupyter será solicitado que você escolha um kernel. Como mostrado na figura 10 abaixo:

![image](https://github.com/user-attachments/assets/44a9d922-a1ba-41da-90f6-0a7e797fb293) <br />
Figura 10 - Modo seletor de kernel de trabalho.


Quando Usar Cada Opção?

1. Python 3 (ipykernel): Padrão para notebooks Python.

2. Julia/R: Se o notebook contiver código nessas linguagens.

3. No Kernel: Para editar o notebook sem executar código (ex: documentação).

4. Kernel de Outra Sessão: Se você já tem um kernel rodando (ex: um processo demorado) e quer reutilizá-lo.

Observações:
Se você selecionar um kernel incompatível com o código (ex: usar um kernel R em um notebook Python), os comandos não funcionarão.
A opção "Preferred Kernel" depende das configurações do seu Jupyter ou do administrador do sistema.


Em nosso exemplo vamos escolher o kernel "Python3 (ipykernel)" pois vamos fazer os testes utilizando o python3 para cálculos de função.   


![image](https://github.com/user-attachments/assets/64c38b4d-17b1-4cb2-9e44-d1fb323c079c)

```
import os
import numpy as np
import matplotlib
import matplotlib.pyplot as plt

# Configuração opcional para o cache (resolve o aviso)
os.environ['MPLCONFIGDIR'] = '/tmp/matplotlib_cache'
os.makedirs(os.environ['MPLCONFIGDIR'], exist_ok=True)

# Verifica versões
print("Versão do Numpy:", np.__version__)
print("Versão do Matplotlib:", matplotlib.__version__)

# Cria e plota um gráfico simples
x = np.linspace(0, 10, 100)
y = np.sin(x)

plt.figure(figsize=(8, 4))
plt.plot(x, y, label='sin(x)', color='blue')
plt.title("Teste Funcionando!")
plt.xlabel("X")
plt.ylabel("Y")
plt.legend()
plt.grid(True)

print("\nDiretório atual:", os.getcwd())
plt.show()

```


![image](https://github.com/user-attachments/assets/b4871e51-d79b-4411-b8a7-6f6f8fff9b41)

Escolha suas preferências de execução nos 7 menus observados na Figura 7 e descritos abaixo:

1. RStudio Instace: Primeiro escolha a versão do R-Base que será executado no RStudio. Atualmente temos as versões 4.2.2 e 4.1.2 da R-Base. 
2. Accont : Sua conta associada ao gerenciador de filas SLURM do Sdumont2nd. Ao executar uma aplicação gráfica como o RStudio Server, você está na verdade alocando recursos na fila do SLURM e talvez precise esperar que os recursos desejados sejam liberados para o seu uso. Seja paciente. Marque a caixa de dialogo "I would like to receive an email when the session starts" localizada acima do botão "Launch" ao final da pagina para receber alertas por e-mail sobre quando seu processo estiver disponível para uso. 
3. Partition: Partições do Cluster Sdumond2nd, nomeadas e gerenciadas no SLURM. Escolhas a partição com base na composição de hardware que deseja utilizar. Dependendo da tarefa que desejar pose ser necessário, o uso de GPUs, CPUs ARM entre outras caracteristicas. Consulte a lista de nós computacionais do Sdumond2nd no link -> xxx



![image](https://github.com/user-attachments/assets/19afd579-0484-4671-bb98-42f7b3bdec53)


![image](https://github.com/user-attachments/assets/95036edb-a8a0-4abb-84d9-5641a1c0260e)




