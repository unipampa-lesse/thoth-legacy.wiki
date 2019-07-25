# Thoth: Systematic Review Tool
## User
> Aqui será apresentado os casos de uso referente ao perfil de usuário User
### UC 01
|  Caso de Uso 	| Criar uma conta no sistema|
|:-----------------:	|---	|
| Ator Principal 	|Usuário ainda não cadastrado|
| Pré-Condições 	|Estar na página de _Sing up_|
| Pós-Condições 	|Finalizar com o cadastro finalizado|
| Fluxo Principal 	|**1.** Inseir o nome que será utilizado pelo usuário no campo _Name_|
||**2.** Inseir o email que será utilizado pelo usuário no campo _Email address_|
||**3.** Inseir a senha que será utilizada pelo usuário no campo _Password_|
||**4.** Acionar o botão de _Create new account_|
||**5.** Usuário direcionado para a página dos seus projetos|
|||
| Fluxo Alternativo 	|**4.A.1** Email já cadastrado no sistema|
||**4.A.2** Exibe uma mensagem para o usuário que o email já esta cadastrado no sistema e o mesmo deve escolher outro|
||**4.A.3** Retorna para a página de _Sing up_|
| Fluxo de Execção 	| **Não possui fluxo de exeção**|

***

### UC 02
|  Caso de Uso 	| Pesquisar um Projeto|
|:-----------------:	|---	|
| Ator Principal 	|Usuário ainda não cadastrado|
| Pré-Condições 	|Estar no sistema|
| Pós-Condições 	|Encontrar o projeto desejado|
| Fluxo Principal 	|**1.** Inseir parte ou todo o título do projeto no campo _Search in Thoth_|
||**2.** Acionar o botão de _Search_|
||**3.** Apresentado todos os projetos referentes ao título pesquisado|
|||
| Fluxo Alternativo 	| **Não possui fluxo alternativo**|
| Fluxo de Execção 	| **Não possui fluxo de exeção**|

***
### UC 03
|  Caso de Uso 	| Autenticar-se no sistema|
|:-----------------:	|---	|
| Ator Principal 	|Usuário já cadastrado|
| Pré-Condições 	|Estar na página de _Sign in_|
| Pós-Condições 	|Estar autenticado no sistema|
| Fluxo Principal 	|**1.** Inseir o email no campo _Email address_|
||**2.** Inseir a senha no campo _Password_|
||**4.** Acionar o botão de _Sign In_|
||**5.** Usuário direcionado para a página dos seus projetos|
|||
| Fluxo Alternativo 	|**4.A.1** Email ou senha incorretos|
||**4.A.2** Exibe uma mensagem para o usuário que o email ou a senha estão incorretos|
||**4.A.3** Retorna para a página de _Sing in_|
| Fluxo de Execção 	| **Não possui fluxo de exeção**|

***

### UC 04
|  Caso de Uso 	| Criar um projeto|
|:-----------------:	|---	|
| Ator Principal 	|Usuário já cadastrado|
| Pré-Condições 	|Estar na página de _My Projects_|
| Pós-Condições 	|Estar com um novo projeto criado|
| Fluxo Principal 	|**1.** Acionar o botão de _Create New Project_|
||**2.** Inseir o título do projeto no campo _Title_|
||**3.** Inseir a descrição do projeto no campo _Description_|
||**5.** Usuário direcionado para a página dos seus projetos|
|||
| Fluxo Alternativo 	|**4.A.1** Email ou senha incorretos|
||**4.A.2** Exibe uma mensagem para o usuário que o email ou a senha estão incorretos|
||**4.A.3** Retorna para a página de _Sing in_|
| Fluxo de Execção 	| **Não possui fluxo de exeção**|

***