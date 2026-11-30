# Fleet Force — Security Design Document

## Sprint 2 — Arquitetura de Segurança e Plano de Defesa

> **Status:** arquitetura de referência e controles propostos. Este documento não comprova implementação ou eficácia dos controles. Os parâmetros operacionais são metas iniciais, sujeitos a aprovação, testes e ajustes. A [Sprint 1](SPRINT-1.md) permanece como registro histórico da análise de riscos.

## 1. Contexto, escopo e objetivos

A **Fleet Force** é uma solução desenvolvida para o Challenge da Sem Parar Empresas que transforma despesas de frotas em diagnósticos financeiros, comparações de custos e oportunidades de economia.

O fluxo principal contempla importação de planilhas CSV/Excel, validação, consolidação de despesas, cálculo de indicadores, benchmark, diagnóstico de ineficiências, simulação de economia, recomendações e histórico de análises.

A arquitetura considera aplicação Web, API, autenticação, processamento financeiro, banco de dados, auditoria, monitoramento e recuperação. Não pressupõe acesso a APIs proprietárias da Sem Parar. A telemetria é uma extensão opcional do diagnóstico financeiro: eventuais protótipos ou simulações de ingestão não comprovam a implantação dos controles aqui descritos.

A Sprint 2 define a defesa em profundidade correspondente aos riscos da Sprint 1, visando:

- **Confidencialidade:** acesso restrito a identidades autorizadas, inclusive entre empresas.
- **Integridade:** proteção de dados, cálculos, referências e resultados contra alterações indevidas.
- **Disponibilidade:** continuidade dos serviços e recuperação dentro das metas definidas.
- **Auditabilidade:** rastreabilidade de operações, detecção de anomalias e investigação de incidentes.

## 2. Ativos, criticidade e matriz CIA

A numeração A01–A12 segue a ordem dos ativos da Sprint 1. A13 foi acrescentado nesta sprint para explicitar a dependência do diagnóstico em relação às referências financeiras.

**Legenda:** C = crítico; A = alto; M = médio. As três colunas CIA representam confidencialidade, integridade e disponibilidade. A criticidade geral é uma avaliação contextual do impacto para o negócio, não necessariamente o maior valor individual da tríade.

### 2.1 Papéis e responsabilidades de acesso

| Papel | Responsabilidade |
|---|---|
| Gestor da Frota (G) | Gerenciar e analisar dados das frotas autorizadas de sua empresa. |
| Administrador da Empresa (AE) | Administrar usuários, permissões e recursos da própria empresa. |
| Administração da Plataforma (AP) | Operar infraestrutura, deploys e suporte com privilégio restrito. |
| Segurança/Auditoria (SA) | Monitorar eventos e investigar incidentes mediante acesso controlado. |
| Serviço da Aplicação (S) | Executar operações de negócio e processamento com identidade própria e permissões mínimas. |
| Comercial | Receber exclusivamente informações comerciais autorizadas para prospecção. |

Acesso de suporte ou investigação a dados de clientes é excepcional, justificado, limitado e auditado. G e AE ficam restritos ao próprio tenant e aos recursos efetivamente autorizados.

### 2.2 Inventário integrado à tríade CIA

| ID | Ativo (tipo) | Criticidade | C | I | D | Leitura autorizada | Modificação autorizada | Impacto da indisponibilidade |
|---|---|---|:---:|:---:|:---:|---|---|---|
| A01 | Credenciais e sessões (identidade) | Crítica | C | C | A | Usuário: metadados próprios; autenticação: dados necessários; SA: eventos. Nenhuma leitura de senha em texto puro. | Usuário altera senha/MFA; S cria, renova e revoga sessões. | Usuários não conseguem entrar ou manter acesso. |
| A02 | Dados dos clientes (dados) | Crítica | C | C | A | G e AE; AP excepcionalmente. | G e AE autorizados; S. | Cadastro, consultas e análises comprometidos. |
| A03 | Dados financeiros da frota (financeiro) | Crítica | C | C | A | G e AE; AP excepcionalmente. | G e AE autorizados; S de importação e cálculo. | Novos diagnósticos e decisões financeiras comprometidos. |
| A04 | Planilhas importadas (arquivo) | Alta | A | C | M | G e AE da empresa importadora; AP em suporte autorizado. | G e AE enviam/substituem entradas; S valida e processa. | Novos períodos não podem ser importados; análises existentes podem continuar disponíveis. |
| A05 | Histórico de análises (dados) | Alta | A | C | A | G e AE; AP excepcionalmente. | S, com correções versionadas ou auditadas. | Comparação entre períodos prejudicada. |
| A06 | Relatórios e diagnósticos (documento) | Alta | A | C | M | G e AE autorizados; AP excepcionalmente. | S gera relatórios; correções exigem rastreabilidade. | Consulta e exportação indisponíveis, sem perda necessariamente dos dados de origem. |
| A07 | Aplicação Web (software) | Alta | M | A | A | Área pública e áreas autenticadas conforme permissões. | Equipe e pipeline autorizados. | Usuários não conseguem operar a interface. |
| A08 | API e Backend (software) | Crítica | A | C | C | Consumidores autorizados por endpoint e recurso; configurações restritas à equipe. | Pipeline autorizado; S dentro de suas permissões. | Autenticação, importação, cálculos e consultas podem parar. |
| A09 | Banco de dados (infraestrutura) | Crítica | C | C | C | S com credencial própria; AP sob controle administrativo. | S com permissões necessárias; AP em operações autorizadas. | Interrupção das operações dependentes de persistência. |
| A10 | Dados de telemetria (operacional) | Alta | A | A | M | G e AE da empresa correspondente, quando habilitado. | Dispositivos autenticados e S de ingestão. | Análises complementares indisponíveis; diagnóstico financeiro principal preservado. |
| A11 | Logs e auditoria (segurança) | Alta | A | C | A | SA e AP conforme função; AE apenas eventos autorizados de sua empresa. | S e infraestrutura acrescentam eventos; retenção por processo autorizado. | Detecção e investigação prejudicadas. |
| A12 | Integrações, secrets e configurações (infraestrutura) | Crítica | C | C | A | Serviços e operadores estritamente autorizados. | Pipeline ou AP autorizado, com auditoria. | Serviços podem deixar de iniciar ou integrar corretamente. |
| A13 | Referências de preços e benchmarks (financeiro) | Crítica | A | C | A | G e AE consultam referências disponibilizadas; S e curadoria acessam versões e fontes. | Curadoria financeira autorizada e S de atualização; publicação mediante aprovação. | Novos diagnósticos dependentes das referências ficam suspensos ou utilizam versão válida explicitamente identificada. |

