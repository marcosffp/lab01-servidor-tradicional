## Questão 01

A arquitetura monolítica com Node.js e SQLite apresenta limitações estruturais para suportar 1000 usuários simultâneos: o SQLite, por utilizar bloqueio em nível de arquivo, permite apenas uma escrita por vez, gerando filas de requisições e timeouts em cascata; o processo único do Node.js torna-se gargalo por não aproveitar múltiplos núcleos da CPU; e a ausência de balanceamento de carga cria um ponto único de falha, onde a latência tende a crescer de forma não controlada, com risco real de colapso do serviço, em produção nessa escala, a migração para PostgreSQL com pool de conexões, uso de cache Redis e, em estágios mais avançados, uma arquitetura de microsserviços com escalabilidade horizontal.

## Questão 02

Os pontos de falha foram: o SQLite centralizado em um arquivo local, o processo único Node.js e a ausência de balanceamento de carga criam uma cadeia de pontos críticos onde qualquer interrupção isolada, seja no banco de dados, no processo ou no servidor, pode derrubar todo o sistema. Além disso, há falta de reconexão automática, logs voláteis e JWT sem mecanismo de revogação, o que torna a recuperação lenta e o diagnóstico pós-falha praticamente impossível sem o uso de soluções como réplica do PostgreSQL e persistência de logs.

## Questão 03

Os gargalos se concentra em sem pool de conexões e índices declarados, o SQLite realiza varreduras completas da tabela e serializa todas as escritas em uma fila única, a falta de cache em qualquer camada faz com que o backend reprocesse cada requisição do zero, incluindo agregações pesadas como estatísticas recalculadas a cada chamada, e decisões como SELECT* irrestrito, double query no UPDATE, bcrypt com 12 rounds e logging síncrono acumulam latência em cada etapa do fluxo. Devido à escalabilidade apenas vertical e à falta de balanceamento de carga, qualquer pico de demanda esgota rapidamente os recursos da máquina.

## Questão 04

O processo de atualização em produção, a falta de graceful shutdown interrompe requisições ativas a cada reinicialização, a ausência de migrations exige alterações manuais no banco de dados sem histórico ou possibilidade de reversão, e o banco SQLite em arquivo local depende inteiramente de intervenção humana para backup e reversão. Embora a implantação seja tecnicamente simples por envolver um único artefato, a falta de versionamento de API, redundância e automação transforma cada atualização em uma janela de inatividade com alto risco de perda de dados e efeitos colaterais imprevisíveis.

## Questão 05

A arquitetura atual, criada com foco em um único servidor, apresenta impedimentos técnicos para suportar múltiplas regiões: o SQLite em arquivo local impede a replicação de dados entre regiões, o JWT sem contexto geográfico torna tokens inválidos cross-region, e o rate limit em memória local pode ser burlado por usuários trocando de região. Para evoluir para um modelo distribuído, seria necessário substituir o SQLite pelo PostgreSQL com réplicas regionais, adicionar geo-routing com balanceamento de carga global, implementar CDN para assets estáticos e adotar Redis para rate limit distribuído.

