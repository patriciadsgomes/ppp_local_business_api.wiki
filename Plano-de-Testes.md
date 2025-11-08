Plano de Teste – PPP Local Business API


1. Épico e Estimativa Geral de Esforço em Testes

Para garantir que a PPP Local Business API atenda aos requisitos funcionais e não funcionais (como pruebas de performance) para gerar um sistema eficiente para o cadastro, consulta e gerenciamento de negócios, categorias e produtos por empreendedores e clientes locais. O objetivo é permitir que empreendedores divulguem seus negócios e produtos, enquanto clientes possam encontrar facilmente opções locais, com controle de acesso robusto e respostas claras para cada cenário de uso.

Esforço: Médio

2. User Stories e Estimativa de Esforço em Testes

Código | Descrição | Esforço
-- | -- | --
US-01 | Registro de empreendedor no sistema . | 2h
US-02 | Login como empreendedor no sistema | 1h
US-03 | Cadastrar um novo negócio | 2h
US-04 | Editar as informações do negócio | 2h
US-05 | Remover um negócio | 1h
US-06 | Cadastrar categorias| 2h
US-07 | Cadastrar produtos| 2h
US-08 | Editar ou remover produtos e categorias | 2h
US-09 | Consulta de lista de negócios, categorias e produtos cadastrados. | 1h
US-10 | Registro de cliente no sistema | 2h
US-11 | Login como cliente no sistema | 1h
US-12 | Busca de negócios como cliente | 2h
US-13 | Busca como cliente de produtos| 2h
US-14 | Visualizar como cliente detalhes de negócios e produtos | 1h

3. Condições de Teste e Camadas

### US03: Cadastro de Negócio (business)
| ID   | Condição                                         | Resultado Esperado                | Camada |
|------|--------------------------------------------------|-----------------------------------|--------|
| C01  | Cadastro de negócio válido e autenticado         | Negócio cadastrado                | API    |
| C02  | Cadastro de negócio sem autenticação             | Erro deve ser retornado           | API    |
| C03  | Cadastro de negócio com dados inválidos          | Erro deve ser retornado           | API    |
| C04  | Cadastro de negócio sem campos obrigatórios      | Erro deve ser retornado           | API    |

### US07: Cadastro de Produto (business)
| ID   | Condição                                         | Resultado Esperado                | Camada |
|------|--------------------------------------------------|-----------------------------------|--------|
| C05  | Cadastro de produto válido e autenticado         | Produto cadastrado                | API    |
| C06  | Cadastro de produto sem autenticação             | Erro deve ser retornado           | API    |
| C07  | Cadastro de produto para negócio inexistente     | Erro deve ser retornado           | API    |
| C08  | Cadastro de produto com dados inválidos          | Erro deve ser retornado           | API    |

### US12: Consulta de Negócios (customer)
| ID   | Condição                                         | Resultado Esperado                | Camada |
|------|--------------------------------------------------|-----------------------------------|--------|
| C09  | Consulta de negócios autenticado                 | Lista de negócios retornada       | API    |
| C10  | Consulta de negócios sem autenticação            | Lista de negócios retornada       | API    |
| C11  | Consulta de negócios por categoria inexistente   | Lista vazia ou erro retornado     | API    |

### US13: Consulta de Produtos (customer)
| ID   | Condição                                         | Resultado Esperado                | Camada |
|------|--------------------------------------------------|-----------------------------------|--------|
| C12  | Consulta de produtos autenticado                 | Lista de produtos retornada       | API    |
| C13  | Consulta de produtos sem autenticação            | Lista de produtos retornada       | API    |
| C14  | Consulta de produtos por nome inexistente        | Lista vazia ou erro retornado     | API    |

4. Missões de Teste Exploratório

* Testar fluxo completo de empreendedor (business) explorando o registro, login e todas as operações CRUD de negócios, categorias e produtos como um usuário do tipo business.
* Tentar cadastrar entidades com dados válidos, inválidos e duplicados.
* Verificar mensagens de erro, status HTTP e consistência dos dados após cada operação.
* Testar fluxo completo de Cliente (customer) explorando o registro, login e todas as consultas disponíveis como um usuário do tipo customer tentando acessar endpoints restritos (POST, PUT, DELETE) e validar se o acesso é negado corretamente.
* Buscar negócios e produtos por diferentes critérios (nome, categoria, destaque).

5. Testes Não Funcionais

Tipo | Teste | Resultado Esperado
-- | -- | --
Performance | Simular múltiplos usuários acessando endpoints críticos com K6 | A API deve responder dentro do tempo esperado, sem quedas ou erros sob carga moderada/alta.
Performance | Realizar stress test com picos de requisições | A API deve se manter estável ou retornar erros controlados, sem travar ou corromper dados.
Segurança | Tentar acessar endpoints protegidos sem autenticação | A API deve retornar erro 401 (não autorizado).
Segurança | Tentar acessar endpoints restritos com usuário sem permissão | A API deve retornar erro 403 (proibido).
Segurança | Verificar se dados sensíveis não são expostos em respostas ou logs | Nenhum dado sensível deve ser exposto em respostas ou logs.


6. Automação de Testes

ID | Condição | Resultado Esperado | Camada
-- | -- | -- | --
US1.1 | Cadastro como empreendedor ou cliente | Usuário cadastrado com sucesso | API
US1.2 | Login para acessar funcionalidades protegidas | Login realizado com sucesso | API
US2.1 | Cadastrar um novo negócio | Negócio cadastrado com sucesso | API
US2.2 | Consultar a lista de negócios disponíveis | Consulta realizada com sucesso | API
US2.3 | Cadastrar produtos/serviços | Produto/serviço cadastrado com sucesso | API
US2.4 | Consultar produtos/serviços de um negócio | Consulta realizada com sucesso | API
US3.1 | Atualizar meus dados | Dados atualizados com sucesso | API
US3.2 | Remover um produto/serviço | Produto/serviço removido com sucesso | API
US3.3 | Editar informações do meu negócio | Negócio atualizado com sucesso | API
US4.1 | Favoritar um negócio | Negócio favoritado com sucesso | API
US4.2 | Consultar meus negócios favoritos | Consulta realizada com sucesso | API

7. Mapeamento dos Dados de Teste

Os dados estarão mapeados no diretório tests\fixtures da automatização de testes.

8. Defeitos Conhecidos

ID | Defeito | Camada
-- | -- | --
  |   |  