### 2.3 Evolução em relação à Sprint 1

- **A12 — Alta → Crítica:** a Sprint 1 já incluía credenciais técnicas e classificava confidencialidade e integridade como críticas. A Sprint 2 explicita secrets, como chaves de assinatura, credenciais de banco e tokens de integração. Seu comprometimento pode permitir acesso a múltiplos componentes, falsificação de identidades ou exposição de dados. A reclassificação geral reflete esse impacto transversal; não representa uma vulnerabilidade comprovada.
- **A13 — novo ativo:** R12 já existia na Sprint 1. A formalização das referências como ativo independente identifica o objeto protegido. Sua integridade é crítica porque referências adulteradas podem produzir recomendações aparentemente válidas, mas financeiramente incorretas.
- As demais classificações e os IDs R01–R12 são preservados. R07 permanece crítico, com cobertura ampliada para conteúdo malicioso e esgotamento de recursos.

## 3. Arquitetura de segurança e fluxo de requisições

A arquitetura proposta utiliza zonas segregadas e defesa em profundidade. Os caminhos são lógicos, não uma afirmação sobre a topologia atualmente implantada.

```mermaid
flowchart TB
    USER["Gestor / Administrador"]
    DEVICE["Telemetria opcional"]
    subgraph PUBLIC["Zona pública"]
        EDGE["Firewall / WAF / Reverse Proxy"]
    end
    subgraph APP["Zona de aplicação"]
        WEB["Aplicação Web"]
        API["API / Backend"]
        ING["Ingestão autenticada"]
        AUTH["Identidade e autorização"]
        VAL["Validação de entradas e arquivos"]
        CORE["Motor financeiro"]
    end
    subgraph DATA["Zona de dados privada"]
        DB[("Banco de dados")]
        BACKUP[("Backups criptografados")]
    end
    subgraph SEC["Zona de segurança"]
        SECRET["Secrets / configurações"]
        LOG["Logs e auditoria"]
        MON["Monitoramento e alertas"]
    end
    USER -->|HTTPS| EDGE
    EDGE --> WEB
    EDGE -->|"HTTPS / API"| API
    WEB -. "Requisições do navegador via EDGE" .-> EDGE
    DEVICE -. "TLS / rota restrita" .-> EDGE
    EDGE -. "Rota de telemetria" .-> ING
    ING -. "Identidade do dispositivo e validação" .-> API
    API --> AUTH
    API --> VAL
    API --> CORE
    AUTH --> DB
    VAL --> DB
    CORE --> DB
    SECRET --> API
    SECRET -.-> ING
    DB --> BACKUP
    EDGE --> LOG
    API --> LOG
    AUTH --> LOG
    ING -.-> LOG
    DB -. "Eventos relevantes" .-> LOG
    LOG --> MON
```

### 3.1 Exposição e segmentação

| Serviço | Exposição prevista |
|---|---|
| HTTPS 443 | Pública exclusivamente no ponto de entrada autorizado. |
| HTTP 80 | Opcional, apenas redirecionamento para HTTPS. |
| API e ingestão | Acesso externo mediado pelo ponto de entrada, sem caminho direto de contorno. |
| Banco de dados | Rede privada; acesso apenas por serviços e administração autorizados. |
| Portas administrativas e monitoramento | Restritas a canais de administração autenticados. |

Firewall e WAF desempenham funções complementares: restrição de conectividade e inspeção de tráfego de aplicação. O backend mantém validação própria mesmo após a inspeção no perímetro. Ambientes, credenciais e permissões devem ser separados. A aplicação não utiliza conta administrativa global do banco.

### 3.2 Fluxo único de autorização

```mermaid
flowchart TD
    A["HTTPS / WAF / Rate limit"] --> B{"Sessão válida?"}
    B -- Não --> E1["401 Unauthorized"]
    B -- Sim --> C{"Permissão geral e MFA exigido satisfeitos?"}
    C -- Não --> E2["403 Forbidden"]
    C -- Sim --> D{"Recurso existe no tenant autorizado?"}
    D -- Não --> E3["404 Not Found"]
    D -- Sim --> F{"Permissão sobre o recurso?"}
    F -- Não --> E2
    F -- Sim --> G{"Entrada válida?"}
    G -- Não --> E4["400 / 413 / 415, conforme erro"]
    G -- Sim --> H["Regra de negócio / persistência"]
    H --> I["Resposta"]
    E1 --> J["Auditoria e monitoramento"]
    E2 --> J
    E3 --> J
    E4 --> J
    H --> J
```

