# Análise do fluxograma -- Preparação, instalação e validação do MONAN-JEDI no JACI/INPE

## 1. Visão geral

O fluxograma apresenta uma visão abrangente do projeto MONAN-JEDI.
Diferentemente dos diagramas anteriores, concentrados na organização dos
arquivos-fonte e nas modificações do `CMakeLists.txt`, este documento
descreve o ciclo operacional de preparação do ambiente, configuração,
compilação, instalação, testes e execução integrada do MONAN-JEDI no
supercomputador JACI.

O aspecto central é a introdução de um mecanismo de orquestração em
Bash:

``` bash
scripts/monan-jedi.sh
```

Esse script coordena as etapas do processo e delega operações a scripts
auxiliares localizados no diretório `lib/`.

O fluxo considera características específicas da infraestrutura do JACI:

-   SUSE Linux Enterprise Server (SLES);
-   Ambiente HPC HPE Cray EX;
-   Gerenciador de módulos Lmod;
-   Spack-stack 2.0.0;
-   Compilador GCC 12.3.0;
-   MPI Cray MPICH;
-   Gerenciador de filas PBS Pro.

A arquitetura operacional está dividida em seis fases:

1.  Preparação do ambiente;
2.  Orquestração e carregamento da stack;
3.  Configuração, compilação e instalação;
4.  Componentes auxiliares opcionais;
5.  Testes e validação de runtime;
6.  Consolidação dos diagnósticos e execução integrada.

A proposta é coerente como arquitetura de automação. Sua efetiva
prontidão operacional, entretanto, depende de testes que confirmem a
implementação de cada etapa e a compatibilidade entre as ferramentas e
bibliotecas.

------------------------------------------------------------------------

## 2. Fase 1 -- Preparação do ambiente SLES / HPE Cray EX

A primeira fase é executada no nó de login do JACI e contempla duas
atividades.

### 2.1. Configuração do Cray PE e ambiente SLES

O fluxograma prevê:

-   Desativação de ambientes Conda ativos;
-   Apontamento do `TMPDIR` para um diretório apropriado;
-   Carregamento dos módulos básicos do sistema HPE Cray EX.

Os módulos indicados no diagrama são:

``` bash
module load PrgEnv-gnu/8.0.6 gcc-native/12.3
module load craype-x86-trento
module load cray-mpich/8.1.31
module load libfabric/1.22.0
module load cray-pals/1.6.1
```

Essa etapa define o ambiente de compilação e execução. Em sistemas HPC,
a compatibilidade entre compilador, MPI, bibliotecas de comunicação e
arquitetura do processador é determinante para o sucesso da compilação.

É positivo utilizar um conjunto explícito de versões dos módulos, em vez
de depender das configurações padrão do sistema.

### 2.2. Instalação do Spack-stack 2.0.0 e overlay Cray MPICH

O segundo bloco estabelece o ambiente de dependências científicas. O
fluxograma apresenta a obtenção do Spack-stack na versão 2.0.0, a
configuração do ambiente unificado e os seguintes comandos:

``` bash
spack concretize
spack install --fail-fast
spack module lmod refresh -y
spack stack setup-meta-modules
```

O objetivo é disponibilizar as bibliotecas científicas necessárias à
construção do MONAN-JEDI.

**Avaliação técnica:** esta fase está corretamente posicionada antes da
configuração do bundle. É necessário, contudo, garantir que o ambiente
Spack-stack seja compatível com o Cray PE já carregado. Deve-se evitar a
mistura de bibliotecas MPI de implementações diferentes ou de
bibliotecas compiladas com toolchains incompatíveis.

A instalação do Spack pode ser demorada e consumir recursos
significativos. Recomenda-se realizá-la uma única vez por ambiente
concretizado e preservar os arquivos de configuração e os registros
correspondentes.

------------------------------------------------------------------------

## 3. Fase 2 -- Orquestração e carregamento da stack

Esta é uma das principais contribuições arquiteturais do fluxograma. O
script principal:

``` bash
scripts/monan-jedi.sh
```

