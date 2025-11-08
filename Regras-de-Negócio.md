Regras de negócio do projeto:

**1. Usuários e Papéis (Roles)**

Existem dois tipos de usuários:
business: empreendedor, pode cadastrar, editar e remover negócios, categorias e produtos.
customer: cliente, pode apenas consultar (GET) negócios e produtos, não pode cadastrar, editar ou remover.

**2. Autenticação e Autorização**
O registro e login de usuários é obrigatório para acessar endpoints protegidos.
A autenticação é feita via JWT.
O token JWT deve ser enviado no header Authorization para acessar rotas protegidas.
O sistema valida o papel do usuário antes de permitir ações restritas.

**3. Cadastro e Gerenciamento**
Apenas usuários do tipo business podem:
Cadastrar, editar e remover negócios.
Cadastrar, editar e remover categorías.
Cadastrar, editar e remover produtos.

Usuários do tipo customer não podem acessar endpoints de criação, edição ou remoção (POST, PUT, DELETE) de negócios, categorias ou produtos.

**4. Consultas e Buscas**
Ambos os tipos de usuário podem consultar (GET) negócios e produtos.

Consultas disponíveis:
Buscar negócios por nome, categoria, destaques (Negócio estrela: Negócios mais buscados).
Buscar produtos por nome, destaques (Produto estrela: produto favorito ou mais vendido de cada empreendedor).

**5. Restrições e Validações**
Não é permitido cadastrar usuários com username já existente.
Não é permitido cadastrar categorias, negócios ou produtos duplicados.
Não é permitido cadastrar produtos para negócios inexistentes.
Não é permitido cadastrar negócios em categorias inexistentes.
Não é permitido editar ou remover entidades inexistentes.

O sistema retorna status HTTP apropriados para cada situação (201, 200, 400, 403, 404, 409).

**6. Mensagens de Erro**
O sistema retorna mensagens claras para cada erro de negócio, como:
"Categoria atualizada com sucesso"
"Empreendimento não encontrado"