O fluxo representa operações protegidas; login e recuperação de senha aplicam controles próprios. Operações sem recurso preexistente validam o tenant e as permissões de criação.

- **401:** autenticação ausente, inválida ou expirada.
- **403:** identidade autenticada sem permissão para a operação ou recurso legitimamente visível.
- **404:** recurso inexistente ou fora do escopo do tenant, com resposta externa indistinguível. A consulta é limitada ao tenant derivado do contexto autenticado.
- **400 / 413 / 415:** entrada inválida, tamanho excessivo ou formato não suportado, respectivamente; **429** indica limitação de requisições.

A autorização combina RBAC, tenant, recurso e operação. Eventos negados são auditados internamente sem revelar se um recurso de outra empresa existe. Se não for possível distinguir inexistência de tentativa cross-tenant sem consulta adicional, registrar a negativa de recurso fora do escopo, sem afirmar que houve tentativa confirmada entre empresas.

## 4. Controles de defesa

Os códigos C01–C12 identificam os grupos de controles propostos, utilizados na matriz de rastreabilidade e nos testes.

### 4.1 Identidade, sessão e autorização — C01, C02 e C03

**C01 — Autenticação e sessões**

- Contas individuais, sem contas privilegiadas compartilhadas. Senhas com pelo menos 12 caracteres, suporte a frases-senha, bloqueio de senhas comuns/comprometidas e hash Argon2id ou equivalente configurado e testado. Nunca armazenar senhas de forma reversível.
- MFA obrigatório para contas privilegiadas e autenticação reforçada em alterações de credenciais, permissões, exportações sensíveis e operações administrativas críticas.
- Sessões imprevisíveis, expiráveis, renováveis de forma controlada e revogáveis. Revogar sessões após comprometimento ou alteração de senha. Cookies, quando usados, com HttpOnly, Secure e SameSite apropriado; não expor tokens desnecessariamente ao JavaScript.
- Recuperação por token temporário, de uso único e invalidado após utilização. Registrar mudanças de credenciais e eventos de recuperação.

**C02 — Proteção contra abuso de autenticação**

- Limitar tentativas por conta e origem, aplicar espera progressiva e bloqueio temporário, evitando bloqueio permanente explorável para negar serviço a terceiros.
- Usar respostas genéricas no login e recuperação de senha, alertas de tentativas anormais e MFA. Aplicar os parâmetros da seção 6.

**C03 — Autorização e menor privilégio**

| Recurso | Gestor | Admin. Empresa | Plataforma | Segurança | Comercial |
|---|---|---|---|---|---|
| Frota e custos próprios | Ler/alterar quando autorizado | Ler/alterar | Excepcional | Não por padrão | Não |
| Importações | Criar/ler | Criar/ler | Suporte controlado | Não por padrão | Não |
| Histórico e diagnósticos | Ler | Ler | Excepcional | Não por padrão | Não |
| Usuários | Próprio perfil | Administrar a própria empresa | Operação necessária | Não por padrão | Não |
| Logs de segurança | Não | Eventos próprios permitidos | Conforme função | Ler | Não |
| Secrets | Não | Não | Restrito | Somente se indispensável | Não |
| Referências financeiras | Ler versão disponível | Ler versão disponível | Curadoria autorizada | Auditoria de alterações | Não por padrão |
| Leads autorizados | Conforme contexto | Conforme contexto | Operação necessária | Não por padrão | Apenas campos aprovados |

Publicar benchmarks requer permissão específica, não concedida automaticamente a todo administrador. Serviços, tarefas automatizadas, pipelines e integrações usam identidades separadas e privilégios mínimos. IDs enviados pelo cliente não provam autorização.

### 4.2 Proteção de dados e infraestrutura — C04, C05 e C06

**C04 — Criptografia e secrets**

- TLS nas comunicações externas e entre serviços em redes não confiáveis; TLS 1.2 como mínimo proposto, preferencialmente TLS 1.3. Redirecionar ou rejeitar HTTP.
- Criptografar banco, backups, arquivos persistentes e temporários relevantes; separar o acesso às chaves do acesso aos dados.
- Manter senhas de banco, chaves privadas, secrets JWT e tokens fora do Git, em gerenciador de secrets ou configuração protegida em tempo de execução. Separar ambientes, controlar e auditar acessos, prever rotação e nunca registrar valores secretos.

**C05 — Infraestrutura e dependências**

- Aplicar a segmentação da seção 3, limitar portas e regras de entrada e saída ao necessário e impedir acesso administrativo direto pela Internet.
- Atualizar sistema operacional, runtime e bibliotecas; verificar dependências vulneráveis, priorizar correções críticas e remover componentes desnecessários. Revisar mudanças de infraestrutura e pipeline.

**C06 — Disponibilidade e recuperação**

- Backups automatizados, criptografados, com credenciais distintas da aplicação, acesso restrito e proteção contra exclusão indevida.
- Monitorar falhas, manter cópias recuperáveis e testar restauração em ambiente isolado.
- RPO de até 24 horas e RTO de até 4 horas são metas iniciais, não resultados comprovados. RPO mede a perda de dados tolerável em tempo; RTO mede o tempo tolerável de interrupção.
- O procedimento para perda do banco está na seção 9.

### 4.3 Aplicação, APIs e dados de entrada — C07 e C08

**C07 — Segurança da aplicação e API**

