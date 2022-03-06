* Lista C09
*   O que é?   
> O makefile é um arquivo usado para definir regras de compilação. O texto contido nele é usado para a compilação, ligação(linking), montagem de arquivos de projeto entre outras tarefas como limpeza de arquivos temporários, execução de comandos, etc.


* Formato  
>  É composto por regras (rules). Cada regra contém 3 elementos:  
>   O *alvo* (target), os *pré-requisitos* e as *instruções* (command). Essas regras possuem o seguinte formato:   
>  ``targets: prerequisites``   
>  	`command  `  
>  	`command  `   
>  	`command  `   


~~The targets are file names, separated by spaces. Typically, there is only one per rule.~~   
~~The commands are a series of steps typically used to make the target(s). These need to start with a tab character, not spaces.~~     
~~The prerequisites are also file names, separated by spaces. These files need to exist before the commands for the target are run. These are also called dependencies.~~  


* **Descrição  passo-a-passo :**  
> Definir Variáveis >>> ` NOME=CONTEÚDO`  
A variavel _NAME_ , que tem como _CONTEÚDO_  o nome do arquivo compilado   
`NAME	= libft.a`



> Sources files >>> Listar os arquivos fonte com a variavel SCRS (sources)    
 `SRCS = ft_bzero.c ft_strlen.c ft_strcpy.c ft_strncpy.c ft_strcmp.c\`...     



> Objects >>> Depois disso, usa-los para construir meus _OBJECTS_.  
Pegando meu arquivos com extensão .c do `$(SRC)` e compila-los para os com extensão .o  
`OBJS = ft_bzero.o ft_strlen.o ft_strcpy.o ft_strncpy.o ft_strcmp.o\ `...   
`OBJS = ./*.o`  



> CC  >>>> Define-se CC para nomes de compiladores de C, nesse caso o gcc   
`CC = gcc`   
 


> FLAGS >>>> Serve para definir opções passadas ao compilador
`CFLAGS	=	-Wall -Werror -Wextra`  




> Formato na prática :  
Meu _alvo_ é o nome de uma variavel, neste caso estou dando ao alvo o nome de libft.a   
Os _pré-requisitos_ são os arquivos dados na variável OBJS   
Para criar o libft.a, com os arquivos da OBJS, é dada a _instrução_ :   
###### create libft with "ar" command and rcs flags/// r- add member .o to file .a  c- create libft.a if does no exists, s- make a indice (replace create  sort)

  > * "ar" : comando que cria a libft   ('ar man')   
   *  "-rcs" : flags que significam >   
   1. r : says insert the given object files in to the archive    (substitui o arquivo)   
   2. c : says create the archive if it isn't already there       (cria o arquivo)      
   3. s : says to write an object-file index into the archive     ( cria um index dos arquivos)   
`$(NAME): $(OBJ)`  
	`@ar rc $(NAME) $(OBJ)`   




> Instruções :   
1. Para executar   
`all:		${NAME}`   
2. Para remover arquivos .o    
`clean:`    
    `rm -f ${OBJS}`  
3. Para remover arquivos .a    
`fclean: clean`   
    `rm -f ${NAME}`  
4. Para remover arquivos .c e .o. E repetir a execução   
`re: fclean all`

![image](https://user-images.githubusercontent.com/100980303/156905996-3f35139f-f924-454c-a884-3fae0e5368ef.png)   



