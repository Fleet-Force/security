# Fleet Force — Security Design Document

## Sprint 2 — Arquitetura de Segurança e Plano de Defesa

Este documento apresenta a arquitetura de segurança proposta para a plataforma **Fleet Force**, evoluindo a análise de riscos realizada na Sprint 1 para definir como os ativos, dados e serviços da solução deverão ser protegidos.

A Sprint 1 identificou os principais ativos, superfícies de ataque, ameaças e riscos da solução. A Sprint 2 transforma esses riscos em uma estratégia de defesa baseada em:

- identidade e controle de acesso;
- proteção dos dados;
- segurança da aplicação e das APIs;
- segmentação da infraestrutura;
- logging e monitoramento;
- backups e recuperação;
- resposta a incidentes;
- rastreabilidade entre riscos e controles.

> **Status do documento:** arquitetura e controles propostos.
>
> A existência de um controle neste documento não significa que ele já esteja implementado ou validado tecnicamente. A implementação e os testes deverão produzir evidências nas próximas etapas do projeto.

---

# 1. Contexto da solução

A **Fleet Force** é uma solução desenvolvida para o Challenge da Sem Parar Empresas com o objetivo de transformar despesas dispersas de uma frota em informações financeiras mais claras para gestores.

O fluxo principal proposto é:

```text
Entrada de dados
      ↓
Validação
      ↓
Consolidação de custos
      ↓
Benchmark
      ↓
Diagnóstico de ineficiências
      ↓
Cenários de economia
      ↓
Recomendações
```

As principais funcionalidades consideradas neste documento são:

- importação de planilhas CSV/Excel;
- cadastro e consulta de informações da frota;
- consolidação de despesas;
- cálculo de indicadores;
- geração de benchmarks;
- cálculo de cenários de economia;
- histórico de análises;
- relatórios e diagnósticos.

A possibilidade de telemetria continua sendo considerada como uma **extensão futura e opcional**. Ela não é necessária para o diagnóstico financeiro principal e não é assumida como funcionalidade implementada.

---

# 2. Objetivos de segurança

A arquitetura de segurança da Fleet Force busca garantir quatro propriedades principais:

**Confidencialidade**

Informações de uma empresa não devem ser acessadas por usuários de outra empresa nem por pessoas sem autorização.

**Integridade**

Dados financeiros, benchmarks, importações e resultados não devem ser modificados sem autorização ou sem rastreabilidade.

**Disponibilidade**

Os componentes necessários para importações, análises e consultas devem permanecer acessíveis dentro dos níveis de serviço definidos para a aplicação.

**Auditabilidade**

Operações relevantes devem produzir registros suficientes para detectar comportamentos anormais e investigar incidentes.

---

# 3. Premissas e limites

Este Security Design Document considera:

- aplicação Web acessada pela Internet;
- API responsável pelas regras de negócio;
- armazenamento persistente em banco de dados;
- processamento de dados financeiros;
- importação de arquivos fornecidos pelo usuário;
- autenticação e autorização de usuários;
- geração de logs e trilhas de auditoria;
- backups do armazenamento persistente.

Não é assumido acesso a APIs proprietárias da Sem Parar.

Dados de telemetria e dispositivos físicos não fazem parte do fluxo obrigatório desta arquitetura.

---

# 4. Ativos de segurança

A análise da Sprint 1 identificou os seguintes ativos.

| ID | Ativo | Tipo | Criticidade |
|---|---|---|---|
| A01 | Credenciais e sessões | Identidade | Crítica |
| A02 | Dados dos clientes | Dados | Crítica |
| A03 | Dados financeiros da frota | Financeiro | Crítica |
| A04 | Planilhas importadas | Arquivo | Alta |
| A05 | Histórico de análises | Dados | Alta |
| A06 | Relatórios e diagnósticos | Documento | Alta |
| A07 | Aplicação Web | Software | Alta |
| A08 | API e Backend | Software | Crítica |
| A09 | Banco de dados | Infraestrutura | Crítica |
| A10 | Dados de telemetria | Operacional | Alta |
| A11 | Logs e registros de auditoria | Segurança | Alta |
| A12 | Integrações, secrets e configurações | Infraestrutura | Crítica |

---

# 5. Revisão da tríade CIA

O feedback recebido na Sprint 1 solicitou maior detalhamento da tríade CIA, especificamente:

> detalhar por ativo quem pode visualizar e modificar as informações e qual o impacto específico da indisponibilidade.

Por isso, além da criticidade, cada ativo passa a possuir:

- responsáveis por leitura;
- responsáveis por modificação;
- impacto específico sobre confidencialidade;
- impacto específico sobre integridade;
- impacto específico da indisponibilidade.

## 5.1 Modelo de papéis proposto

Os papéis abaixo representam a política de segurança pretendida e não necessariamente papéis já implementados na aplicação.