| Ameaça | Controle proposto |
|---|---|
| SQL Injection | Queries parametrizadas, ORM/query builder seguro, tipos validados e allowlist para identificadores estruturais; nunca concatenar entrada em comandos SQL. |
| XSS | Escaping contextual, evitar HTML não confiável e APIs inseguras, CSP e proteções do framework. |
| CSRF | Para autenticação por cookies, validar origem e aplicar token CSRF quando necessário, além de SameSite. |
| Abuso e indisponibilidade | Rate limiting, limites de corpo, timeout, concorrência controlada e monitoramento. |
| Acesso indevido e enumeração | Aplicar C03 e o fluxo da seção 3; CORS com origens explícitas, sem tratá-lo como autorização. |
| Erros e exposição interna | Respostas padronizadas, código e identificador de correlação; sem stack traces, SQL, credenciais ou topologia interna. |
| Cabeçalhos HTTP | CSP, X-Content-Type-Options, Referrer-Policy e Permissions-Policy conforme compatibilidade. |

**C08 — Importação segura de planilhas (R07)**

```mermaid
flowchart LR
    A["Upload"] --> B["Limites e formato"]
    B --> C["Parser isolado"]
    C --> D["Schema e campos"]
    D --> E["Normalização e validação financeira"]
    E --> F["Persistência controlada"]
    F --> G["Cálculo e auditoria"]
    B -. inválido .-> X["Rejeição auditada"]
    C -. inválido .-> X
    D -. inválido .-> X
    E -. inválido .-> X
```

- Aceitar inicialmente CSV e XLSX; rejeitar executáveis, formatos não autorizados e planilhas com macros. Validar extensão, estrutura real, tipo e conteúdo; não confiar exclusivamente no MIME informado pelo cliente.
- Usar parser atualizado, sem avaliação de fórmulas, macros, conteúdo incorporado ou referências externas. Rejeitar células de fórmula no XLSX e validar campos CSV conforme o tipo esperado. Valores numéricos negativos legítimos continuam permitidos quando compatíveis com a regra de negócio.
- Mitigar **CSV/Spreadsheet Formula Injection** também nas exportações: serializar números como valores numéricos e neutralizar textos que possam ser interpretados como fórmulas, inclusive prefixos `=`, `+`, `-`, `@` e caracteres de controle relevantes. Testar abertura no software de destino; apenas colocar o campo entre aspas não garante proteção.
- Mitigar **esgotamento de recursos** por arquivos excessivos, ZIP bombs em XLSX, células gigantes ou concorrência abusiva. Limitar bytes recebidos e descompactados, linhas, colunas, campos, tempo, memória e trabalhos simultâneos. Ler incrementalmente quando viável; abortar com limpeza de temporários ao exceder limites. Executar parser com privilégios mínimos e sem acesso de rede desnecessário.
- Validar schema, campos obrigatórios, tipos, precisão monetária, unidades, intervalos, duplicidade e consistência financeira. Não interpretar dados como código nem permitir que o cliente determine o tenant da importação.
- Validar antes da publicação dos resultados; usar transação ou staging com publicação atômica para impedir diagnósticos derivados de importações parciais. Registrar importador, tenant, horário, identificador, resultado e motivo de rejeição, sem conteúdo financeiro bruto nos logs.

### 4.4 Integridade dos benchmarks — C09

O ativo A13 deve possuir fonte identificada, unidade, região/período, versão, data de vigência e responsável pela atualização.

- Restringir criação, alteração e publicação a identidades autorizadas. Exigir revisão/aprovação independente para alterações que afetam diagnósticos.
- Validar valores, consistência, origem e autenticidade conforme a fonte. Manter versões e trilha de alterações com autor, aprovador, horário e identificador de correlação.
- Vincular cada diagnóstico à versão das referências, dos dados de entrada e do cálculo utilizado, preservando a capacidade de reproduzir resultados históricos.
- Impedir publicação de referências inválidas; sinalizar indisponibilidade ou desatualização. Suspender cálculos afetados quando não houver versão confiável. Possibilitar reversão e recálculo auditáveis.

### 4.5 Telemetria opcional — C10

Se habilitada, a ingestão atravessa o ponto de entrada protegido da seção 3. Cada dispositivo ou integração possui identidade própria, credencial revogável e associação controlada a veículo e tenant. Validar schema, faixa das medições, timestamps, duplicidade, replay e frequência de envio. Segregar permissões de ingestão das permissões dos gestores. Dados de localização recebem os controles de privacidade da seção 5. Simulações não equivalem a autenticação de dispositivos reais nem a testes de segurança.

## 5. Privacidade e LGPD — C11

A Lei nº 13.709/2018 (LGPD) aplica-se a informações relacionadas a pessoas naturais identificadas ou identificáveis. Dados exclusivamente empresariais não são necessariamente pessoais, mas nomes, contatos, identificadores de motoristas, IPs e localização vinculável a indivíduos podem ser dados pessoais. Custos e diagnósticos empresariais continuam sujeitos a confidencialidade independentemente da incidência da LGPD.

### 5.1 Finalidades e bases legais candidatas

| Tratamento | Finalidade | Base legal candidata / condição |
|---|---|---|
| Cadastro e autenticação | Identificar usuários e controlar acesso | Execução de contrato nas condições do art. 7º, V; legítimo interesse quando aplicável e documentado. |
| Importação e análise financeira | Prestar o diagnóstico contratado | Base a determinar pelo controlador conforme dados e relação com titulares; evitar identificadores pessoais desnecessários. |
| Telemetria vinculada a pessoas | Análise operacional autorizada | Finalidade específica, base documentada e avaliação de necessidade e proporcionalidade antes de habilitar. |
| Logs e investigação | Segurança, auditoria e cumprimento de obrigações | Legítimo interesse devidamente avaliado ou obrigação legal/regulatória quando efetivamente aplicável. |
| Geração e compartilhamento de leads | Prospecção comercial | Consentimento específico quando escolhido ou legítimo interesse, quando cabível, após avaliação documentada de finalidade, necessidade, expectativas, impacto e salvaguardas. |

