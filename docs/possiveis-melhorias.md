# Possíveis melhorias do projeto

## Objetivo

Este documento apresenta melhorias práticas para a versão atual do Banco Comunitário Solidário. As recomendações foram elaboradas a partir da arquitetura implementada: API Node.js/Express, núcleo em TypeScript, PostgreSQL e interface estática servida pelo mesmo processo.

Os itens estão separados entre correções necessárias para uso responsável, evoluções de qualidade e mudanças arquiteturais que devem depender de requisitos reais. Nenhuma melhoria desta lista está considerada implementada apenas por aparecer neste documento.

## Estado atual relevante

O projeto já possui pontos positivos importantes:

- valores monetários tratados em centavos;
- movimentações financeiras com atualização de saldo e lançamento na mesma transação;
- bloqueio da conta com `SELECT ... FOR UPDATE`;
- separação entre domínio, aplicação, adaptadores HTTP e persistência;
- contratos de repositório para os casos de uso;
- testes unitários para regras monetárias e serviços;
- inicialização controlada da API e verificação inicial da conexão PostgreSQL.

As principais lacunas são ausência de identidade e autorização por recurso, pouca configuração operacional, cobertura limitada de testes de integração e API preparada principalmente para demonstração acadêmica.

## 1. Segurança e confiabilidade

### 1.1 Autenticação e autorização

**Melhoria:** autenticar operadores e clientes com OIDC/OAuth 2.0 e validar a autorização de cada operação.

**Motivo:** hoje qualquer cliente que conheça um identificador pode consultar ou movimentar a conta correspondente. A validação de um token por si só não basta: o caso de uso precisa confirmar a relação entre a identidade autenticada e a conta solicitada.

**Aplicação:** criar um adaptador de identidade no limite HTTP, obter o usuário autenticado no contexto da requisição e checar papéis e propriedade de recurso antes de abrir contas, consultar extratos, registrar movimentações ou alterar responsáveis.

**Critério de conclusão:** contas e operações de terceiros recebem resposta negada, inclusive ao chamar diretamente os endpoints existentes.

### 1.2 HTTPS e configuração segura

**Melhoria:** disponibilizar a aplicação somente por HTTPS em ambiente publicado e impedir conteúdo misto.

**Aplicação:** terminar TLS em proxy reverso ou gateway, encaminhar tráfego interno protegido quando necessário e manter HTTP apenas no ambiente local. Evitar credenciais de banco no código e validar todas as variáveis de ambiente na inicialização.

**Critério de conclusão:** o ambiente publicado não aceita HTTP claro e começa com uma configuração válida ou falha de maneira explícita.

### 1.3 Idempotência nas operações financeiras

**Melhoria:** exigir uma chave de idempotência em depósitos, saques, pagamentos e outros lançamentos que possam ser repetidos por novas tentativas.

**Motivo:** uma falha de rede pode fazer o cliente reenviar uma requisição depois de o servidor já ter confirmado a operação. Sem uma chave, o mesmo movimento pode ser registrado mais de uma vez.

**Aplicação:** receber `Idempotency-Key`, registrar o identificador de maneira única no banco e retornar o resultado original da primeira requisição quando ela for repetida. A chave precisa estar vinculada ao usuário, conta e operação.

**Critério de conclusão:** dois envios da mesma chave não produzem dois lançamentos nem alterações adicionais de saldo.

### 1.4 Limitação de requisições e tamanho de payload

**Melhoria:** limitar o tamanho dos corpos JSON, a frequência de requisições e a quantidade de registros solicitados.

**Aplicação:** configurar `express.json({ limit: ... })`, timeouts no servidor e limites de payload no proxy. Introduzir limites por usuário autenticado e por operação mais sensível. Adotar paginação em listagens e limites máximos para parâmetros de consulta.

**Critério de conclusão:** excesso de tamanho ou frequência é rejeitado de forma previsível e não altera dados nem bloqueia o serviço de maneira descontrolada.

### 1.5 Auditoria financeira

**Melhoria:** registrar quem realizou cada operação, quando ela ocorreu, em qual conta e com qual resultado.

**Motivo:** um log de movimentação contém valores e saldos, mas não necessariamente identifica o operador responsável pela ação.

**Aplicação:** criar uma trilha de auditoria separada dos lançamentos, incluir identificador de correlação e registrar tentativas negadas sem armazenar tokens, senhas ou dados desnecessários.

**Critério de conclusão:** uma transação financeira pode ser rastreada até a identidade e o contexto que a originaram.

## 2. Qualidade da API

### 2.1 Contratos de entrada mais rigorosos

**Melhoria:** validar cada campo antes de chamar os serviços e padronizar as respostas de validação.

**Motivo:** a validação está distribuída entre controladores e serviços. Também existem formatos de entrada variados e respostas que dependem da exceção lançada pelo domínio.

**Aplicação:** adotar um validador de esquema compartilhado ou DTOs explícitos. Definir limites para textos, formatos de e-mail, tipos numéricos e campos opcionais. Padronizar respostas HTTP por código e por estrutura de erro.

**Critério de conclusão:** entradas inválidas produzem um contrato estável, sem vazamento de detalhes internos.

### 2.2 Paginação e consistência de listagens

**Melhoria:** retornar as listagens em páginas com limites e cursores ou offsets definidos.

**Aplicação:** aplicar paginação em contas, clientes, movimentações, solicitações, pagamentos, benefícios e relatórios. Remover ou manter temporariamente endpoints equivalentes, como os dois caminhos existentes para listar transações.

**Critério de conclusão:** listagens grandes têm limite máximo, meta de paginação e ordem determinística.