| Papel | Responsabilidade |
|---|---|
| Gestor da Frota | Gerenciar e analisar dados da própria empresa/frota |
| Administrador da Empresa | Gerenciar usuários e recursos pertencentes à própria empresa |
| Administração da Plataforma | Administrar infraestrutura e operação da Fleet Force |
| Segurança/Auditoria | Investigar eventos e consultar trilhas de auditoria |
| Serviço da Aplicação | Executar operações autorizadas automaticamente |
| Comercial | Receber somente dados comerciais autorizados para geração de lead |

O acesso deverá sempre considerar também o **tenant/empresa** ao qual o recurso pertence.

Um Gestor da Empresa A não pode acessar um recurso da Empresa B mesmo que ambos possuam o mesmo papel.

---

# 6. Matriz CIA por ativo

Legenda:

- **C:** crítico
- **A:** alto
- **M:** médio

| Ativo | C | I | D | Quem pode visualizar | Quem pode modificar | Impacto específico da indisponibilidade |
|---|---:|---:|---:|---|---|---|
| Credenciais e sessões | C | C | A | Usuário acessa somente informações próprias; serviço de autenticação acessa metadados necessários. Senhas nunca são recuperadas em texto puro. | Usuário altera senha/MFA; serviço pode criar, renovar ou revogar sessões. | Usuários não conseguem autenticar ou continuar sessões, bloqueando o acesso à plataforma. |
| Dados dos clientes | C | C | A | Gestores e administradores da própria empresa; acesso excepcional da plataforma deve ser controlado e auditado. | Usuários autorizados da própria empresa e serviços internos validados. | Cadastro, consulta e análise da empresa ficam comprometidos. |
| Dados financeiros | C | C | A | Gestores e administradores autorizados da mesma empresa. | Gestores autorizados e processos de importação/cálculo. | Custos não podem ser consultados ou processados, impedindo novos diagnósticos e decisões financeiras. |
| Planilhas importadas | A | C | M | Usuários autorizados da empresa responsável pela importação. | Usuário envia/substitui entradas permitidas; backend processa e registra os resultados. | Novos períodos não podem ser processados, mas análises previamente persistidas podem continuar disponíveis. |
| Histórico de análises | A | C | A | Gestores e administradores da própria empresa. | Principalmente o backend; correções devem gerar nova versão ou registro auditável. | Gestores perdem capacidade de comparar períodos e acompanhar evolução financeira. |
| Relatórios e diagnósticos | A | C | M | Usuários autorizados da empresa correspondente. | Gerados pelo sistema a partir de dados validados; alteração manual não deve ocorrer sem rastreabilidade. | Usuário não consegue consultar ou exportar diagnósticos, mas dados de origem podem permanecer preservados. |
| Aplicação Web | M | A | A | Interface pública de autenticação e áreas autenticadas conforme autorização. | Somente pipeline de deploy/equipe autorizada. | Usuários não conseguem utilizar a interface, mesmo que backend e dados permaneçam disponíveis. |
| API e Backend | A | C | C | Endpoints somente conforme autenticação e autorização; código e configuração restritos à equipe autorizada. | Deploy/pipeline autorizado e serviços internos. | Importações, cálculos, autenticação e consultas ficam indisponíveis. |
| Banco de dados | C | C | C | Aplicação por credencial restrita e administradores autorizados em situação controlada. | Aplicação dentro das permissões previstas e administração autorizada. | Operações dependentes de persistência ficam impossibilitadas, podendo interromper praticamente toda a plataforma. |
| Dados de telemetria | A | A | M | Usuários da empresa correspondente caso a funcionalidade seja adotada. | Origem autenticada e serviços responsáveis pela ingestão. | Análises complementares de telemetria ficam indisponíveis, sem impedir o diagnóstico financeiro principal. |
| Logs de auditoria | A | C | A | Segurança, auditoria e operadores autorizados. | Aplicações e infraestrutura devem gerar registros; usuários comuns não podem alterá-los. | Detecção e investigação de incidentes são prejudicadas e atividades suspeitas podem permanecer sem rastreabilidade. |
| Secrets e configurações | C | C | A | Apenas serviços e operadores estritamente autorizados. | Pipeline ou administradores autorizados. | Serviços dependentes das credenciais/configurações podem deixar de iniciar ou integrar corretamente. |

---

# 7. Arquitetura de segurança proposta

A arquitetura utiliza defesa em profundidade.

Nenhum mecanismo isolado é considerado suficiente.

```mermaid
flowchart TB
    USER["Gestor / Administrador"]

    subgraph PUBLIC["Zona Pública"]
        EDGE["Firewall / WAF / Reverse Proxy<br/>HTTPS :443"]
        WEB["Aplicação Web"]
    end

    subgraph APP["Zona de Aplicação"]
        API["API / Backend"]
        AUTH["Identidade e Autorização"]
        VALIDATOR["Validação de Arquivos e Entradas"]
        CORE["Motor Financeiro"]
    end

    subgraph DATA["Zona de Dados"]
        DB[("Banco de Dados")]
        BACKUP[("Backups Criptografados")]
    end

    subgraph SECURITY["Zona de Segurança"]
        SECRETS["Secrets / Configurações"]
        LOGS["Logs + Auditoria"]
        MONITOR["Monitoramento + Alertas"]
    end

    USER -->|"TLS"| EDGE
    EDGE --> WEB
    WEB -->|"HTTPS"| API

    API --> AUTH
    API --> VALIDATOR
    API --> CORE

    AUTH --> DB
    VALIDATOR --> DB
    CORE --> DB

    SECRETS --> API
    DB --> BACKUP

    EDGE --> LOGS
    API --> LOGS
    AUTH --> LOGS
    DB -. eventos relevantes .-> LOGS

    LOGS --> MONITOR

    TELEMETRY["Telemetria opcional futura"] -. "canal autenticado" .-> API
```