As bases são hipóteses de desenho, não determinação jurídica definitiva. Contrato entre empresas não autoriza automaticamente o tratamento de dados de qualquer empregado ou motorista. Antes da operação real, definir base legal por finalidade, fluxo, destinatário e categoria de titular. Dados pessoais sensíveis, se surgirem, exigem análise específica do art. 11; não são previstos como insumo necessário.

### 5.2 Responsabilidades e direitos

- A empresa cliente tende a ser controladora dos dados de sua frota quando determina as finalidades e meios essenciais; a Fleet Force pode atuar como operadora sob instruções documentadas. Para finalidades próprias, como prospecção decidida pela plataforma, pode assumir posição de controladora. Confirmar os papéis contratualmente por tratamento; não presumir o papel da Sem Parar.
- Designar responsável de privacidade e canal para titulares; o controlador define a resposta e o operador presta assistência. Atender, conforme aplicável, confirmação, acesso, correção, eliminação, oposição, revogação de consentimento e demais direitos do art. 18.
- Manter registro dos tratamentos, avisos de privacidade, contratos com operadores/suboperadores, política de retenção e descarte e avaliação de impacto quando necessária. Usar dados sintéticos ou efetivamente anonimizados nas demonstrações acadêmicas sempre que possível.
- Restringir coleta ao necessário, proteger dados em trânsito e repouso, excluir ou anonimizar quando cessar a necessidade, ressalvadas hipóteses legais de conservação. Backups seguem prazo próprio; restaurações não devem reintroduzir dados cuja exclusão já era exigível.
- Leads não são consequência automática do diagnóstico. Compartilhar apenas campos aprovados e necessários, com destinatário, finalidade e base legal registrados, transparência e mecanismo de oposição/descadastro quando aplicável. Não compartilhar planilhas, custos brutos, histórico, localização ou credenciais para prospecção por padrão. Se a base escolhida for consentimento, registrar concessão e revogação sem condicionar o diagnóstico a consentimento desnecessário.
- Incidentes com dados pessoais seguem a seção 9.

## 6. Parâmetros operacionais iniciais

Os valores abaixo são **propostas de configuração**, não limites implantados ou validados. Foram escolhidos para estabelecer critérios verificáveis e deverão ser ajustados mediante testes, capacidade da infraestrutura, requisitos contratuais e análise de privacidade.

| Área | Parâmetro proposto |
|---|---|
| Senhas | Mínimo de 12 caracteres. |
| Login | Após 5 falhas por conta em 15 min, bloqueio temporário de 15 min; espera progressiva e limite adicional de 30 tentativas por IP em 15 min, considerando redes compartilhadas. |
| Sessão | Inatividade de 30 min; duração absoluta de 8 h; revogação imediata em comprometimento. |
| Recuperação de senha | Token de uso único com validade de 15 min. |
| API | 120 requisições/min por usuário autenticado; limites por origem, rota e tenant, com exceções documentadas para integrações. |
| Upload | 10 MiB por arquivo; corpo da requisição limitado a 11 MiB para comportar overhead multipart controlado; CSV e XLSX. Exceder limites retorna 413. |
| Planilha | Até 50.000 linhas de dados, 100 colunas, 16 KiB por campo textual e 100 MiB de conteúdo descompactado por XLSX. |
| Processamento | Timeout de 60 s e orçamento de memória de 256 MiB por importação; até 2 trabalhos ativos por tenant e limite global conforme capacidade testada. |
| Arquivos originais e temporários | Excluir temporários ao finalizar/falhar; originais retidos por até 30 dias quando necessários para reprocessamento, salvo obrigação ou necessidade aprovada. |
| Dados de negócio | Durante a relação contratual e período posterior justificado; proposta de descarte em até 90 dias após encerramento, respeitando retenções legais e contratuais. |
| Logs | Operacionais: 30 dias; segurança/auditoria: 180 dias, com extensão justificada quando exigida. Registros de acesso sujeitos ao Marco Civil, quando aplicável, por pelo menos 6 meses calendários. |
| Backups | Diários; retenção inicial de 30 dias; restauração testada mensalmente. |
| RPO / RTO | Até 24 h / até 4 h, respectivamente. |
| Vulnerabilidades críticas | Triagem em 24 h e correção ou mitigação prioritária em até 72 h, quando viável; exceção documentada. |

Limites de upload devem ser aplicados no perímetro e na aplicação, inclusive sem Content-Length. A retenção de registros de incidentes de dados pessoais é distinta da retenção de logs operacionais (seção 9).

## 7. Logging, auditoria e monitoramento — C12

Eventos devem ser estruturados, protegidos contra alteração indevida, enviados a armazenamento com acesso restrito e correlacionados entre componentes. Relógios devem usar referência de tempo consistente. Falhas na coleta geram alerta; alterações sensíveis precisam de trilha confiável, inclusive por registro transacional ou mecanismo equivalente.

