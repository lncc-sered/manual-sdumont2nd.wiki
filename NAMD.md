=NAMD=

[https://www.ks.uiuc.edu/Research/namd/ Página oficial, com documentação]

Teste utilizando o dataset [https://www.ks.uiuc.edu/Research/namd/benchmarks/systems/apoa1_gpu.tar.gz ApoA1 (92.224 atoms)] do [https://www.ks.uiuc.edu/Research/namd/benchmarks/ repositório oficial].

Baixar o arquivo de entrada:

 cd $SCRATCH
 wget https://www.ks.uiuc.edu/Research/namd/benchmarks/systems/apoa1_gpu.tar.gz
 tar -zxvr apoa1_gpu.tar.gz
 cd apoa1_gpu

Todos os exemplos utilizam 1 nó e 1 GPU por nó.

== Compilada ==

'''Em construção'''

----

== NVidia Container ==

Referência: https://catalog.ngc.nvidia.com/orgs/hpc/containers/namd

Lista de versões (tags) disponíveis em: https://catalog.ngc.nvidia.com/orgs/hpc/containers/namd/tags

Versão do exemplo: 3.0.1

As imagens dos container disponíveis no catálogo da NVidia e compatíveis com o SDumont2nd já está presentes dentro do sistema de armazenamento, não sendo necessário o Download.

Os módulos disponíveis, conforme exemplos abaixo, configuram a variável de ambiente <tt>$NAMD_IMAGE</tt> com o caminho correto da imagem, visando facilitar a utilização do script. 

=== Arquitetura GPU H100 ===

Script <tt>sub_namd_container_nvidia_h100.srm</tt>:

```
#!/bin/bash
#SBATCH --nodes=1
#SBATCH --ntasks=24
#SBATCH --ntasks-per-node=24
#SBATCH --gpus-per-node=1
#SBATCH -p lncc-h100_dev
#SBATCH -J namd+apoa1+container-nvidia

#Exibe os nos alocados para o Job
echo $SLURM_JOB_NODELIST
nodeset -e $SLURM_JOB_NODELIST

cd $SLURM_SUBMIT_DIR

#Carrega o ambiente
module load arch_gpu
module load namd/3.0_nv_container

export NAMD_EXE=namd3
export SINGULARITY="singularity run --nv -B ${PWD}:/host_pwd --pwd /host_pwd $NAMD_IMAGE"
$SINGULARITY $NAMD_EXE  +p${SLURM_NTASKS} +devices $CUDA_VISIBLE_DEVICES apoa1_gpures_nve.namd

```

O desempenho obtido para esse teste foi de: 
 PERFORMANCE: 295000  averaging 283.237 ns/day, 0.00061009 sec/step with standard deviation 6.39566e-06



# OBS: O argumento <tt>+p</tt> é usado para especificar o número de núcleos (cores ou tarefas) a serem usados, devendo ser configurado de acordo com o número de tarefas do job (<tt>--ntasks</tt>), bastando utilizar a variável de ambiente <tt>${SLURM_NTASKS}</tt> conforme o exemplo.
# OBS: O argumento <tt>+devices</tt> especifica as GPUs usadas, devendo ser ajustada utilizando a variável de ambiente <tt>$CUDA_VISIBLE_DEVICES</tt>.

----


=== Arquitetura GPU GH200 ===

'''ATENÇÃO:''' O container disponibilizado pela NVidia para essa arquitetura não funcionou corretamente com o benchmark descrito acima (ApoA1 para GPU), devido a algumas diretivas do arquivo de configuração não suportadas. O benchmark [https://www.ks.uiuc.edu/Research/namd/2.13/benchmarks/stmv_nve_cuda.namd stmv_nve_cuda.namd] descrito [https://www.ks.uiuc.edu/Research/namd/benchmarks/previous_benchmarks.htm aqui] transcorreu sem erros. Abaixo o script utilizado em nossos testes.

Script <tt>sub_namd_container_nvidia_gh200.srm</tt>:

```
#!/bin/bash
#SBATCH --nodes=1
#SBATCH --ntasks=72
#SBATCH --ntasks-per-node=72
#SBATCH --gpus-per-node=1
#SBATCH -p lncc-gh200_dev
#SBATCH -J namd+apoa1+container-nvidia_gh200

#Exibe os nos alocados para o Job
echo $SLURM_JOB_NODELIST
nodeset -e $SLURM_JOB_NODELIST

cd $SLURM_SUBMIT_DIR

#Carrega o ambiente
module load arch_gpu_sc
module load namd/3.0_nv_container

export NAMD_EXE=namd3
export SINGULARITY="singularity run --nv -B ${PWD}:/host_pwd --pwd /host_pwd $NAMD_IMAGE"
$SINGULARITY $NAMD_EXE  +p${SLURM_NTASKS} +devices $CUDA_VISIBLE_DEVICES stmv_nve_cuda.namd
```

# OBS: O argumento <tt>+p</tt> é usado para especificar o número de núcleos (cores ou tarefas) a serem usados, devendo ser configurado de acordo com o número de tarefas do job (<tt>--ntasks</tt>), bastando utilizar a variável de ambiente <tt>${SLURM_NTASKS}</tt> conforme o exemplo.
# OBS: O argumento <tt>+devices</tt> especifica as GPUs usadas, devendo ser ajustada utilizando a variável de ambiente <tt>$CUDA_VISIBLE_DEVICES</tt>.


[https://github.com/lncc-sered/manual-sdumont2nd/wiki/07.01-%E2%80%90-Jobs-para-aplica%C3%A7%C3%B5es-conhecidas Início]
----
