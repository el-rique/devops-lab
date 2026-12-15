# Roadmap técnico

Este documento organiza a sequência de estudos e implementações do
`devops-lab`. É um plano, não uma coleção de configurações funcionais: nenhum
pipeline, aplicação ou recurso de cloud deste roadmap foi implementado ainda.

## Avaliação da estrutura atual

A árvore existente já separa as tecnologias nos locais adequados: estudos de
Git/GitHub, automações de CI/CD, containers, Kubernetes, Terraform e scripts.
Não é necessário criar novos diretórios de nível superior. Os diretórios
atuais são suficientes para começar; quando houver uma implementação real,
deve-se criar uma subpasta por experimento ou projeto dentro do diretório
correspondente, evitando misturar configurações de tecnologias diferentes.

`git-github/` trata de versionamento, colaboração, administração e segurança do
repositório. `github-actions/` é exclusivo para workflows e automações com
GitHub Actions. Os arquivos de workflow ativos deste próprio repositório
ficarão em `.github/workflows/`.

## Organização proposta para implementações

As estruturas abaixo são sugestões para uso futuro; os diretórios e arquivos
internos ainda não foram criados.

| Área | Organização futura |
| --- | --- |
| Git e GitHub | Agrupar anotações ou exercícios em `git-github/` conforme os temas já definidos: `git-basics/`, `branching-strategies/`, `collaboration/`, `repository-management/`, `security/` e `docs/`. |
| GitHub Actions | Documentação e exemplos em `github-actions/docs/` e `github-actions/examples/<experimento>/`; manter os workflows ativos do repositório em `.github/workflows/`. |
| Jenkins | Um diretório por pipeline em `jenkins/pipelines/<experimento>/`, com `Jenkinsfile` apenas quando implementado, documentação em `jenkins/docs/` ou junto ao experimento. |
| GitLab CI/CD | Um diretório por experimento em `gitlab-ci/pipelines/<experimento>/`; incluir `.gitlab-ci.yml` somente quando houver pipeline real. |
| Docker | Um diretório por exemplo em `docker/examples/<experimento>/`, reunindo Dockerfile, Compose, código e instruções quando necessários. |
| Kubernetes | Organizar manifests por aplicação em `kubernetes/deployments/` e `kubernetes/services/`; manter explicações em `kubernetes/docs/`. |
| Terraform e AWS | Agrupar módulos reutilizáveis em `terraform/modules/` e configurações por ambiente em `terraform/environments/`; AWS será um ambiente planejado, não um diretório/configuração criado agora. |
| Bash | Scripts identificáveis por tarefa em `scripts/bash/`, acompanhados de uso, pré-requisitos e comportamento seguro. |
| PowerShell | Scripts identificáveis por tarefa em `scripts/powershell/`, com parâmetros, pré-requisitos e resultado esperado documentados. |

### Conteúdo de cada implementação

Quando um experimento for iniciado, sua pasta deverá conter apenas os arquivos
necessários àquele escopo, por exemplo:

```text
<experimento>/
├── README.md
├── src/                 # quando houver código-fonte
├── config/              # quando houver configuração implementada
├── scripts/             # quando houver automação auxiliar
└── tests/               # quando aplicável
```

Esse é um modelo conceitual, não uma estrutura que deva ser criada vazia para
cada tecnologia. O README de cada implementação deverá explicar:

- objetivo e escopo;
- pré-requisitos e versões utilizadas;
- função dos arquivos de código e configuração;
- passos para executar e validar;
- resultado esperado e limitações conhecidas;
- tratamento de secrets, permissões e dados sensíveis;
- custos, limpeza e remoção segura de recursos, quando aplicável.

## Sequência de estudos

### Etapa 0 — Preparação e segurança

**Nível:** iniciante.

- Manter as implementações pequenas, isoladas e documentadas.
- Definir como registrar pré-requisitos, comandos de validação e resultados.
- Não guardar tokens, chaves privadas, arquivos `.env` ou state sensível no Git.
- Usar privilégios mínimos e ambientes locais para os primeiros experimentos.
- Para AWS, estudar custos, permissões e plano de limpeza antes de qualquer
  provisionamento; esta etapa não cria recursos.

**Resultado esperado:** cada implementação futura terá escopo, procedimento
reproduzível e considerações de segurança explícitos.

### Etapa 1 — Git, GitHub e automação básica

**Nível:** iniciante.

- **Git:** commits, branches, merge, rebase, stash, tags e resolução de
  conflitos em `git-github/git-basics/`.
- **Fluxo de trabalho:** Git Flow, GitHub Flow e Trunk-Based Development em
  `git-github/branching-strategies/`.
- **Colaboração:** Pull Requests, Code Review, Issues, GitHub Projects e
  convenções de contribuição em `git-github/collaboration/`.
- **Repositórios e segurança:** permissões, proteção de branches, templates,
  SSH, tokens, Secrets e Dependabot em `git-github/`.
- **Bash:** scripts introdutórios de verificação de serviços e arquivos em
  `scripts/bash/`.
- **PowerShell:** consultas de processos, serviços e arquivos em
  `scripts/powershell/`.

**Resultado esperado:** uso seguro do controle de versão e automações pequenas,
com instruções e validação documentadas.

### Etapa 2 — Docker e primeiro ciclo de CI

**Nível:** iniciante a intermediário.

