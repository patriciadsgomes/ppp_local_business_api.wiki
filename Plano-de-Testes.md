Plano de Teste – PPP Local Business API


1. Épico e Estimativa Geral de Esforço em Testes

Para garantir que a PPP Local Business API atenda aos requisitos funcionais e não funcionais (como pruebas de performance) para gerar um sistema eficiente para o cadastro, consulta e gerenciamento de negócios, categorias e produtos por empreendedores e clientes locais. O objetivo é permitir que empreendedores divulguem seus negócios e produtos, enquanto clientes possam encontrar facilmente opções locais, com controle de acesso robusto e respostas claras para cada cenário de uso.

Estimativa Geral de Esforço em Testes
Preparação do ambiente de testes: 2 dias
Elaboração e revisão dos casos de teste: 2 dias
Execução dos testes funcionais automatizados (Mocha, Chai, Supertest): 2 dias
Execução dos testes de performance (K6): 1 dia
Testes manuais exploratórios via Swagger: 1 dia
Análise de resultados, reporte e reexecução após correções: 2 dias
Total estimado: 8 dias úteis

Observação: A estimativa considera um cenário de equipe com experiência em Node.js, testes automatizados e APIs REST, podendo variar conforme surgimento de bugs, mudanças de requisitos ou necessidade de integração com sistemas externos.



1. Identificação do Plano de Teste
Nome: Plano de Teste PPP Local Business API
Versão: 1.0
Data: 07/11/2025
Responsável: [Seu Nome ou Equipe]
2. Introdução
Este plano de teste descreve a abordagem, recursos, cronograma e critérios para testar a PPP Local Business API, garantindo que os requisitos funcionais e não funcionais sejam atendidos.

3. Itens de Teste
Endpoints de autenticação e autorização
Endpoints de cadastro, edição, remoção e consulta de negócios, categorias e produtos
Controle de acesso por roles (business, customer)
Mensagens de erro e status HTTP
Performance dos principais fluxos
4. Itens Não Testados
Integração com sistemas externos (caso não aplicável)
Interface gráfica (não aplicável, API apenas)
5. Abordagem de Teste
Testes Funcionais: Validação dos requisitos de negócio, fluxos positivos e negativos, controle de acesso.
Testes Não Funcionais: Performance (K6), segurança básica (acesso não autorizado).
Testes Automatizados: Mocha, Chai, Supertest, K6.
Testes Manuais: Exploração via Swagger.
6. Critérios de Saída e Aceitação
Todos os testes automatizados devem passar (exit code 0).
Todos os endpoints devem retornar status e mensagens corretas.
O sistema deve suportar a carga definida nos testes de performance.
7. Critérios de Suspensão e Retomada
Testes serão suspensos se o ambiente estiver indisponível ou se falhas críticas bloquearem a execução.
Retomada após correção dos bloqueios.
8. Entregáveis de Teste
Relatórios HTML do Mochawesome (testes funcionais)
Relatórios de performance do K6
Logs de execução e evidências de falhas
9. Tarefas de Teste
Preparação do ambiente (.env, dependências)
Execução dos testes automatizados
Execução dos testes de performance
Análise dos resultados e reporte de defeitos
10. Ambiente de Teste
Node.js, Express, MongoDB (se aplicável)
Variáveis de ambiente configuradas via [.env](vscode-file://vscode-app/private/var/folders/98/pxy2g2m927q4n895t7pkkrc00000gn/T/AppTranslocation/0EFA2F1B-36ED-406E-9C0B-578B580A983D/d/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Endereço base: [http://localhost:3000](vscode-file://vscode-app/private/var/folders/98/pxy2g2m927q4n895t7pkkrc00000gn/T/AppTranslocation/0EFA2F1B-36ED-406E-9C0B-578B580A983D/d/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html)
11. Responsabilidades
Testador: Execução dos testes, reporte de defeitos
Desenvolvedor: Correção de defeitos, suporte ao ambiente
Gerente de QA: Aprovação dos resultados
12. Cronograma
Preparação: [data]
Execução: [data]
Análise e reporte: [data]
13. Riscos
Mudanças de requisitos durante o ciclo de testes
Instabilidade do ambiente de testes
Falta de documentação detalhada dos endpoints
14. Aprovação
[Nome, cargo, data]