## 7.1 Exposição à Internet

Somente componentes estritamente necessários devem ser acessíveis externamente.

Como regra proposta:

```text
Internet
   │
   │ HTTPS :443
   ▼
Firewall / WAF / Reverse Proxy
   │
   ▼
Aplicação / API
   │
   │ rede privada
   ▼
Banco de Dados
```

O banco de dados não deve possuir exposição pública direta.

Portas administrativas também não devem ser publicadas na Internet.

---

# 8. Fluxo seguro de uma requisição

Toda operação protegida deverá passar por autenticação, autorização e validação antes de chegar às regras de negócio.

```mermaid
flowchart LR
    A["Requisição HTTPS"] --> B{"Sessão válida?"}

    B -- Não --> X["401 Unauthorized"]

    B -- Sim --> C{"Usuário pode executar<br/>esta operação?"}

    C -- Não --> Y["403 Forbidden<br/>+ ACCESS_DENIED"]

    C -- Sim --> D{"Recurso pertence<br/>ao tenant permitido?"}

    D -- Não --> Y

    D -- Sim --> E["Validação da entrada"]

    E --> F{"Entrada válida?"}

    F -- Não --> Z["400 Bad Request"]

    F -- Sim --> G["Regra de negócio"]

    G --> H["Persistência"]
    H --> I["Registro de auditoria"]
    I --> J["Resposta"]
```

Uma autenticação válida **não implica autorização automática**.

Cada recurso deve validar:

```text
Usuário
+
Papel
+
Empresa/Tenant
+
Recurso
+
Operação solicitada
```

---

# 9. Identidade e acesso

## 9.1 Autenticação

A autenticação deverá utilizar credenciais individuais.

Não serão permitidas contas compartilhadas para usuários administrativos ou gestores.

Controles propostos:

- identificação individual do usuário;
- senha armazenada somente através de hash adequado;
- MFA para contas privilegiadas;
- MFA ou autenticação reforçada para operações críticas;
- limitação de tentativas;
- bloqueio progressivo contra força bruta;
- sessões revogáveis;
- registro de autenticações bem-sucedidas e falhas.

---

# 10. Política de senhas

Política proposta:

- mínimo de 12 caracteres;
- aceitação de frases-senha;
- bloqueio de senhas conhecidamente fracas ou comuns;
- senha nunca armazenada em texto puro;
- alteração obrigatória quando houver evidência de comprometimento;
- recuperação de senha através de token temporário e de uso único;
- token de recuperação com expiração;
- eventos de alteração e recuperação registrados em auditoria.

Não será utilizada criptografia reversível para armazenar senhas.

O armazenamento deverá utilizar algoritmo específico para password hashing, como:

```text
Argon2id
```

ou outro mecanismo equivalente e adequadamente configurado.

---

# 11. MFA

MFA deverá ser obrigatório para:

- administradores da plataforma;
- perfis com privilégios elevados;
- operações administrativas sensíveis.

Também poderá ser utilizado como mecanismo de **step-up authentication** para ações como:

- alteração de credenciais;
- alteração de privilégios;
- exportações sensíveis;
- operações administrativas críticas.

---

# 12. Controle de sessões

Sessões deverão possuir:

- identificadores imprevisíveis;
- expiração;
- renovação controlada;
- possibilidade de revogação;
- encerramento após alteração de senha;
- encerramento quando houver suspeita de comprometimento.

Em aplicações Web baseadas em cookies, a configuração proposta inclui:

```text
HttpOnly
Secure
SameSite
```

Tokens de autenticação não deverão ser armazenados em locais acessíveis desnecessariamente por JavaScript.

---

# 13. Autorização

Será adotado um modelo combinando:

```text
RBAC
+
Validação por tenant/recurso
```

O RBAC define **o que o papel pode fazer**.

A validação por recurso define **sobre quais dados ele pode fazer isso**.

Exemplo:

```text
Gestor possui permissão READ_REPORT
```

Isso não significa:

```text
Gestor pode acessar qualquer relatório.
```

A autorização completa deverá verificar:

```text
READ_REPORT
AND
report.tenantId == user.tenantId
```

---

# 14. Matriz de acesso