coordena as atividades. O comando `load` é apresentado como responsável
por:

1.  Carregar bibliotecas e scripts auxiliares;
2.  Interpretar os parâmetros definidos em `config/jaci.yaml`;
3.  Inicializar o ambiente;
4.  Verificar a disponibilidade do Git LFS;
5.  Registrar um snapshot da configuração do ambiente.

Comando indicado:

``` bash
bash scripts/monan-jedi.sh load --config config/jaci.yaml
```

O log previsto é:

``` text
${MONAN_JEDI_LOG_ROOT}/01_stack_environment.log
```

Esse registro permite identificar quais módulos estavam carregados e
quais configurações estavam disponíveis no momento da preparação.

### 3.1. Verificação do Git LFS e mecanismo de fallback

O fluxograma introduz a decisão: **o Git LFS está disponível após o
carregamento da stack?**

-   **Sim:** o processo continua normalmente.
-   **Não:** é acionado um mecanismo de fallback.

O fallback prevê a emissão de aviso, o registro de
`project_fallback_env` e a indicação de que o Git LFS é necessário antes
da etapa `configure`.

É importante diferenciar duas situações:

-   Git LFS ausente, mas os arquivos necessários já estão disponíveis
    localmente;
-   Git LFS ausente e os arquivos necessários ainda não foram baixados.

No segundo caso, o processo deve interromper a configuração com uma
mensagem explicativa, em vez de prosseguir e falhar posteriormente. O
fallback deve ser entendido como um mecanismo de detecção e tratamento
da ausência da ferramenta, não como substituição automática do Git LFS.

------------------------------------------------------------------------

## 4. Fase 3 -- Configuração, compilação e instalação do MONAN-JEDI

Esta fase representa a construção propriamente dita do software e está
dividida em três operações sequenciais.

### 4.1. Configure (ecbuild)

O comando indicado é:

``` bash
bash scripts/monan-jedi.sh configure --config config/jaci.yaml
```

O fluxograma estabelece as seguintes responsabilidades:

-   Clonar e preparar o MPAS-Bundle;
-   Incorporar as modificações do MONAN, incluindo nove fontes
    adicionais;
-   Baixar os dados de teste;
-   Executar a configuração do CMake por meio do ecbuild.

Esta etapa deve preparar o código MPAS/MONAN para que os componentes
sejam reconhecidos pelo sistema de construção.

Ela se relaciona diretamente com a adaptação do
`src/core_atmosphere/CMakeLists.txt` discutida nos diagramas anteriores:

-   Inclusão de `physics/physics_monan/`;
-   Criação de `ATMOSPHERE_CORE_PHYSICS_MONAN_SOURCES`;
-   Inclusão de `module_sprayHFs.F90`;
-   Inclusão de `mpas_vertical_interpolation.F`;
-   Atualização do alvo `core_atmosphere`.

A preparação deve garantir que os arquivos adicionais estejam
disponíveis antes da configuração do CMake. Também é importante que os
dados de teste sejam obtidos e verificados nessa etapa, para que a
ausência de arquivos de entrada não seja confundida posteriormente com
falhas de compilação.

### 4.2. Build (compilação)

O comando indicado é:

``` bash
bash scripts/monan-jedi.sh build --config config/jaci.yaml
```

O fluxograma estabelece como objetivo compilar:

-   `core_atmosphere`;
-   O conjunto indicado de 278 arquivos-fonte;
-   OOPS;
-   IODA;
-   UFO;
-   Saber;
-   MPAS-JEDI.

O diagrama também destaca a necessidade de respeitar o paralelismo e a
disponibilidade de memória RAM.

A compilação de grandes projetos científicos pode consumir bastante
memória, especialmente quando são utilizadas várias tarefas simultâneas.
Recomenda-se que o parâmetro de paralelismo seja configurável no
`config/jaci.yaml`, evitando fixar um número de processos diretamente
nos scripts.

Também é recomendável registrar:

-   Tempo total de compilação;
-   Número de tarefas utilizadas;
-   Memória máxima consumida;
-   Compilador e versão;
-   Resultado da compilação de cada componente.

Essas informações serão úteis para avaliar o desempenho e a
reprodutibilidade do processo no JACI.

### 4.3. Install (instalação)

O comando indicado é:

``` bash
bash scripts/monan-jedi.sh install --config config/jaci.yaml
```

O objetivo é instalar binários, bibliotecas, headers e módulos CMake no
diretório definido por `install.root`, conforme `config/jaci.yaml`.

A separação entre compilação e instalação é uma boa prática. Ela permite
manter o diretório de construção separado do diretório final de
instalação, facilitando a organização do ambiente.

A instalação deve ser validada para garantir que os binários e as
bibliotecas compartilhadas consigam localizar suas dependências
externas.

------------------------------------------------------------------------

## 5. Fase 4 -- Componentes auxiliares opcionais

Esta fase contempla duas ferramentas complementares. O fluxograma
estabelece que sua execução depende das configurações existentes em
`config/jaci.yaml`.

### 5.1. Conversor de observações: obs2ioda

O conversor `obs2ioda` transforma dados observacionais em formatos
compatíveis com o IODA.

Comando indicado:

``` bash
bash scripts/monan-jedi.sh obs2ioda --config config/jaci.yaml
```

O diagrama prevê:

-   Execução somente quando `obs2ioda_enabled = true`;
-   Compilação e publicação do conversor NCAR/obs2ioda sobre a mesma
    stack do JEDI.

A ferramenta é relevante para o fluxo de assimilação de dados, pois
permite preparar observações para utilização pelos componentes do
sistema JEDI.

### 5.2. Pré-processamento: WPS / UNGRIB

O segundo componente é o WPS/UNGRIB.

Comando indicado:

``` bash
bash scripts/monan-jedi.sh wps --config config/jaci.yaml
```

O fluxo contempla:

-   Verificação de `wps_enabled = true`;
-   Compilação;
-   Validação;
-   Publicação do WPS/UNGRIB.

O diagrama também apresenta um comando de teste:

``` bash
bash scripts/monan-jedi.sh wps --config config/jaci.yaml --test-wps
```

O WPS/UNGRIB é utilizado na preparação de dados meteorológicos de
entrada. A separação desse componente em uma fase opcional é adequada,
pois nem todas as instalações ou execuções do MONAN-JEDI necessitam
utilizar o mesmo pré-processamento.

A modularização facilita a manutenção e permite que o ambiente básico
seja construído independentemente dessas ferramentas.

------------------------------------------------------------------------

## 6. Fase 5 -- Suíte de testes e validação de runtime

Esta fase estabelece mecanismos para verificar se o software compilado e
instalado realmente funciona. O diagrama apresenta três níveis de
validação.

### 6.1. Testes leves no nó de login

Comando indicado:

``` bash
bash scripts/monan-jedi.sh test --config config/jaci.yaml
```

O objetivo é executar um subconjunto seguro do CTest. O fluxograma
destaca:

-   Execução no nó de login;
-   Seleção de testes que não exigem grande capacidade computacional;
-   Prevenção de sobrecarga do ambiente de login.

Não é recomendável executar testes paralelos pesados diretamente no nó
de login de um supercomputador. A seleção dos testes precisa ser
explícita, para impedir que testes que demandem muitos recursos sejam
executados nessa etapa.

### 6.2. Testes paralelos via PBS Pro

Comando de submissão:

``` bash
bash scripts/monan-jedi.sh test-pbs --config config/jaci.yaml
```

Comando de consulta dos resultados:

``` bash
bash scripts/monan-jedi.sh test-pbs-result --config config/jaci.yaml
```

O primeiro comando preserva o diretório do repositório, carrega a stack
e submete o CTest ao PBS Pro. O segundo verifica o estado e os
resultados do job mais recente submetido ao PBS.

A utilização do PBS Pro permite executar os testes em nós de computação,
utilizando os recursos apropriados.

Recomenda-se que os relatórios de teste registrem:

-   Identificação do job PBS;
-   Nó ou conjunto de nós utilizados;
-   Número de processos MPI;
-   Código de retorno;
-   Testes aprovados e reprovados;
-   Tempo de execução.

Também é importante garantir que `test-pbs-result` identifique
corretamente o job correspondente à execução que se deseja avaliar,
evitando associar resultados de execuções diferentes.

### 6.3. Contrato de runtime

Comando indicado:

``` bash
bash scripts/monan-jedi.sh test-install --config config/jaci.yaml
```

Essa etapa verifica:

-   Existência dos binários instalados;
-   Disponibilidade das bibliotecas compartilhadas;
-   Headers;
-   Contrato de execução definido em `install.root`.

O conceito de contrato de runtime é interessante porque permite definir
critérios objetivos para considerar uma instalação válida.

  Verificação     Critério esperado
  --------------- ------------------------------------
  Binários        Arquivos presentes e executáveis
  Bibliotecas     Dependências resolvidas
  Headers         Arquivos disponíveis
  Módulos CMake   Arquivos instalados
  Diretório       Correspondência com `install.root`

Verificar a existência dos arquivos não é suficiente para comprovar que
o software funciona. Por isso, essa etapa deve complementar, e não
substituir, os testes funcionais e paralelos.

------------------------------------------------------------------------

## 7. Fase 6 -- Consolidação dos diagnósticos e execução integrada

### 7.1. Coleta e diagnóstico de logs

Comando indicado:

``` bash
bash scripts/monan-jedi.sh logs --config config/jaci.yaml
```

O script `lib/logs.sh` é responsável por consolidar os registros. O
fluxograma indica que essa operação deve:

-   Ser executada ao final do fluxo, inclusive em caso de falha no
    `test-install`;
-   Reunir informações do ambiente, build, CTest e PBS;
-   Produzir um registro único;
-   Retornar código de saída diferente de zero em caso de falha de
    runtime.

É importante manter os logs individuais de cada etapa, além do relatório
agregado. Assim, o diagnóstico não depende exclusivamente de um arquivo
consolidado.

O registro final deve conter, no mínimo:

-   Data e hora;
-   Identificação da execução;
-   Versões dos módulos;
-   Configuração utilizada;
-   Resultado de cada fase;
-   Mensagens de erro;
-   Identificação dos jobs PBS;
-   Status final.

### 7.2. Execução ponta a ponta

O fluxograma apresenta o comando:

``` bash
bash scripts/monan-jedi.sh all --config config/jaci.yaml
```

Esse comando encadeia automaticamente:

``` text
load
  |
configure
  |
build
  |
install
  |
obs2ioda (opcional)
  |
wps (opcional)
  |
test
  |
test-install
  |
logs
```

É uma solução interessante porque oferece uma interface única para
executar todo o processo, facilitando a automação, a documentação e a
reprodução da instalação.

É importante que o comando `all` respeite as dependências entre etapas,
interrompa o fluxo diante de falhas críticas e preserve os códigos de
retorno. Uma falha na compilação, por exemplo, não deve permitir que a
instalação seja considerada bem-sucedida.

Também deve ficar claro como `all` trata os testes PBS: deve aguardar
sua conclusão, consultar seu resultado e só então consolidar o
diagnóstico.

------------------------------------------------------------------------

## 8. Referência rápida dos comandos do orquestrador

