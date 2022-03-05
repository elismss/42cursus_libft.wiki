* Lista C09
>  O que é?   
O makefile é um arquivo usado para definir regras de compilação. O texto contido nele é usado para a compilação, ligação(linking), montagem de arquivos de projeto entre outras tarefas como limpeza de arquivos temporários, execução de comandos, etc.


> Formato  
É composto por regras (rules). Cada regra contém 3 elementos:  
 O *alvo* (target), os *pré-requisitos* e as *instruções* (command). Essas regras possuem o seguinte formato:

``targets: prerequisites``   
	`command  `  
	`command  `   
	`command  `   