| Recurso | Gestor | Admin. Empresa | Plataforma | Segurança | Comercial |
|---|---|---|---|---|---|
| Dados da própria frota | Ler/Alterar | Ler/Alterar | Somente acesso excepcional controlado | Não por padrão | Não |
| Custos financeiros | Ler/Alterar | Ler/Alterar | Excepcional | Não por padrão | Não |
| Importações | Criar/Ler | Criar/Ler | Suporte controlado | Não | Não |
| Diagnósticos | Ler | Ler | Excepcional | Não por padrão | Não |
| Usuários da empresa | Próprio perfil | Administrar empresa | Administração necessária | Não | Não |
| Logs de segurança | Não | Logs limitados | Conforme função | Ler | Não |
| Secrets | Não | Não | Restrito | Restrito quando necessário | Não |
| Dados de lead autorizados | Conforme contexto | Conforme contexto | Operacional | Não | Somente dados autorizados |

O papel comercial não deverá receber automaticamente:

- planilhas;
- dados financeiros brutos;
- histórico completo;
- credenciais;
- dados de outras empresas.

A geração de um diagnóstico não implica automaticamente autorização para compartilhamento comercial dos dados.

---

# 15. Princípio do menor privilégio

Cada identidade deve receber somente as permissões necessárias.

Isso se aplica a:

- usuários;
- administradores;
- aplicação;
- banco de dados;
- pipelines;
- integrações;
- tarefas automatizadas.

Exemplo:

```text
API
↓
usuário de banco próprio
↓
somente permissões necessárias
```

A aplicação não deverá se conectar ao banco utilizando uma conta administrativa global.

---

# 16. Proteção dos dados em trânsito

Toda comunicação externa deverá utilizar:

```text
HTTPS / TLS
```

HTTP não criptografado deverá ser redirecionado ou rejeitado.

A proteção se aplica a:

- navegador → aplicação;
- aplicação → API;
- integrações externas;
- telemetria futura;
- comunicação entre serviços quando atravessar redes não confiáveis.

A versão mínima e a configuração exata do TLS deverão acompanhar os padrões suportados pelo ambiente de implantação.

---

# 17. Proteção dos dados em repouso

Dados persistidos deverão utilizar mecanismos de criptografia em repouso fornecidos pelo banco, volume ou plataforma de infraestrutura.

A proteção deve incluir:

- banco de dados;
- backups;
- arquivos temporários persistentes;
- secrets;
- eventuais arquivos importados armazenados.

Chaves criptográficas não deverão permanecer junto aos dados protegidos quando isso eliminar o benefício da criptografia.

---

# 18. Dados sensíveis e minimização

A aplicação deverá evitar coletar informações sem necessidade funcional.

Princípios adotados:

```text
Coletar apenas o necessário
        ↓
Usar somente para a finalidade definida
        ↓
Restringir acesso
        ↓
Definir retenção
        ↓
Excluir quando não houver necessidade
```

Logs também deverão seguir minimização.

Não deverão registrar:

- senhas;
- tokens completos;
- secrets;
- cookies de sessão;
- números completos de documentos quando desnecessários;
- conteúdo financeiro completo sem justificativa de segurança.

---

# 19. Backups e recuperação

O banco de dados deverá possuir backups automatizados e criptografados.

Estratégia proposta:

- execução periódica;
- retenção definida;
- proteção contra acesso público;
- credenciais separadas da aplicação;
- testes periódicos de restauração;
- monitoramento das falhas de backup.

Como objetivo inicial de arquitetura:

```text
RPO: até 24 horas
RTO: até 4 horas
```

Esses valores representam metas iniciais e deverão ser validados conforme os requisitos reais de disponibilidade da solução.

Backup existente sem teste de restauração não será considerado proteção suficiente.

---

# 20. Segurança das importações

As planilhas são uma das principais superfícies de ataque da Fleet Force.

O fluxo proposto é:

```mermaid
flowchart LR
    A["Upload"] --> B["Limite de tamanho"]
    B --> C["Validação de extensão e formato"]
    C --> D["Parser controlado"]
    D --> E["Validação de estrutura"]
    E --> F["Validação de campos"]
    F --> G["Normalização"]
    G --> H["Persistência"]
    H --> I["Processamento financeiro"]

    B -. inválido .-> X["Rejeitar"]
    C -. inválido .-> X
    D -. erro .-> X
    E -. inválido .-> X
    F -. inválido .-> X
```

Controles:

- tamanho máximo;
- formatos permitidos;
- validação da estrutura;
- rejeição de dados incompatíveis;
- limites de linhas e colunas;
- normalização de valores;
- tratamento seguro de erros;
- não execução de macros;
- não execução de conteúdo incorporado;
- validação dos tipos financeiros;
- registro da importação;
- identificação de quem realizou o upload.

Arquivos não deverão ser interpretados como código.

---

# 21. Prevenção contra Injection

Consultas ao banco deverão utilizar:

- queries parametrizadas;
- ORM/query builder de forma segura;
- validação de tipos;
- listas permitidas para valores estruturais quando necessário.

Não deverá ocorrer:

```text
query = "SELECT ... " + valorDoUsuario
```

Dados fornecidos pelo usuário nunca deverão definir diretamente comandos SQL.

Esse controle responde principalmente ao risco **R03 — SQL Injection**.

---

# 22. Prevenção contra XSS

A aplicação Web deverá:

