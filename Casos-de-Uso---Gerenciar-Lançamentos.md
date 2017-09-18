## CSU - Gerenciar Lançamentos
###  Ator Principal: Administrador
###  Resumo: Este caso de uso tem como objetivo atender a funcionalidade do ator de gerenciar receitas no sistema
###  Pré Condições: Ator deve estar devidamente logado no sistema

***

##  Fluxo Principal
####  1 - Sistema apresenta últimos lançamento de receitas e despesas
####  2 - Sistema disponibiliza opção para pesquisa e inclusão de lançamentos
####  3 - Ator informa pesquisa desejada 
####  4 - Sistema carrega resultados com base na solicitação

##  Fluxo Alternativo: Incluir Lançamento
####  1 - Ator seleciona opção "incluir" na tela principal 
####  2 - Sistema carrega tela de cadastro de lançamentos
####  3 - Ator seleciona tipo de lançamento
####  4 - Ator seleciona a atividade do lançamento
####  5 - Ator preenche os campos restantes e clica em salvar
####  4 - Sistema salva cadastro e atualiza para tela principal de últimos lançamentos

##  Fluxo Alternativo: Alterar Lançamento
####  1 - Ator seleciona Lançamento a ser alterada e clica em editar
####  2 - Sistema carrega o formulário do lançamento preenchido com sua informações
####  3 - Ator altera os campos desejados e clica em salvar
####  4 - Sistema salva alterações e atualiza para tela principal de últimos lançamentos

##  Fluxo Alternativo: Excluir Lançamento 
####  1 - Ator seleciona Lançamento a ser excluído e clica em remover
####  2 - Sistema apresenta tela solicitando a confirmação de exclusão
####  3 - Ator confirma
####  4 - Sistema remove registro e atualiza para tela principal de últimos lançamentos

##  Validações e restrições
#### 1 - Não serão permitidos lançamentos de valores negativos
#### 2 - 

![Proto](https://github.com/AndersonSilvaLemos/MyEmpregado/blob/master/Lancamento.jpg)