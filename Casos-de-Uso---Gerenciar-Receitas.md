## CSU - Gerenciar Receitas
###  Ator Principal: Administrador
###  Resumo: Este caso de uso tem como objetivo atender a funcionalidade do ator de gerenciar receitas no sistema
###  Pré Condições: Ator deve estar devidamente logado no sistema

***

##  Fluxo Principal
1 - Sistema apresenta últimos lançamento de receitas e despesas

##  Fluxo Alternativo: Incluir Receita
####  1 - Ator seleciona opção adicionar novo lançamento
####  2 - Sistema carrega tela de cadastro de receita
####  3 - Ator preenche os campos solicitados e clica em salvar
####  4 - Sistema salva cadastro e atualiza para tela principal de últimos lançamentos

##  Fluxo Alternativo: Alterar Receita
####  1 - Ator seleciona receita a ser alterada e clica em editar
####  2 - Sistema carrega o formulário da receita preenchido com sua informações
####  3 - Ator altera os campos desejados e clica em salvar
####  4 - Sistema salva alterações e atualiza para tela principal de últimos lançamentos

##  Fluxo Alternativo: Excluir Receita 
####  1 - Ator seleciona receita a ser excluída e clica em remover
####  2 - Sistema apresenta tela solicitando a confirmação de exclusão
####  3 - Ator confirma
####  4 - Sistema remove registro e atualiza para tela principal de últimos lançamentos

##  Validações e restrições
#### 1 - Não serão permitidos lançamentos de valores negativos
#### 2 - N
