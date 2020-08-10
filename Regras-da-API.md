Envio de Json:
A api fornece um serviço com exemplo do que cada rota faz, o verbo esperado e a url esperada.

Para acessar este serviço deve utilizar:

**URL**: (http://localhost:8000/api/documentacao) 
**VERBO**:POST

**ARGUMENTOS**
{
	"classe":"App\\Http\\Documentacao\\Controllers\\InteresseController",
	"metodo":"atualizar"
}	


Basta trocar o nome do controller e o nome do método que desejar consultar a documentação.

### Usuários

Ao criar um usuário automaticamente o perfil é definido como USUARIO, e os interesses também são criado com todas as categorias de status como inativa (para mais informações sobre os interesses, deve verificar o tópico _Interesse_).

Um usuário que não está vinculado a nenhuma empresa pode criar uma empresa, ao realizar está ação automaticamente é convertido em funcionário, sendo assim é criado uma empresa um  funcionário e vinculados a este usuário, e seu perfil é alterado para funcionário.

Um usuário de perfil **USUARIO**, pode alterar e excluir seu perfil.

Obs: não é permitido adicionar usuários com e-mail duplicados.

### Interesses

Os Interesses são criado quando um usuário com perfil de **USUARIO** é cadastrado, são cadastrado 10 interesses:

(Supermercados, 		
Sapataria,				
Farmácia,				
Papelaria,				
Cosméticos,			
Material de construção,	
Salão de beleza,		
Automóveis,				
Alimentação,			
Joalheria)

Iniciantemente o status de cada interesse é zero (inativo), estes interesses pode ter o status alterado para um (ativo).			

### Funcionários

Um funcionário é criado quando um usuário cria uma empresa sendo assim este funcionário se torna o funcionário proprietário, visto tem vinculo direto com a empresa, a segunda forma de criar funcionário é quando proprietário cria um funcionário, quando é realizado esta ação, automaticamente é criado um usuário com perfil de FUNCIONÁRIO, um funcionário que está vinculado ao usuário que foi criado e a empresa do proprietário que criou o funcionário.

Somente o proprietário pode alterar, excluir e adicionar novos funcionários e a empresa que possui.
Como os usuários que tem perfil de funcionário estão vinculado a uma empresa mesmo não sendo proprietário, estes não poderão criar empresa.

### Empresas

Empresa só pode ser criada por usuário com perfil de **USUARIO** e só pode ser excluída e alterada pelo usuário que criou, ao excluir uma empresa também é todos os usuário e funcionários vinculado a empresa.




