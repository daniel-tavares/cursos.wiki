

# Docker-Comandos

## CONCEITOS

### O que é docker ?

- É uma engine de administração de container.
- É uma tecnologia de virtualização, porém, não é um sistema de virtualização tradicional (baseado em máquinas virtuais)
- É um sistema de virtualização baseado em Software (Kernel host compartilhado com os container).
- É baseado em uma tecnologia chamada de LXC (Linux Containers), ou seja, é necessário uma tecnologia unix para rodar os containers.
- É uma tecnologia de linguagem aberta (Open source).
- Desenvolvida na linguagem GO.
- Empacota o software com vários níveis de isolamento (quantidade de: memória, CPU, rede, etc.).


### O que são os containers

Container é o nome dado para a segregação de processos no mesmo kernel, de forma que o processo seja isolado o máximo possível de todo o resto do ambiente. Em termos práticos são File Systems, criados a partir de uma "imagem" e que podem possuir também algumas características próprias:

- Segregação de processos no mesmo kernel (isolamento)
- Sistemas de arquivos criados a partir de uma imagem.
- Ambientes leves e portateis no qual aplicações são executadas.
- Encapsula todos apps e binarios necessários para a execução de um programa.

### O que é uma imagem Dockers?

Uma imagem Docker é a materialização de um modelo de um sistema de arquivos, modelo este
produzido através de um processo chamado build.

   - Modelo de sistema de aquivo para criar um container
   - Imagem é cradas a partir de um processo chamado build.
   - São armazenadas em repositórios no Registry
   - São compostas por uma ou mais camadas
   - Uma camada representa uma ou mais mudança no sistema de arquivo.
   - Uma camada é chamada também de imagem intermediária. A junção dessas camadas formam a imagem.
   - Apenas a ultima camada pode ser alterada quando o container for iniciado.
   - O AUFS(Advanced multi-layered Unification Filesystem) é muito utilizado. (O objetivo da divisão em camadas é o reuso)
   - É possivel compor imagens a partir de camadas de outras imagens. 


### Comparando MV e Docker   

**Maquina vitual**
   
  - Kernel não compartilhado 
  - Biblioteca e binarios proprios
  - Requer uma quantidade de memória maior.
  - Um SO completo por maquina virtual.
  - Arquitetura: apps -> libs/bins -> Guests SO -> hypervisor -> Host OS -> Server.
    
   **Docker**
   
  - Kernel do SO compartilhado com os container
  - Usa biblioteca e binarios da máquina host.
  - Necessidade de memória muito menor.
  - Um SO para varios containers.
  - Arquitetura: apps -> libs/bins -> Container Engine -> Host OS -> Server.

### Arquitetura
 - **Docker Deamon/Server/Engine:** Interface que possui um conjunto de recursos (API, CLI, DOC) que auxiliam no gerenciamento dos containers.
     
     - CLI: Linha de comando para operar um container.
     - API REST: Outra forma de acesso aos recursos dos containers é através de apis.
     - KITEMATIC: Ferramenta grafica, uma alternativa para quem não gosta de linha de comando.
     - **DockerHost:**  SO que hospedarão os containers.
     - **Registry:** São repositórios de imagens na nuvem, como: DockHubs.

## COMANDOS DOCKER

###  Criando e Executando um container (comando run)
O comando **run** é a concatenação de quatro comandos:  **docker container pull**  (baixa a imagem); **docker container create** (criação do container); **docker container start** (inicialização do container); **docker container exec** (execução de comandos dentro do container). Ele sempre cria um novo container.

   >  **docker container run -it debian bash**

 
  - Atributos:
       -  -i (abreviação de iterativo, modo que permite acesso ao terminal)
       -  -t (abreviação de tty. permitir a digitação de texto no terminal)
       -  -it ( é a forma de concatenar os atributos -i -t)
       -  -- rm (remove container  quando o processo é finalizado)
       -  -- name (criar um nome especifico para o container)
         
### Colocando um nome para o container (atributo --name de run)
Cria um nome chamado myNameContainer para o container

 > **docker container run --name myNameContainer -it debian bash:**  