- escapar conteúdo conforme o contexto;
- evitar inserção direta de HTML não confiável;
- aplicar Content Security Policy quando compatível;
- validar entradas;
- evitar APIs inseguras de renderização;
- utilizar bibliotecas/frameworks respeitando seus mecanismos de escaping.

Cabeçalhos de segurança poderão incluir:

```text
Content-Security-Policy
X-Content-Type-Options
Referrer-Policy
Permissions-Policy
```

---

# 23. CSRF

Caso a autenticação utilize cookies, requisições que alteram estado deverão ser protegidas contra CSRF através de mecanismos adequados, como:

- `SameSite`;
- validação de origem;
- tokens CSRF quando necessários.

---

# 24. Segurança da API

A API deverá aplicar:

- autenticação;
- autorização por endpoint;
- autorização por recurso;
- validação de tenant;
- validação de DTO/schema;
- limites de tamanho;
- rate limiting;
- tratamento padronizado de erros;
- CORS restritivo;
- proteção contra enumeração de recursos;
- auditoria de operações sensíveis.

IDs fornecidos pelo cliente nunca serão considerados prova de autorização.

Exemplo:

```text
GET /fleets/123/report
```

não poderá confiar apenas no `123`.

O backend deverá verificar se a frota pertence ao tenant autenticado.

---

# 25. Tratamento de erros

Mensagens enviadas ao cliente não deverão revelar:

- stack traces;
- queries SQL;
- credenciais;
- nomes internos desnecessários;
- secrets;
- estrutura detalhada da infraestrutura.

Exemplo externo:

```json
{
  "status": 400,
  "code": "INVALID_IMPORT",
  "message": "O arquivo enviado possui dados inválidos."
}
```

Detalhes técnicos poderão ser registrados internamente com um identificador de correlação.

---

# 26. Gerenciamento de secrets

Secrets não deverão ser armazenados diretamente no código-fonte.

Exemplos:

- senha do banco;
- chaves privadas;
- tokens de integração;
- secrets JWT;
- credenciais administrativas.

Modelo:

```text
Aplicação
    │
    ▼
Secret Manager / variável protegida
    │
    ▼
Credencial em tempo de execução
```

Requisitos:

- secrets fora do Git;
- acesso pelo menor privilégio;
- possibilidade de rotação;
- separação por ambiente;
- auditoria de acessos administrativos;
- nunca registrar secret em logs.

---

# 27. Segurança da infraestrutura

## 27.1 Firewall

Somente portas necessárias deverão permanecer acessíveis.

Exemplo de exposição externa:

| Serviço | Exposição |
|---|---|
| HTTPS 443 | Pública |
| HTTP 80 | Redirecionamento opcional para HTTPS |
| Banco de dados | Privada |
| Portas administrativas | Restritas |
| Monitoramento | Restrito |

---

# 28. Segmentação

A infraestrutura deverá separar logicamente:

```text
Internet
   │
   ▼
Zona pública
   │
   ▼
Zona da aplicação
   │
   ▼
Zona de dados
```

O comprometimento da aplicação Web não deverá fornecer acesso administrativo automático ao banco.

---

# 29. Atualizações e dependências

Deverão existir processos para:

- atualização de sistema operacional;
- atualização de runtime;
- atualização de bibliotecas;
- identificação de dependências vulneráveis;
- remoção de serviços desnecessários;
- correção prioritária de vulnerabilidades críticas.

Dependências não utilizadas devem ser removidas para reduzir a superfície de ataque.

---

# 30. Logging e auditoria

Eventos relevantes deverão gerar registros estruturados.

## 30.1 Eventos de identidade

```text
LOGIN_SUCCESS
LOGIN_FAILED
MFA_SUCCESS
MFA_FAILED
USER_BLOCKED
SESSION_REVOKED
PASSWORD_CHANGED
PASSWORD_RESET_REQUESTED
PASSWORD_RESET_COMPLETED
```

## 30.2 Eventos de autorização

```text
ACCESS_DENIED
ROLE_CHANGED
PERMISSION_CHANGED
ADMIN_ACCESS
CROSS_TENANT_ACCESS_BLOCKED
```

## 30.3 Eventos de dados

```text
IMPORT_STARTED
IMPORT_COMPLETED
IMPORT_REJECTED
DATA_UPDATED
DATA_DELETED
DATA_EXPORTED
REPORT_GENERATED
```

## 30.4 Eventos de segurança

```text
RATE_LIMIT_TRIGGERED
INVALID_TOKEN
SUSPICIOUS_REQUEST
VALIDATION_FAILED
SECURITY_CONFIGURATION_CHANGED
```

---

# 31. Estrutura dos logs

Um evento deverá possuir, quando aplicável:

```json
{
  "timestamp": "...",
  "event": "ACCESS_DENIED",
  "userId": "...",
  "tenantId": "...",
  "resource": "...",
  "action": "...",
  "ip": "...",
  "correlationId": "...",
  "result": "DENIED"
}
```

Logs não deverão armazenar secrets ou credenciais.

---

# 32. Monitoramento

Os logs deverão alimentar mecanismos de monitoramento capazes de identificar comportamentos anormais.

