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

Um usuário que não está vinculado a nenhuma empresa pode criar uma empresa, ao realizar está ação automaticamente é convertido em funcionário, sendo assim é criado uma empresa e um funcionário vinculados a este usuário, e seu perfil é alterado para funcionário.

### Funcionários