| Categoria | Eventos previstos |
|---|---|
| Identidade | LOGIN_SUCCESS, LOGIN_FAILED, MFA_SUCCESS, MFA_FAILED, USER_BLOCKED, SESSION_REVOKED, PASSWORD_CHANGED, PASSWORD_RESET_REQUESTED, PASSWORD_RESET_COMPLETED |
| Autorização | ACCESS_DENIED, ROLE_CHANGED, PERMISSION_CHANGED, ADMIN_ACCESS, CROSS_TENANT_ACCESS_BLOCKED |
| Dados | IMPORT_STARTED, IMPORT_COMPLETED, IMPORT_REJECTED, DATA_UPDATED, DATA_DELETED, DATA_EXPORTED, REPORT_GENERATED |
| Segurança | RATE_LIMIT_TRIGGERED, INVALID_TOKEN, SUSPICIOUS_REQUEST, VALIDATION_FAILED, SECURITY_CONFIGURATION_CHANGED |
| Integridade e continuidade | BENCHMARK_UPDATED, BENCHMARK_APPROVED, BENCHMARK_ROLLED_BACK, BACKUP_FAILED, RESTORE_COMPLETED, RESTORE_FAILED |
| Privacidade | LEAD_SHARED, PRIVACY_REQUEST_RECEIVED, PRIVACY_REQUEST_COMPLETED, DATA_RETENTION_EXECUTED |

Estrutura mínima, quando aplicável: timestamp UTC, evento, userId ou serviceId, tenantId, recurso, ação, IP quando necessário, correlationId, resultado e motivo interno. Não registrar senhas, tokens completos, cookies, secrets, documentos completos ou conteúdo financeiro bruto. Restringir acesso a IPs e identificadores pessoais, aplicar retenção e proteger a integridade dos registros.

### 7.1 Alertas e acionamento

| Condição inicial proposta | Destinatário |
|---|---|
| Bloqueio de conta ou 20 falhas de login em 5 min | Segurança / responsável técnico |
| Tentativa confirmada de acesso cross-tenant, mudança de privilégio administrativo ou secret/configuração inesperada | Segurança e Administração da Plataforma |
| Exportação de mais de 10 relatórios por usuário em 5 min ou volume anormal de dados | Segurança e responsável pela empresa, se necessário |
| Taxa de 5xx superior a 5% por 5 min com ao menos 20 requisições; falhas persistentes de health check; rate limits recorrentes | Backend / Infraestrutura |
| Falha de backup ou restauração | Infraestrutura e responsável técnico |
| Alteração/publicação não autorizada de benchmark ou anomalia financeira | Segurança e curadoria financeira |

Condições iniciais devem ser calibradas para reduzir falsos positivos. Alertas confirmados seguem o plano de incidentes.

## 8. Rastreabilidade dos riscos e estratégia de validação

A severidade histórica da Sprint 1 é preservada. A tabela integra riscos, ativos, controles e critérios de aceite, evitando repetir matrizes de defesa e evidências. R10 é condicional à adoção da telemetria.

| Risco da Sprint 1 | Severidade | Ativos principais | Controles | Teste / evidência esperada |
|---|---|---|---|---|
| R01 — Roubo de credenciais | Crítica | A01, A12 | C01, C04, C12 | MFA, sessão expirada/revogada, alteração de senha, recuperação de uso único e logs sem credenciais. |
| R02 — Força bruta | Alta | A01, A08 | C01, C02, C12 | Simular falhas acima dos limites; observar espera, bloqueio temporário, alerta e recuperação. |
| R03 — SQL Injection | Alta | A03, A08, A09 | C03, C07 | Testar entradas manipuladas; nenhuma execução de comando não previsto; revisar parametrização e permissões do banco. |
| R04 — XSS | Alta | A07, A08 | C07 | Testar conteúdo não confiável; verificar escaping, ausência de execução e cabeçalhos. |
| R05 — Acesso indevido à API | Crítica | A01, A08, A12 | C01, C03, C07, C12 | Testar 401, 403, 404, RBAC, MFA, revogação, CSRF quando aplicável e auditoria. |
| R06 — Vazamento entre clientes | Alta | A02, A03, A05, A06, A10 | C03, C07, C11, C12 | Tenant A acessa recursos próprios permitidos; leitura, alteração, listagem e exportação de B negadas; 404 indistinguível de inexistência. |
| R07 — Manipulação de planilhas | Crítica | A03, A04, A08, A09 | C06, C07, C08, C12 | Arquivos inválidos, corrompidos, fórmulas, conteúdo malicioso, expansão excessiva, limites de memória/tempo, campos ausentes, extremos e ausência de publicação parcial. Testar exportação segura. |
| R08 — Interceptação de informações | Alta | A01, A02, A03, A10, A12 | C01, C04, C10 | Inspecionar configuração TLS, rejeição/redirecionamento HTTP e atributos de sessão. |
| R09 — Indisponibilidade da API | Alta | A07, A08, A09 | C05, C06, C07, C08, C12 | Testar excesso de requisições, concorrência de uploads, queda da API/banco, alertas e recuperação. |
| R10 — Falsificação de telemetria | Média | A10, A08, A12 | C03, C04, C05, C10, C11, C12 | Quando habilitada: negar origem inválida, mensagens repetidas e tenant incorreto; comprovar ausência de bypass do perímetro. |
| R11 — Comprometimento do banco | Alta | A09, A02, A03, A12 | C03, C04, C05, C06, C12 | Evidência de rede privada, credenciais mínimas, criptografia, varredura de secrets, backup e restauração dentro das metas. |
| R12 — Manipulação de referências financeiras | Alta | A13, A03, A05, A06 | C03, C09, C12 | Negar alteração sem permissão, validar origem/versão/aprovação, reproduzir diagnóstico histórico e testar rollback/recálculo. |