```mermaid
flowchart LR
    APP["Aplicação"] --> LOG["Logs estruturados"]
    AUTH["Autenticação"] --> LOG
    API["API"] --> LOG
    INFRA["Infraestrutura"] --> LOG

    LOG --> MON["Monitoramento"]

    MON --> A1["Alertas de autenticação"]
    MON --> A2["Alertas de autorização"]
    MON --> A3["Alertas de disponibilidade"]
    MON --> A4["Alertas de comportamento anormal"]

    A1 --> RESP["Investigação"]
    A2 --> RESP
    A3 --> RESP
    A4 --> RESP
```

Deverão gerar alerta situações como:

- grande quantidade de `LOGIN_FAILED`;
- bloqueios de contas;
- tentativa de acesso entre tenants;
- alteração de papéis administrativos;
- grande volume de exportação;
- aumento anormal de erros 5xx;
- disparo frequente de rate limits;
- indisponibilidade da API;
- falhas em backups;
- alterações inesperadas de configuração.

---

# 33. Riscos identificados na Sprint 1

| ID | Risco | Severidade da Sprint 1 |
|---|---|---|
| R01 | Roubo de credenciais | Crítica |
| R02 | Força bruta | Alta |
| R03 | SQL Injection | Alta |
| R04 | XSS | Alta |
| R05 | Acesso indevido à API | Crítica |
| R06 | Vazamento entre clientes | Alta |
| R07 | Manipulação de planilhas | Crítica |
| R08 | Interceptação de informações | Alta |
| R09 | Indisponibilidade da API | Alta |
| R10 | Falsificação de telemetria | Média |
| R11 | Comprometimento do banco | Alta |
| R12 | Manipulação de referências financeiras | Alta |

---

# 34. Rastreabilidade entre riscos e controles

A arquitetura da Sprint 2 foi construída diretamente a partir dos riscos identificados na Sprint 1.

| Risco | Controles de defesa |
|---|---|
| R01 — Roubo de credenciais | Hash de senha, MFA, sessões seguras, revogação, TLS, monitoramento de autenticação |
| R02 — Força bruta | Rate limiting, bloqueio progressivo, MFA, `LOGIN_FAILED`, alertas |
| R03 — SQL Injection | Queries parametrizadas, ORM seguro, validação de entrada, menor privilégio no banco |
| R04 — XSS | Escaping contextual, CSP, validação e políticas de conteúdo |
| R05 — Acesso indevido à API | Autenticação, RBAC, autorização por recurso, validação de tenant |
| R06 — Vazamento entre clientes | Isolamento lógico por tenant, autorização por recurso e testes cross-tenant |
| R07 — Manipulação de planilhas | Validação de arquivos, schemas, tipos, limites, rastreabilidade e rejeição de entradas inválidas |
| R08 — Interceptação | HTTPS/TLS e proteção de sessões |
| R09 — Indisponibilidade | Rate limiting, monitoramento, alertas, backups e estratégia de recuperação |
| R10 — Telemetria falsificada | Autenticação da origem, validação das mensagens e isolamento da integração futura |
| R11 — Comprometimento do banco | Rede privada, menor privilégio, criptografia, backups e secrets protegidos |
| R12 — Alteração de benchmarks | Versionamento, controle de acesso, auditoria, identificação da fonte e integridade das referências |

Essa rastreabilidade garante que os controles da Sprint 2 não sejam medidas genéricas desconectadas da análise anterior.

---

# 35. Defesa em profundidade

Um atacante não deverá conseguir comprometer toda a plataforma após ultrapassar uma única camada.

```mermaid
flowchart LR
    A["Internet"] --> B["Firewall / WAF"]
    B --> C["TLS"]
    C --> D["Autenticação"]
    D --> E["MFA"]
    E --> F["Autorização"]
    F --> G["Tenant Isolation"]
    G --> H["Validação"]
    H --> I["Aplicação"]
    I --> J["Banco com menor privilégio"]
    J --> K["Auditoria"]
    K --> L["Monitoramento"]
```

---

# 36. Plano de resposta a incidentes

O processo de resposta seguirá seis etapas.

```mermaid
flowchart LR
    A["1. DETECÇÃO"] --> B["2. ANÁLISE"]
    B --> C["3. CONTENÇÃO"]
    C --> D["4. ERRADICAÇÃO"]
    D --> E["5. RECUPERAÇÃO"]
    E --> F["6. LIÇÕES APRENDIDAS"]
    F -. melhoria contínua .-> A
```

---

# 37. Etapa 1 — Detecção

Objetivo:

identificar atividade potencialmente maliciosa ou falha relevante.

Fontes:

- logs;
- alertas;
- usuários;
- monitoramento;
- infraestrutura;
- erros da aplicação.

O incidente deverá receber:

- identificador;
- horário;
- origem;
- sistemas envolvidos;
- responsável pela investigação.

---

# 38. Etapa 2 — Análise

Deverão ser determinadas:

- natureza do evento;
- ativos afetados;
- usuários afetados;
- tenants envolvidos;
- período do incidente;
- informações potencialmente expostas;
- evidências disponíveis;
- impacto;
- severidade.

