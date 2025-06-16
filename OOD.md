# OPEN ONDEMAND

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

## Compreendendo o layout base do OOD
O layout base do OOD é dividido em 2 frames (quadros). Frames superior e Médio, como observado na figura 2.
![image](https://github.com/user-attachments/assets/cd35dd21-4d7a-4bbb-9152-ea4cad014fd8)<br />
Figura 2 - Layout Base do OOD.

### Barra de Menus; 
- Em nosso caso, é visível na parte superior da pagina, em forma de uma barra de menus longitudinal de cor cinza. Como mostrado na figura 3:<br />
![image](https://github.com/user-attachments/assets/02d9d90a-dc06-4694-a1c2-fe5a43fb44b3)
Figura 3 - Frame superior. Menu de aplicações. 

Esses menus organizam as principais funções do Open OnDemand, tornando o uso do ambiente HPC mais acessível e intuitivo para usuários de diferentes níveis de experiência. Abaixo uma breve descrição de cada um dos menus da barra superior do Open OnDemand (OOD), listados da esquerda para a direita:


| Menu                | Botão                            | Descrição |
|---------------------|----------------------------------|-----------|
| **Open OnDemand**   |![image](https://github.com/user-attachments/assets/039476d2-5358-41ab-95ce-ce8404508e3a) | Este é o link para a página principal ou dashboard do portal. Clicando aqui, você retorna à tela inicial do Open OnDemand, onde pode acessar rapidamente as principais funcionalidades e informações do sistema. |
| **Files (Arquivos)** | ![files](https://github.com/user-attachments/assets/4fb67175-0429-43d4-a5d8-16bc32c5f6db) | Fornece uma interface para gerenciar seus arquivos armazenados no ambiente HPC. Você pode navegar, criar, editar, copiar, mover, enviar (upload) e baixar (download) arquivos diretamente pelo navegador, sem precisar usar comandos no terminal. |
| **Jobs (Tarefas)** | ![jobs](https://github.com/user-attachments/assets/9ffedf07-f07b-4b01-9595-4d9ada61123b) | Aqui você pode submeter novos trabalhos (jobs) para serem processados no cluster, acompanhar o status dos jobs em execução, ver os resultados e cancelar tarefas se necessário. O Job Composer facilita a criação dos scripts de execução, tornando o processo mais intuitivo. |
| **Clusters** | ![Clusters](https://github.com/user-attachments/assets/850a3dae-8515-4a09-b9c3-d05161772490) | Oferece acesso a terminais Linux via navegador, permitindo que você execute comandos diretamente no cluster, como se estivesse usando um terminal SSH tradicional, mas sem sair do ambiente web. |
| **Interactive Apps (Aplicativos Interativos)** | ![interactive_apps](https://github.com/user-attachments/assets/354ded23-612b-422c-81c1-385a63d703ca) | Permite iniciar e gerenciar aplicações gráficas e interativas que rodam no cluster, como Jupyter Notebook, RStudio, MATLAB, VS Code, entre outros. Você configura os recursos necessários (tempo, memória, CPUs) e lança a aplicação, que abre em uma nova aba do navegador. |
| **My Interactive Sessions (Minhas Sessões Interativas)** | ![image](https://github.com/user-attachments/assets/e926321b-8fa6-4678-87fe-4a02b1c83652)
 | Mostra uma lista das sessões interativas que você iniciou, com informações sobre status, recursos alocados e tempo restante. A partir daqui, você pode conectar-se às sessões ativas, visualizar detalhes ou encerrar sessões que não precisa mais. |
| **Help (Ajuda)** | ![image](https://github.com/user-attachments/assets/91b89a40-7511-406c-8eb8-8d302a9a48b6) | Fornece acesso a documentação, tutoriais, FAQs e suporte relacionados ao uso do Open OnDemand. É o local para tirar dúvidas e aprender mais sobre as funcionalidades da plataforma. |
| **Logged in as [usuário]** | ![image](https://github.com/user-attachments/assets/a9725994-dd73-4151-bdea-310d7482974f) | Exibe o nome do usuário atualmente logado no sistema, confirmando a identidade da conta que está sendo usada para acessar o portal. |
| **Log Out (Sair)** | ![image](https://github.com/user-attachments/assets/52e11acc-3b87-4b19-8521-7634494f8306) | Permite encerrar sua sessão no Open OnDemand com segurança, desconectando sua conta do portal e protegendo seus dados. |




#### 1. Open OnDemand: Visível no menu -> ![image](https://github.com/user-attachments/assets/039476d2-5358-41ab-95ce-ce8404508e3a) <br />
Este é o link para a página principal ou dashboard do portal. Clicando aqui, você retorna à tela inicial (Figura 2) do Open OnDemand, onde pode acessar rapidamente as principais funcionalidades e informações do sistema

#### 2. Files (Arquivos): Visível no menu como no exemplo ao lado: ![image](https://github.com/user-attachments/assets/9e287446-03a7-4a72-abe4-f48c77ba04ce) <br />

Fornece uma interface para gerenciar seus arquivos armazenados no ambiente HPC. Você pode navegar, criar, editar, copiar, mover, enviar (upload) e baixar (download) arquivos diretamente pelo navegador, sem precisar usar comandos no terminal.<br />
Ao clicar em ![image](https://github.com/user-attachments/assets/e55c33e9-3d88-4c97-8d07-580bc5c7187a) você é direcionado para a pasta de projeto do usuário como mostrado na figura 3 abaixo;

![image](https://github.com/user-attachments/assets/46ba6364-a659-4bdf-91d9-f89629d4e800)
Figura 3 - Menu Files. Acesso aos arquivos do usuário. É possível observar a existência de dois diretórios, "downloads" e "ondemand". O diretório ondemand é criado pelo próprio portal, e armazena informações importante o OOD e seu uso. Não apague essa pasta. 
 

#### 3. Jobs (Tarefas): Visível no menu como no exemplo ao lado ->![image](https://github.com/user-attachments/assets/e8779e7e-5512-4ebd-a2da-dc30f116fadf) <br />

Aqui você pode submeter novos trabalhos (jobs) para serem processados no cluster, acompanhar o status dos jobs em execução, ver os resultados e cancelar tarefas se necessário. O Job Composer facilita a criação dos scripts de execução, tornando o processo mais intuitivo

4. Clusters:  Oferece acesso a terminais Linux via navegador, permitindo que você execute comandos diretamente no cluster, como se estivesse usando um terminal SSH tradicional, mas sem sair do ambiente web

5. Interactive Apps (Aplicativos Interativos):  Permite iniciar e gerenciar aplicações gráficas e interativas que rodam no cluster, como Jupyter Notebook, RStudio, MATLAB, VS Code, entre outros. Você configura os recursos necessários (tempo, memória, CPUs) e lança a aplicação, que abre em uma nova aba do navegador

6. My Interactive Sessions (Minhas Sessões Interativas):  Mostra uma lista das sessões interativas que você iniciou, com informações sobre status, recursos alocados e tempo restante. A partir daqui, você pode conectar-se às sessões ativas, visualizar detalhes ou encerrar sessões que não precisa mais

7. Help (Ajuda):  Fornece acesso a documentação, tutoriais, FAQs e suporte relacionados ao uso do Open OnDemand. É o local para tirar dúvidas e aprender mais sobre as funcionalidades da plataforma

8. Logged in as [usuário]:  Exibe o nome do usuário atualmente logado no sistema, confirmando a identidade da conta que está sendo usada para acessar o portal

9. Log Out (Sair):  Permite encerrar sua sessão no Open OnDemand com segurança, desconectando sua conta do portal e protegendo seus dados.



Figura 2: Layout base do OOD. Na parte superior 






