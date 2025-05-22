=Informações gerais=
Hostname: dtn.sdumont2nd.lncc.br 

Acesso: disponível através da VPN. 

Finalidade: Servidor para transferência de arquivos entre o filesystem Lustre do SDumont Expansão e o filesystem Lustre do SDumont2nd. O servidor está conectado diretamente às redes infiniband dos dois clusters.

=Estrutura de diretórios=
Definições: 
* '''PROJETO''' : é a sigla do projeto de pesquisa cadastrado no SDumont. A sigla do projeto é a mesma em SDumont e SDumont2nd. 
* '''LOGIN''' : é o nome do usuário que acessa o SDumont, fornecido no momento de criação da conta. O nome do usuário é o mesmo em SDumont e SDumont2nd.

O sistema de arquivos Lustre do SDumont está montado em '''/scratch'''.

Os sistemas de arquivos Lustre do SDumont2nd estarão montados em '''/mnt/sdumont2'''.

==Sistema de arquivos do SDumont==
O sistema de arquivos Lustre do SDumont está montado de forma idêntica ao nós de login, ou seja, em /scratch. Quando realizar o acesso SSH ao DTN o usuário estará em seu diretório $SCRATCH do SDumont.

'''Projetos SINAPAD PREMIUM'''
*Dados do projeto: /scratch/PROJETO/ 
*Dados do usuário: /scratch/PROJETO/LOGIN 

'''Projetos de Parceiros e ICTs (aprovados pelo comitê do Consórcio Libra)'''
*Dados do projeto: /petrobr/parceirosbr/PROJETO 
*Dados do usuário: /petrobr/parceirosbr/PROJETO/home/LOGIN 

'''Projetos PETROBRAS'''
*Dados do projeto: /petrobr/PROJETO 
*Dados do usuário: /petrobr/home/LOGIN 

==Sistemas de arquivos do SDumont2nd==
O sistema de arquivos Lustre do SDumont2nd está montado no diretório /mnt/sdumont2 conforme divisão abaixo: 

'''Projetos SINAPAD PREMIUM'''
*Dados do projeto: /mnt/sdumont2/scratch/PROJETO/ 
*Dados do usuário: /mnt/sdumont2/scratch/PROJETO/LOGIN 

'''Projetos de Parceiros e ICTs (aprovados pelo comitê do Consórcio Libra)'''
*Dados do projeto: /mnt/sdumont2/petrobr/parceirosbr/PROJETO 
*Dados do usuário: /mnt/sdumont2/petrobr/parceirosbr/PROJETO/home/LOGIN 

'''Projetos PETROBRAS'''
*Dados do projeto: /mnt/sdumont2/petrobr/PROJETO 
*Dados do usuário: /mnt/sdumont2/scratch/petrobr/home/LOGIN 

=Transferindo dados do SDumont Expansão para o SDumont2nd=
O desempenho para transferência de um único arquivo é muito superior em relação a transferir diretórios com muitos arquivos e subdiretório, podendo ser na ordem de 100x mais rápido. Sempre que possível, crie um arquivo tar do diretório de origem, não é necessário compactar, transfira o arquivo para o SDumont2nd e desempacote no destino. 

Exemplo de criação do arquivo tar:

 $ tar cf meu-arquivo.tar  /path/para/diretorio 

Para realizar a cópia de arquivos utilize o comando <tt>cp -av</tt> e para cópia de diretórios utilize o comando <tt>cp -arv</tt>.

Os exemplos abaixo demonstram a cópia arquivo dados-sd1.tar do SDumont para o SDumont2nd no contexto dos tipos de projetos existentes.

Projetos LNCC 
 $ cp -av /scratch/PROJETO/LOGIN/dados-sd1.tar  /mnt/sdumont2/scratch/PROJETO/LOGIN 

Projetos de ICTs 
 $ cp -av /petrobr/parceirosbr/PROJETO/home/LOGIN/dados-sd1   /mnt/sdumont2/petrobr/parceirosbr/PROJETO/home/LOGIN 

Projetos Petrobras 
 $ cp -av /petrobr/home/LOGIN/dados-sd1   /mnt/sdumont2/petrobr/home/LOGIN

=IMPORTANTE=
No momento, não é recomendado utilizar o comando rsync, pois este apresentou baixo desempenho. Recomendamos que a cópia seja realizada através do cp. 

==Erros conhecidos==
<tt>Cannot send after transport endpoint shutdown</tt>: Pode aparecer ao copiar grandes volumes de dados (muitos arquivos/diretórios). Recomendamos que seja copiado apenas o necessário e diretórios ou arquivos específicos por vez. 