### 2.3 Health checks funcionais

**Melhoria:** separar o sinal de processo ativo do sinal de dependências disponíveis.

**Motivo:** `/health` responde sem verificar o PostgreSQL. Uma API pode estar viva enquanto não consegue concluir operações financeiras.

**Aplicação:** manter um `GET /health/live` simples e adicionar `GET /health/ready` que execute uma consulta limitada no banco e falhe com semântica adequada quando não estiver pronta.

**Critério de conclusão:** o orquestrador identifica separadamente processo ativo e prontidão para receber tráfego.

### 2.4 Configuração do pool PostgreSQL

**Melhoria:** tornar a conexão PostgreSQL configurável e segura em produção.

**Aplicação:** incluir limites máximos e mínimos do pool, timeout de conexão e de inatividade, SSL/TLS conforme o ambiente e encerramento controlado do pool no desligamento da aplicação.

**Critério de conclusão:** falhas de conexão e indisponibilidade do banco produzem logs claros, sem processos presos ou credenciais expostas.

## 3. Testes e operação

### 3.1 Testes de integração HTTP e banco

**Melhoria:** ampliar os testes além das regras unitárias.

**Aplicação:** usar um banco PostgreSQL temporário ou contêiner automatizado e testar inicialização, criação de conta, saldo insuficiente, concorrência de movimentações, unicidade de referências e respostas HTTP. Executar os testes no CI.

**Casos prioritários:**

- depósito e saque simultâneo na mesma conta;
- pagamento sem saldo suficiente;
- benefício com referência repetida;
- removação ou associação de responsável;
- resposta correta para conta, cliente ou movimento inexistente;
- inicialização da tabela sem perda de dados.

**Critério de conclusão:** alterações no serviço ou no adaptador PostgreSQL são verificadas por testes de aplicação e integração.

### 3.2 Observabilidade

**Melhoria:** adicionar logs estruturados, métricas e traces.

**Aplicação:** registrar método, rota, status, duração e identificador de correlação. Evitar dados pessoais e tokens. Exportar métricas de latência, erros e pool PostgreSQL. Depois, avaliar tracing distribuído com OpenTelemetry.

**Critério de conclusão:** uma requisição lenta ou falha pode ser localizada sem analisar apenas a saída do terminal.

### 3.3 Automação de build e implantação

**Melhoria:** adicionar CI para typecheck, testes e build; publicar imagens ou artefatos reproduzíveis.

**Aplicação:** um pipeline deve instalar dependências, executar testes com PostgreSQL, compilar o TypeScript e gerar um artefato versionado. Configurar migrações entre versões em vez de depender apenas de `CREATE TABLE IF NOT EXISTS` no início da aplicação.

**Critério de conclusão:** um commit só é integrado após passar verificações e o ambiente de execução usa o mesmo artefato testado.

## 4. Evolução da organização interna

### 4.1 Separação modular por áreas funcionais

**Melhoria:** dividir gradualmente o monólito por módulos de negócio, mantendo o mesmo processo e banco.

**Aplicação:** criar limites explícitos para Accounts, Customers, Credit, Cards, Payments, Benefits, Managers e Reports. Cada módulo pode possuir casos de uso e contratos próprios, sem exigir separação em microserviços.

**Critério de conclusão:** novas alterações não precisam cruzar diretamente todos os serviços ou interfaces por falta de fronteiras claras.

### 4.2 Migrações versionadas

**Melhoria:** substituir a criação ad hoc de tabelas por migrações versionadas e reversíveis.

**Motivo:** alterações futuras de índice, restrição, coluna ou tabela precisam ser aplicadas de maneira previsível em bancos existentes.

**Aplicação:** usar uma ferramenta de migração compatível com PostgreSQL e registrar scripts incrementais, índices e dados de demonstração como etapas separadas.

**Critério de conclusão:** banco novo e banco existente chegam ao mesmo versão por meio de comandos reproduzíveis.

### 4.3 Migração gradual de tecnologia

**Melhoria:** adicionar componentes distribuídos apenas após uma necessidade mensurável.

- **Gateway:** útil quando houver múltiplos consumidores, políticas centralizadas ou APIs externas.
- **Keycloak:** útil para centralizar identidade, papéis e autenticação em vários sistemas.
- **RabbitMQ:** útil para tarefas demoradas ou integrações assíncronas, desde que exista outbox, idempotência e tratamento de falhas.
- **Microserviços:** recomendados somente após os módulos terem limites estáveis e a operação justificar separação física.

Essas tecnologias não são pré-requisitos para concluir as melhorias desta fase.

## Prioridade sugerida

### Fase 1 — uso seguro

1. implementar autenticação e autorização por conta;
2. adicionar HTTPS e validação rigorosa de configuração;
3. implementar idempotência em operações financeiras;
4. limitar payload e consumo de recursos;
5. criar auditoria essencial.

### Fase 2 — robustez operacional

1. separar health check liveness/readiness;
2. configurar corretamente o pool PostgreSQL;
3. adicionar testes de integração e concorrência;
4. padronizar contratos de entrada e respostas;
5. instrumentar logs, métricas e traces.

### Fase 3 — manutenção e escala

1. adicionar migrações versionadas;
2. separar módulos funcionais;
3. criar CI de build e testes;
4. adicionar paginação;
5. avaliar gateway, identidade centralizada ou mensageria conforme demanda.

## Resultado esperado

Aplicar essas melhorias em etapas preservaria a simplicidade do monólito modular enquanto reduziria os riscos financeiros e operacionais mais importantes. O ganho maior viria da combinação de identidade/autorização, idempotência, auditoria, testes de concorrência e observabilidade.