Logs e evidências não deverão ser destruídos durante a investigação.

---

# 39. Etapa 3 — Contenção

O objetivo é impedir a continuidade do incidente.

Exemplos:

- revogar sessão;
- bloquear usuário;
- rotacionar secret;
- bloquear IP ou origem;
- remover endpoint temporariamente;
- revogar integração;
- restringir permissões.

---

# 40. Etapa 4 — Erradicação

Após a contenção, deve-se eliminar a causa.

Exemplos:

- corrigir vulnerabilidade;
- alterar credenciais;
- remover código comprometido;
- corrigir configuração;
- atualizar dependência;
- restaurar configuração segura.

---

# 41. Etapa 5 — Recuperação

Os serviços deverão retornar de forma controlada.

Atividades:

- restaurar dados quando necessário;
- validar integridade;
- reativar componentes;
- intensificar monitoramento;
- confirmar que a vulnerabilidade foi eliminada.

---

# 42. Etapa 6 — Lições aprendidas

Após o incidente deverá ser realizado um registro contendo:

```text
O que aconteceu?
        ↓
Por que aconteceu?
        ↓
Como foi detectado?
        ↓
Os controles funcionaram?
        ↓
O que deve mudar?
```

O resultado deverá atualizar:

- matriz de riscos;
- controles;
- procedimentos;
- alertas;
- testes;
- documentação.

---

# 43. Incidente 1 — Credenciais comprometidas

## Detecção

Possíveis indicadores:

- login de origem incomum;
- várias tentativas seguidas;
- alteração inesperada de senha;
- comportamento incompatível com histórico;
- denúncia do próprio usuário.

## Contenção

1. bloquear temporariamente a conta;
2. revogar todas as sessões;
3. revogar tokens;
4. impedir alterações administrativas;
5. preservar logs.

## Erradicação

1. redefinir senha;
2. revisar MFA;
3. investigar origem do comprometimento;
4. verificar se outros usuários foram afetados;
5. rotacionar credenciais adicionais se necessário.

## Recuperação

1. confirmar identidade do usuário;
2. habilitar acesso novamente;
3. monitorar novas autenticações;
4. revisar ações executadas durante a sessão comprometida.

## Lições aprendidas

Avaliar:

- necessidade de alterar regras de autenticação;
- eficiência do MFA;
- thresholds de alertas;
- comportamento do rate limiting.

Riscos associados:

```text
R01
R02
R05
```

---

# 44. Incidente 2 — Vazamento de dados entre clientes

Exemplo:

um usuário da Empresa A consegue consultar dados pertencentes à Empresa B.

## Detecção

Possíveis fontes:

- `CROSS_TENANT_ACCESS_BLOCKED`;
- auditoria;
- denúncia de usuário;
- testes;
- comportamento anormal da API.

## Contenção

1. desabilitar o endpoint vulnerável quando necessário;
2. bloquear a operação afetada;
3. identificar tenants envolvidos;
4. preservar logs e evidências;
5. impedir novas consultas indevidas.

## Erradicação

1. corrigir validação de tenant;
2. revisar endpoints semelhantes;
3. revisar consultas;
4. criar testes automatizados cross-tenant;
5. revisar permissões.

## Recuperação

1. validar o patch;
2. executar testes;
3. reativar o endpoint;
4. monitorar acessos;
5. confirmar ausência de novas violações.

## Tratamento de dados

Caso informações pessoais ou empresariais tenham sido expostas, deverá ser realizada avaliação do incidente segundo as responsabilidades legais e procedimentos aplicáveis, incluindo eventual necessidade de comunicação às partes competentes.

Riscos associados:

```text
R05
R06
R11
```

---

# 45. Incidente 3 — Ataque contra aplicação ou API

Cenários considerados:

- SQL Injection;
- XSS;
- requisições maliciosas;
- abuso da API;
- tentativa de indisponibilidade.

## Detecção

Indicadores:

- aumento de erros;
- padrões anormais de requisições;
- `RATE_LIMIT_TRIGGERED`;
- `VALIDATION_FAILED`;
- alertas do WAF;
- consultas anormais;
- indisponibilidade.

## Contenção

1. bloquear origem quando apropriado;
2. aplicar regras temporárias de WAF;
3. limitar endpoints;
4. retirar componente afetado de operação caso necessário;
5. preservar evidências.

## Erradicação

1. identificar a vulnerabilidade;
2. corrigir código/configuração;
3. atualizar dependências;
4. revisar endpoints relacionados;
5. executar testes de segurança.

## Recuperação

1. publicar versão corrigida;
2. validar integridade dos dados;
3. restaurar dados quando necessário;
4. aumentar monitoramento temporariamente.

## Lições aprendidas

Avaliar:

- cobertura de testes;
- eficácia da validação;
- regras de WAF;
- rate limiting;
- alertas;
- processos de revisão de código.

Riscos associados:

```text
R03
R04
R09
R11
```

---

# 46. Incidente adicional — Manipulação de dados financeiros

Por a Fleet Force produzir diagnósticos financeiros, alteração indevida de dados pode gerar um resultado tecnicamente válido, mas financeiramente incorreto.