### Exibindo lista de containers (comando ls e ps) 
   Lista todos os containers criados
   >  **docker container ls** 
 
   exibe todos os containes ativos ou processos ativos
   >  **docker container ps:** 

   Exibe os container baixados - ativos e inativos
   > **docker container ps -a:** 
   
   Lista todas as imagens ativas
   > **docker image ls**  
   
  Lista todos os volumes ativos. 
   > **docker volume ls** 
    
### Parar(stop), Reiniciar(restart) e iniciar(Start) container
Para um container com nome deamon-basic
   >**sudo docker container stop deamon-basic:**
   
Reinicia um container com nome deamon-basic   
   >**sudo docker container restart deamon-basic:** 

Inicia um container com nome deamon-basic
   > **sudo docker container start deamon-basic:** 
    
  - Também é possivel executar os comandos acima utilizando o ID ao invés do nome do container.

### Executar comando dentro do container (comando exec)
Com o comando exec vc consegue executar comandos dentro de um container. O comando abaixo lista todos os diretórios de dentro do container.
   > **sudo docker exec ubuntu ls**

### Mapear portas dos containers (atributo -p)
O comando cria um container com servidor nginx mapeando a porta interna(80), do servidor nginx de dentro do container, para ser acessado externamente através da porta (8081).

> **sudo docker container run -p 8081:80 nginx**


### Mapear volumes(atributo -v)
Inicia um container com servidor nginx mapeando um diretorio interno padrão do nginx (/usr/share/nginx/html) para um diretório específico fora do container  (/projeto). Onde $(pwd) é o caminho completo do diretorio atual.
   >  **sudo docker container run -p 4201:80 -v $(pwd)/projeto:/usr/share/nginx/html nginx** 



### Rodar um servidor em background (-d = deamon)
Cria um container baseado em nginx e inicia o servidor internamente na porta 80 e expoe o servico externamente na porta 8080, roda o servidor em background (-d) e nomeia o container para deamon-basic.

 > **sudo docker container run -d --name deamon-basic -p 8080:80 -v $(pwd)/projeto:/usr/shared/nginx/html nginx** 

### Verificar os logs do container
Comando para verificar o log de containers em background
  > **sudo docker container logs deamon-basic:** 
  
### Inspecionar o container
Exibe em formato json diversas caracteristica do container.
  -  **sudo docker container inspect deamon-basic:**

### Removendo imagens e container
Remove uma imagem docker
>**sudo docker rmi ID (sintaxe antiga)**

Remove uma imagem docker (nova sintaxe)
>**sudo docker image rm ID**

Remove um container pelo ID
>**sudo docker rm ID**





































### Construindo imagem com Dockerfile 
O Dockerfile nada mais é do que um meio que utilizamos para criar nossas próprias imagens. o arquivo deve ter o nome de "Dockerfile" sem extensão. 

Exemplo de Arquivo Dockerfile para aplicações java
```
FROM adoptopenjdk/openjdk11:alpine
LABEL "Daniel Tavares"
USER root
ENV TZ=America/Sao_Paulo
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

**FROM:**  Especifica a imagem base a ser utilizada pela nova imagem.
**LABEL:** Especifica vários metadados para a imagem como o mantenedor. A especificação do mantenedor  era feita usando a instrução específica, MAINTAINER que foi substituída pelo LABEL.
**USER:** Especifica qual o usuário que será usado para execução do processo no container 
**ENV:** Especifica variáveis de ambiente a serem utilizadas durante o build.
**ARG:**  Define argumentos que poderão ser informados ao build através do parâmetro --build-arg.
**COPY:** copia o arquivo jar para dentro do container

Comandos para executar o arquivo Dockfile.

Realiza o Build do arquivo Dockfile. Cria uma imagem com o nome portal. O ponto ( . ) indica onde localiza-se o arquivo Dockfile.
> **docker image build -t portal . ** : 

Realiza a execução do conteiner com base na imagem gerada
>**docker container run -p 8080:8080 portal**