O quadro final do fluxograma resume os subcomandos disponíveis.

  -----------------------------------------------------------------------
  Comando                 Script auxiliar         Responsabilidade
  ----------------------- ----------------------- -----------------------
  `load`                  `lib/stack.sh`          Carrega módulos e
                                                  verifica Git LFS

  `configure`             `lib/configure.sh`      Configura o bundle via
                                                  ecbuild/CMake

  `build`                 `lib/build.sh`          Compila os componentes

  `install`               `lib/configure.sh`      Instala os artefatos

  `test`                  `lib/test.sh`           Executa testes locais

  `test-pbs`              `lib/pbs.sh`            Submete testes ao PBS
                                                  Pro

  `test-pbs-result`       `lib/pbs_result.sh`     Consulta resultados PBS

  `test-install`          `lib/install_test.sh`   Valida instalação e
                                                  runtime

  `obs2ioda`              `lib/obs2ioda.sh`       Compila o conversor de
                                                  observações

  `wps` / `test-wps`      `lib/wps.sh`            Compila e valida
                                                  WPS/UNGRIB

  `logs`                  `lib/logs.sh`           Consolida os registros

  `all`                   `monan-jedi.sh`         Executa o pipeline
                                                  completo
  -----------------------------------------------------------------------

A organização demonstra uma separação de responsabilidades: o script
principal funciona como interface de controle, enquanto os scripts
auxiliares implementam operações específicas.

------------------------------------------------------------------------

## 9. Avaliação técnica: pontos fortes e aspectos que merecem atenção

A arquitetura proposta é consistente, mas alguns aspectos precisam ser
verificados na implementação.

### 9.1. Pontos fortes

1.  **Modularização:** cada operação possui um script auxiliar
    independente.
2.  **Reprodutibilidade:** o ambiente é definido por versões específicas
    de módulos e configurações.
3.  **Adequação ao HPC:** diferencia operações no nó de login e nos nós
    de computação.
4.  **Automação:** o comando `all` permite executar o pipeline completo.
5.  **Diagnóstico:** existe uma etapa específica para consolidar os
    logs.
6.  **Flexibilidade:** componentes auxiliares podem ser habilitados ou
    desabilitados.

### 9.2. Pontos de atenção

  -----------------------------------------------------------------------
  Prioridade              Aspecto                 Recomendação
  ----------------------- ----------------------- -----------------------
  Crítica                 Compatibilidade Cray    Verificar consistência
                          PE/Spack                das bibliotecas MPI e
                                                  compiladores

  Crítica                 Git LFS                 Garantir que os
                                                  arquivos necessários
                                                  estejam disponíveis
                                                  antes do configure

  Alta                    Reprodutibilidade       Registrar versões e
                                                  commits de todos os
                                                  repositórios

  Alta                    Build                   Controlar paralelismo e
                                                  consumo de memória

  Alta                    PBS Pro                 Verificar submissão,
                                                  acompanhamento e
                                                  identificação dos jobs

  Alta                    Runtime                 Validar bibliotecas
                                                  compartilhadas e
                                                  caminhos de execução

  Média                   Componentes opcionais   Testar separadamente
                                                  obs2ioda e WPS

  Média                   Logs                    Preservar logs
                                                  individuais e
                                                  consolidados
  -----------------------------------------------------------------------

### 9.3. Compatibilidade Cray PE e Spack

O primeiro cuidado é garantir que o compilador e o MPI utilizados pelo
Spack-stack sejam compatíveis com os módulos carregados na fase 1.

Uma mistura de implementações MPI ou de bibliotecas compiladas com
toolchains incompatíveis pode resultar em erros difíceis de identificar.

### 9.4. Diretórios de repositório, build e instalação

É importante separar três diretórios:

-   Diretório do repositório;
-   Diretório de construção (`build`);
-   Diretório de instalação (`install.root`).

Essa separação permite reconstruir o software sem comprometer uma
instalação já validada.

### 9.5. Tratamento de falhas no comando `all`

Recomenda-se que o orquestrador implemente:

-   Verificação de pré-requisitos;
-   Tratamento de erros;
-   Interrupção em falhas críticas;
-   Registro dos códigos de retorno;
-   Preservação dos logs;
-   Possibilidade de executar fases individualmente.

Também é necessário definir claramente como o comando `all` trata os
testes PBS Pro: aguardar sua conclusão, consultar seu resultado e só
então consolidar o diagnóstico.

------------------------------------------------------------------------

## 10. Relação com os fluxogramas anteriores

Os diagramas apresentados representam diferentes níveis do mesmo
projeto.

### Nível 1 -- Código-fonte: comparação MPAS versus MONAN