Validações transversais:

- **Privacidade (C11):** verificar inventário de tratamentos, isolamento de leads, autorização de compartilhamento, atendimento de direitos e retenção/descarte. Testes técnicos não comprovam conformidade jurídica integral.
- **Monitoramento (C12):** simular alertas e verificar correlação, controle de acesso, retenção e proteção contra adulteração de logs.
- **Infraestrutura (C05):** revisar configuração implantada, portas, dependências e regras de rede; demonstrar que API e banco não permitem caminhos indevidos.

Cada evidência deve registrar risco/controle, ambiente, versão ou commit, data, cenário, resultado esperado, resultado observado e responsável. Estados possíveis: **proposto, implementado, validado ou reprovado**. Nesta documentação, os controles permanecem propostos; não foram executados testes de segurança para comprovar sua eficácia.

## 9. Plano de resposta a incidentes

### 9.1 Responsáveis e severidade

Os papéis são responsabilidades operacionais propostas, não cargos formalizados. Antes da operação real, atribuir responsáveis nominais, substitutos, contatos e disponibilidade.

| Papel | Responsabilidade |
|---|---|
| Coordenador de incidentes | Classificar severidade, coordenar ações, aprovar recuperação e registrar decisões. |
| Segurança/Auditoria | Triagem, investigação, preservação de evidências e análise de causa. |
| Backend/Aplicação | Contenção na API, correções, testes e validação de regras de negócio. |
| Infraestrutura/Banco | Isolamento, disponibilidade, backups, restauração e rotação de credenciais técnicas. |
| Privacidade / controlador | Avaliar impacto sobre titulares e obrigações de comunicação; conduzir notificações cabíveis. |
| Responsável financeiro / comercial | Validar referências, resultados e comunicação de negócio, sem acesso desnecessário aos dados do incidente. |

| Severidade | Exemplo | Triagem desde a detecção | Acionamento do responsável | Meta de início da contenção |
|---|---|---|---|---|
| Crítica (P1) | Vazamento confirmado, perda do banco, credencial privilegiada comprometida, adulteração financeira sistêmica | 15 min | 30 min | 1 h |
| Alta (P2) | Conta individual comprometida, degradação importante ou tentativa relevante de exploração | 1 h | 2 h | 4 h |
| Média (P3) | Tentativa bloqueada sem evidência de impacto, falha localizada | 4 h úteis | 1 dia útil | 2 dias úteis |
| Baixa (P4) | Anomalia informativa sem impacto aparente | 1 dia útil | 2 dias úteis | Conforme backlog priorizado |

Prazos são metas propostas e pressupõem cobertura operacional compatível; P1/P2 exigem definir plantão antes da operação real. Contenção significa iniciar ação efetiva, não garantir solução completa. Reclassificar imediatamente quando houver indício de impacto maior. O RTO de 4 h permanece aplicável à recuperação de serviço.

### 9.2 Processo comum

| Etapa | Ação | Responsável / prazo |
|---|---|---|
| Detecção | Abrir registro com ID, horário, origem, sistemas e responsável. | Segurança ou responsável que recebeu o alerta; conforme triagem. |
| Análise | Determinar ativos, usuários/tenants, dados expostos, período, impacto, severidade e evidências. Preservar registros com acesso controlado, integridade e cadeia de custódia. | Segurança + equipe técnica; conforme acionamento. |
| Contenção | Bloquear origem, conta, sessão, integração ou endpoint; isolar componentes; restringir privilégios e evitar novas perdas. | Equipe técnica sob coordenação; conforme meta da severidade. |
| Erradicação | Corrigir código/configuração, dependência ou credencial; revisar componentes semelhantes e eliminar causa. | Backend/Infraestrutura; após contenção, conforme impacto. |
| Recuperação | Restaurar dados se necessário, executar testes, validar integridade, reativar gradualmente e intensificar monitoramento. | Equipe técnica + coordenador; observar RPO/RTO. |
| Lições aprendidas | Registrar causa raiz, impacto, eficácia dos controles, ações corretivas, responsáveis e datas; atualizar riscos, alertas, testes e procedimentos. | Coordenador + envolvidos; até 5 dias úteis após estabilização (meta). |

### 9.3 Cenários de resposta

Os procedimentos complementam o processo comum e não dispensam preservação de evidências.

