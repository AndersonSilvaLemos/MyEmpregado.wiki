## CSU - Gerenciar Despesas
###  Ator Principal: Administrador
###  Resumo: Este caso de uso tem como objetivo atender a funcionalidade do ator de gerenciar despesa no sistema
###  Pré Condições: Ator deve estar devidamente logado no sistema

***

##  Fluxo Principal
1 - Sistema apresenta últimos lançamento de receitas e despesas

##  Fluxo Alternativo: Incluir Despesa
####  1 - Ator seleciona opção adicionar novo lançamento
####  2 - Sistema carrega tela de cadastro de despesa
####  3 - Ator preenche os campos solicitados e clica em salvar
####  4 - Sistema salva cadastro e atualiza para tela principal de últimos lançamentos

##  Fluxo Alternativo: Alterar Despesa
####  1 - Ator seleciona despesa a ser alterada e clica em editar
####  2 - Sistema carrega o formulário da despesa preenchido com sua informações
####  3 - Ator altera os campos desejados e clica em salvar
####  4 - Sistema salva alterações e atualiza para tela principal de últimos lançamentos

##  Fluxo Alternativo: Excluir Despesa 
####  1 - Ator seleciona despesa a ser excluída e clica em remover
####  2 - Sistema apresenta tela solicitando a confirmação de exclusão
####  3 - Ator confirma
####  4 - Sistema remove registro e atualiza para tela principal de últimos lançamentos

##  Validações e restrições

![Proto](https://github.com/AndersonSilvaLemos/MyEmpregado/blob/master/CSU-MEI.jpg)