Identificação dos arquivos compartilhados e das nove fontes adicionais
do MONAN.

### Nível 2 -- Construção: adaptação do CMakeLists.txt

Inclusão das fontes MONAN, gerenciamento das dependências e integração
ao alvo `core_atmosphere`.

### Nível 3 -- Operação: orquestração MONAN-JEDI no JACI

Preparação, configuração, compilação, instalação, testes, runtime e
diagnóstico.

Essa relação mostra que o trabalho não se limita a compilar o código. É
necessário garantir que as modificações introduzidas na estrutura do
MONAN sejam reconhecidas pelo CMake, compiladas corretamente, instaladas
e posteriormente utilizadas pelos componentes do JEDI.

O novo fluxograma fecha esse ciclo em termos de planejamento
operacional.

------------------------------------------------------------------------

## 11. Recomendações para validação e documentação do projeto

Recomenda-se produzir quatro entregáveis para documentar a implementação
do fluxo.

### 11.1. Relatório de ambiente

Deve registrar:

-   Sistema operacional;
-   Versões dos módulos;
-   Compilador;
-   MPI;
-   Spack-stack;
-   Bibliotecas científicas.

### 11.2. Relatório de compilação

Deve registrar:

-   Commit do MPAS-Bundle;
-   Commit do MONAN;
-   Versões das dependências;
-   Quantidade de fontes;
-   Tempo de compilação;
-   Resultado de cada componente.

### 11.3. Relatório de testes

Deve registrar:

-   Testes CTest executados;
-   Testes aprovados e reprovados;
-   Jobs PBS;
-   Recursos utilizados;
-   Resultados de runtime.

### 11.4. Relatório de execução integrada

Deve demonstrar a execução do comando `all`, com os resultados de cada
fase e os logs consolidados.

Esses documentos fornecem evidências para demonstrar que o ambiente
MONAN-JEDI foi instalado e validado no JACI.

------------------------------------------------------------------------

## 12. Conclusão e parecer técnico

O fluxograma apresenta uma proposta consistente para automatizar a
preparação, instalação e validação do MONAN-JEDI no ambiente HPC do
JACI/INPE.

Seus principais méritos são:

-   Separação das responsabilidades em seis fases;
-   Orquestração centralizada por Bash;
-   Controle das dependências e versões;
-   Adequação à execução em ambiente PBS Pro;
-   Separação dos componentes auxiliares;
-   Consolidação dos diagnósticos;
-   Possibilidade de execução ponta a ponta.

A implementação deve ser acompanhada de testes que comprovem a
compatibilidade do ambiente, a compilação dos componentes, a instalação
e a execução dos testes paralelos.

**Parecer:** o fluxograma constitui uma boa especificação de referência
para o desenvolvimento do sistema de automação MONAN-JEDI no JACI. A
confirmação de que o pipeline está operacional depende, porém, da
comparação com os scripts reais, com o arquivo `config/jaci.yaml` e dos
resultados dos testes no ambiente de destino.

------------------------------------------------------------------------

## 13. Próxima etapa recomendada

A próxima atividade recomendada é realizar uma revisão integrada do
repositório `GAD-DIMNT-CPTEC/MONAN-JEDI`, verificando:

1.  Se `scripts/monan-jedi.sh` implementa todos os subcomandos
    apresentados;
2.  Se os scripts de `lib/` seguem a sequência definida;
3.  Se `config/jaci.yaml` contém todos os parâmetros necessários;
4.  Se a adaptação das nove fontes MONAN está efetivamente incorporada
    ao processo `configure`;
5.  Se os testes PBS Pro e o mecanismo de consolidação de logs funcionam
    conforme o diagrama.

O objetivo é verificar a correspondência entre o fluxograma e a
implementação real, identificando funcionalidades concluídas, pendências
e inconsistências antes de considerar o pipeline pronto para utilização
operacional no JACI.

Essa revisão é a etapa necessária para transformar a proposta de
automação em um procedimento de instalação efetivamente reproduzível.