| Cenário / riscos | Detecção | Contenção e erradicação | Recuperação e validação | Comunicação |
|---|---|---|---|---|
| Credenciais comprometidas — R01, R02, R05 | Login incomum, alteração inesperada, denúncia, falhas repetidas. | Bloquear conta, revogar sessões/tokens, restringir alterações privilegiadas, redefinir senha, revisar MFA e rotacionar secrets afetados. | Confirmar identidade, revisar operações e outras contas afetadas; reabilitar com monitoramento. | Segurança, Backend, usuário/admin. afetado; privacidade se houver dados pessoais envolvidos. |
| Vazamento entre clientes — R05, R06, R11 | Denúncia, evento cross-tenant, auditoria ou teste. | Suspender operação/endpoint, delimitar tenants e corrigir filtros, consultas e permissões. Revisar endpoints similares. | Testes cross-tenant, 404 consistente, reativação gradual e monitoramento. | Coordenador, Segurança, Backend, privacidade/controlador e empresas afetadas conforme avaliação. |
| Ataque à aplicação/API — R03, R04, R09, R11 | Erros anormais, WAF, rate limit, validações, consultas ou indisponibilidade. | Regras temporárias, limites ou isolamento; corrigir código, configuração ou dependência. | Publicar versão corrigida, testar segurança, validar integridade e restaurar se necessário. | Segurança, Backend e Infraestrutura; empresas afetadas em caso de impacto. |
| Manipulação financeira/planilhas — R07, R12 | Divergências, valores anômalos, fórmulas rejeitadas, alterações de fontes ou versões. | Suspender importação/referência/diagnóstico afetado, preservar entradas e versões, impedir propagação, corrigir validação e restaurar fonte confiável. | Recalcular, regenerar relatórios, identificar versões e destinatários afetados e validar resultados. | Segurança, Backend, curadoria financeira e gestores afetados quando necessário. |
| Perda, corrupção ou indisponibilidade grave do banco — R09, R11 | Health checks, falhas de conexão, erros de integridade ou armazenamento. | Suspender escritas, isolar instância, preservar snapshot/logs quando viável, investigar causa e revogar credenciais comprometidas. | Executar procedimento 9.4; reabrir acesso somente após validação. | Coordenador, Infraestrutura, Backend, Segurança e administradores das empresas afetadas; privacidade se aplicável. |
| Falsificação de telemetria — R10 (quando habilitada) | Origem anômala, replay, medições inconsistentes. | Revogar credencial do dispositivo, suspender ingestão afetada, corrigir associação e validações. | Revalidar identidade e medições; excluir ou marcar dados inválidos com auditoria. | Segurança, Backend e gestores afetados; privacidade se aplicável. |

### 9.4 Procedimento específico: recuperação do banco

1. Declarar P1, medir o RTO a partir da interrupção do serviço e acionar Infraestrutura, Backend e Segurança. Identificar último estado consistente e preservar evidências.
2. Suspender escritas e importações para evitar corrupção adicional; informar indisponibilidade aos usuários afetados.
3. Selecionar backup íntegro anterior à falha ou recuperação pontual, se disponível. Registrar timestamp e calcular perda potencial em relação ao RPO.
4. Restaurar em instância isolada com configuração segura; investigar a causa e evitar restaurar vulnerabilidade ou credencial comprometida.
5. Validar schema, integridade referencial, totais financeiros, associação a tenants, versões de benchmarks e consistência dos relatórios; reaplicar exclusões obrigatórias quando necessário.
6. Reprocessar entradas recuperáveis de maneira idempotente, identificar lacunas que exigem reconciliação e testar operações de leitura e escrita.
7. Obter aprovação do coordenador e responsável técnico; redirecionar tráfego e liberar escritas gradualmente, monitorando erros e integridade.
8. Registrar RPO e RTO observados, perdas confirmadas e medidas corretivas. Se metas não forem atingidas, comunicar impacto e revisar estratégia de backup.

### 9.5 Comunicação e proteção de dados pessoais

Incidentes P1 acionam imediatamente o coordenador e, havendo possível impacto sobre dados pessoais, o responsável de privacidade. Meta interna: primeira atualização às partes operacionais e empresas afetadas, quando cabível, em até 2 horas após classificação P1; atualizações a cada 2 horas durante a fase crítica. A comunicação deve preservar confidencialidade e informar impacto conhecido, contenção e próximo ponto de atualização.

Quando atuar como operadora, a Fleet Force informa o controlador sem demora injustificada e fornece elementos para investigação e comunicação legal. O controlador avalia risco ou dano relevante aos titulares. Nos casos de comunicação obrigatória, a regra geral da Resolução CD/ANPD nº 15/2024 estabelece até **3 dias úteis** para comunicar ANPD e titulares, contados do conhecimento de que o incidente afetou dados pessoais, ressalvadas regras específicas aplicáveis.

Registrar natureza do incidente, dados e titulares afetados, medidas de segurança, riscos, mitigação e justificativas das decisões de comunicação. O controlador conserva registro dos incidentes de segurança com dados pessoais, inclusive os não comunicados, por pelo menos cinco anos a partir do registro. Isso não implica conservar todos os logs por cinco anos; preservar evidências necessárias com acesso e retenção específicos.

## 10. Conclusão e referências

A Sprint 2 transforma os riscos R01–R12 da Sprint 1 em arquitetura de defesa, controles identificáveis, critérios de teste e procedimentos de resposta. A matriz CIA integra classificação, permissões e impacto operacional; A12 tem sua criticidade justificada e A13 formaliza a proteção das referências financeiras.

As próximas etapas devem implementar e validar controles, aprovar parâmetros propostos, formalizar responsáveis e confirmar a aplicabilidade das bases legais e prazos de retenção. Nenhuma certificação, conformidade integral ou eficácia operacional é reivindicada por este documento.

**Referências:**

- [Fleet Force — Sprint 1: Análise de Riscos e Modelagem de Ameaças](SPRINT-1.md).
- [Lei nº 13.709/2018 — Lei Geral de Proteção de Dados Pessoais](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm), especialmente arts. 6, 7, 10, 11, 15–18, 37, 39 e 46–48.
- [ANPD — Comunicação de Incidente de Segurança](https://www.gov.br/anpd/pt-br/canais_atendimento/agente-de-tratamento/comunicado-de-incidente-de-seguranca-cis).
- [Resolução CD/ANPD nº 15/2024](https://bibliotecadigital.mj.gov.br/handle/1/12879).
- [Lei nº 12.965/2014 — Marco Civil da Internet](https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2014/lei/l12965.htm), art. 15, quando aplicável.
- [OWASP — CSV Injection](https://owasp.org/www-community/attacks/CSV_Injection).
- [OWASP — File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html).
