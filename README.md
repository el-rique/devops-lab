# devops-lab

Laboratório prático de estudos e portfólio profissional em DevOps. O objetivo é
reunir implementações verificáveis, experimentos reproduzíveis e projetos
integradores, acompanhados de documentação técnica em português.

> **Status:** este repositório está na etapa de planejamento. Pipelines,
> configurações executáveis e projetos serão implementados gradualmente; a
> estrutura atual não representa exemplos funcionais.

## Tecnologias e foco

- **Git e GitHub:** versionamento, branching, colaboração, gestão de
  repositórios e segurança.
- **CI/CD:** GitHub Actions, Jenkins e GitLab CI/CD.
- **Containers:** Docker e Docker Compose.
- **Orquestração:** Kubernetes.
- **Infraestrutura como código e cloud:** Terraform e AWS.
- **Automação:** Bash e PowerShell.

## Organização

| Diretório | Finalidade |
| --- | --- |
| `.github/workflows/` | Workflows ativos deste repositório, quando forem implementados |
| `git-github/` | Fundamentos de Git, branching, colaboração, repositórios e segurança |
| `github-actions/` | Estudos, exemplos e documentação de workflows e automações com GitHub Actions |
| `jenkins/` | Pipelines e documentação de Jenkins |
| `gitlab-ci/` | Pipelines e documentação de GitLab CI/CD |
| `docker/` | Exemplos e documentação de Docker e Docker Compose |
| `kubernetes/` | Deployments, services e documentação de Kubernetes |
| `terraform/` | Módulos reutilizáveis e ambientes, incluindo estudos de AWS |
| `scripts/bash/` | Automações e utilitários em Bash |
| `scripts/powershell/` | Automações e utilitários em PowerShell |
| `docs/` | Roadmap e documentação geral do laboratório |

Os diretórios existentes são suficientes para começar. À medida que cada
experimento for implementado, ele poderá ganhar uma subpasta própria com código,
configurações, scripts auxiliares e um README específico. Essa organização não
duplica o conteúdo de GitHub Actions em `git-github/`: os estudos de Actions
ficam em `github-actions/` e os workflows ativos do repositório em
`.github/workflows/`.

## Projetos integradores planejados

1. API containerizada com Docker e CI automatizado usando GitHub Actions.
2. Aplicação implantada em Kubernetes, evoluindo a partir do serviço
   containerizado.
3. Provisionamento de infraestrutura AWS com Terraform, após estudar state,
   ambientes e controles de custo.
4. Implementações equivalentes de CI/CD com GitHub Actions, Jenkins e GitLab
   CI/CD para comparar os três ecossistemas.

Estes projetos ainda não foram implementados. A sequência, as etapas e os
critérios de evolução estão em [`docs/ROADMAP.md`](docs/ROADMAP.md).

## Padrão de documentação

Cada implementação terá documentação em português, mantendo termos técnicos em
inglês quando apropriado. O README específico deverá registrar objetivo,
pré-requisitos, arquivos de configuração e código, instruções de execução,
explicação técnica, resultado esperado e práticas de segurança. Projetos que
criarem recursos também deverão documentar custos e limpeza segura.

Credenciais e tokens não devem ser incluídos no repositório. Nenhum recurso AWS
será criado como parte do planejamento; qualquer execução futura será descrita
e validada antes de provisionar recursos.
