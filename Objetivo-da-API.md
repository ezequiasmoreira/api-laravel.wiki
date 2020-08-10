# Bem vindo a api de autenticação.

Esta api fornece o serviço de autenticação de usuário através do JWT, é possível cadastrar empresa, funcionário e usuário, o usuário pode ter perfil de **USUARIO** ou **FUNCIONARIO**.
Quando um usuário cadastra uma empresa ele é convertido em funcionário proprietário, e é possível, cadastrar outros funcionários vinculado a esta mesma empresa.
Somente o proprietário pode alterar os demais funcionários.
Os usuários com perfil de **USUARIO** estão vinculado a uma tabela de interesses com algumas categorias predefinidas.