- Aprender Dockerfile, imagens, containers, volumes, networks e Docker Compose.
- Evoluir para multi-stage builds, healthchecks, otimização e segurança de
  imagens.
- Construir uma API pequena com código e testes documentados.
- Containerizar a API e validar sua execução local; usar Compose quando
  necessário para dependências locais.
- Adicionar CI com GitHub Actions para executar testes e build.
- Evoluir depois para publicação de imagem e deploy automatizado, protegendo
  credenciais e permissões.

**Projeto integrador 1:** API containerizada com CI/CD usando GitHub Actions e
Docker. A implementação só começa nesta etapa; nenhum pipeline ou código da API
é criado pelo roadmap.

### Etapa 3 — Ecossistemas de CI/CD

**Nível:** intermediário.

- **GitHub Actions:** workflows, eventos e gatilhos, jobs, steps, runners,
  variáveis, Secrets, permissões, artifacts, cache, CI, testes, build,
  publicação de imagens Docker e deploy automatizado.
- **Jenkins:** configuração inicial em ambiente de estudo, Jenkinsfile,
  Declarative Pipeline, agents e nodes, integração com GitHub e Docker, e
  pipelines de CI/CD.
- **GitLab CI/CD:** `.gitlab-ci.yml`, stages, jobs, runners, variables,
  Secrets, artifacts, cache e pipelines de CI/CD.
- Reproduzir etapas equivalentes de validação nos três sistemas e documentar
  diferenças de configuração e operação.

**Projeto integrador 4 (parte inicial):** comparar pipelines equivalentes em
GitHub Actions, Jenkins e GitLab CI/CD. Cada sistema será configurado e validado
separadamente; não se presume que um pipeline invoque os outros.

### Etapa 4 — Kubernetes

**Nível:** intermediário.

- Estudar Pods, Deployments e Services usando a aplicação containerizada.
- Adicionar Namespaces, ConfigMaps e Secrets sem versionar valores sensíveis.
- Evoluir para Ingress, probes, resource requests/limits e autoscaling.
- Estudar Helm depois de compreender os manifests básicos.
- Documentar pré-requisitos do cluster, comandos de validação e como remover
  recursos de laboratório.

**Projeto integrador 2:** implantar a aplicação em Kubernetes. Começar com um
ambiente local de estudo; qualquer cluster externo exigirá planejamento
específico.

### Etapa 5 — Terraform e AWS

**Nível:** intermediário a avançado.

- Aprender providers, resources, data sources, variables e outputs.
- Separar módulos reutilizáveis de environments.
- Entender state local, riscos de concorrência e state remoto antes de
  configurá-lo.
- Estudar provisionamento AWS, permissões mínimas, custos e validação de
  mudanças.
- Planejar apply e destruição somente para recursos de laboratório aprovados,
  documentando custos e limpeza. Não executar provisionamento durante a etapa
  de planejamento.

**Projeto integrador 3:** provisionar infraestrutura AWS com Terraform depois
de validar o desenho, as permissões, o state e o orçamento.

### Etapa 6 — Integração e portfólio

**Nível:** avançado.

- Conectar a aplicação, imagens Docker, pipelines e deployment Kubernetes.
- Comparar em GitHub Actions, Jenkins e GitLab CI/CD as mesmas etapas de
  teste, build e publicação.
- Adicionar deploy automatizado somente após validar controles de acesso,
  aprovação e estratégia de rollback.
- Consolidar diagramas, decisões técnicas, resultados e limitações na
  documentação.

**Projeto integrador 4 (conclusão):** apresentar uma comparação reproduzível
dos três sistemas de CI/CD, com responsabilidades e configurações claramente
separadas.

## Trilhas por tecnologia

| Tecnologia | Evolução planejada |
| --- | --- |
| Git e GitHub | Fundamentos → estratégias de branching → Pull Requests, Code Review, Issues e Projects → administração, proteção de branches e segurança. |
| GitHub Actions | Workflows e gatilhos → jobs, steps e runners → variáveis, Secrets, artifacts e cache → CI, build, testes → imagem Docker e deploy. |
| Jenkins | Configuração de estudo → Jenkinsfile e Declarative Pipeline → agents/nodes → GitHub e Docker → CI/CD. |
| GitLab CI/CD | `.gitlab-ci.yml` → stages/jobs/runners → variables, Secrets, artifacts e cache → pipelines de CI/CD. |
| Docker | Dockerfile, imagens e containers → volumes, networks e Compose → multi-stage e healthchecks → otimização e segurança. |
| Kubernetes | Pods, Deployments e Services → ConfigMaps, Secrets e Namespaces → Ingress, probes e recursos → autoscaling e Helm. |
| Terraform e AWS | Providers, resources, data sources, variables e outputs → módulos e state → backend remoto e environments → provisionamento AWS controlado. |
| Bash | Backups → monitoramento e verificação de serviços → limpeza segura de arquivos → automação de deploy. |
| PowerShell | Processos e serviços Windows → tarefas e arquivos → monitoramento → automação operacional. |

## Critérios para avançar

Uma etapa será considerada concluída quando houver uma implementação real,
instruções que possam ser seguidas, resultado validado e documentação de
segurança. O roadmap não substitui testes: comandos, versões, resultados e
limitações deverão ser registrados no README específico de cada implementação.