## Detecção

- divergência entre arquivo e dados processados;
- alteração inesperada;
- valores fora dos limites esperados;
- mudanças em referências;
- auditoria de operações.

## Contenção

- suspender diagnóstico afetado;
- preservar versão dos dados;
- impedir propagação do resultado;
- identificar usuário/processo responsável.

## Erradicação

- corrigir dados;
- corrigir validação;
- restaurar versão confiável;
- revisar regras de autorização.

## Recuperação

- recalcular indicadores;
- regenerar relatório;
- identificar resultados afetados;
- informar usuários quando necessário.

Riscos associados:

```text
R07
R12
```

---

# 47. Fluxo completo de segurança da Fleet Force

```mermaid
flowchart TD
    USER["Usuário"] --> TLS["HTTPS / TLS"]

    TLS --> EDGE["Firewall / WAF"]

    EDGE --> AUTH{"Autenticado?"}

    AUTH -- Não --> DENY1["Rejeitar"]

    AUTH -- Sim --> MFA{"MFA necessário?"}

    MFA -- Sim --> MFA_CHECK["Validar segundo fator"]
    MFA_CHECK --> AUTHZ

    MFA -- Não --> AUTHZ{"Autorizado?"}

    AUTHZ -- Não --> DENY2["ACCESS_DENIED"]

    AUTHZ -- Sim --> TENANT{"Tenant correto?"}

    TENANT -- Não --> DENY3["CROSS_TENANT_ACCESS_BLOCKED"]

    TENANT -- Sim --> VALIDATE["Validar entrada"]

    VALIDATE --> BUSINESS["Executar regra de negócio"]

    BUSINESS --> DB[("Banco privado")]

    DB --> RESULT["Resultado"]

    RESULT --> AUDIT["Auditoria"]

    AUDIT --> MONITOR["Monitoramento"]

    MONITOR --> ALERT{"Evento suspeito?"}

    ALERT -- Sim --> INCIDENT["Resposta a incidente"]
    ALERT -- Não --> END["Operação concluída"]
```

---

# 48. Estratégia de validação dos controles

Os mecanismos descritos neste documento somente deverão ser considerados efetivos após testes.

## Identidade

Testar:

- senha incorreta;
- força bruta;
- sessão expirada;
- token revogado;
- alteração de senha;
- MFA.

## Autorização

Testar:

```text
Usuário A → dados da Empresa A → PERMITIDO

Usuário A → dados da Empresa B → NEGADO
```

## Injection

Enviar entradas contendo tentativas de manipulação de queries.

Resultado esperado:

```text
Nenhum comando externo deve ser executado.
```

## XSS

Enviar conteúdo potencialmente executável.

Resultado esperado:

```text
Conteúdo tratado como dado, não como código.
```

## Importações

Testar:

- extensão inválida;
- arquivo corrompido;
- arquivo excessivamente grande;
- campos ausentes;
- tipos incorretos;
- valores extremos;
- linhas inválidas.

## Disponibilidade

Testar:

- indisponibilidade do banco;
- indisponibilidade da API;
- excesso de requisições;
- recuperação através de backup.

---

# 49. Evidências esperadas nas próximas etapas

Possíveis evidências técnicas:

| Controle | Evidência |
|---|---|
| Autenticação | Testes de login e sessão |
| MFA | Fluxo funcional + teste |
| Autorização | Testes RBAC e cross-tenant |
| SQL Injection | Testes de entrada e queries parametrizadas |
| XSS | Testes de renderização |
| Importações | Testes com arquivos inválidos |
| Rate limiting | Testes de excesso de requisições |
| Backups | Evidência de backup e restore |
| Logging | Eventos estruturados |
| Alertas | Demonstração de evento detectado |
| Secrets | Ausência de credenciais no repositório |
| Segmentação | Configuração da infraestrutura |

---

# 50. Conclusão

A Sprint 1 identificou que os principais riscos da Fleet Force estão concentrados em três áreas:

```text
IDENTIDADE
    +
ACESSO AOS DADOS
    +
INTEGRIDADE FINANCEIRA
```

A arquitetura proposta na Sprint 2 responde a esses riscos por meio de defesa em profundidade.

A proteção não depende apenas da autenticação.

O fluxo completo considera:

```text
HTTPS
  ↓
Firewall / WAF
  ↓
Autenticação
  ↓
MFA
  ↓
Autorização
  ↓
Isolamento por tenant
  ↓
Validação
  ↓
Regras de negócio
  ↓
Banco protegido
  ↓
Auditoria
  ↓
Monitoramento
  ↓
Resposta a incidentes
```

A revisão da tríade CIA também torna explícito, para cada ativo, quem deverá possuir acesso de leitura, quem poderá modificá-lo e qual consequência operacional ocorre quando ele fica indisponível.

Dessa forma, os riscos R01–R12 levantados na Sprint 1 deixam de ser somente uma análise teórica e passam a orientar diretamente a arquitetura, os controles de segurança, o monitoramento e o plano de resposta a incidentes da Fleet Force.