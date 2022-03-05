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





