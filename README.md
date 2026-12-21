# ENEM Study Hub

Plataforma de estudos para o ENEM, com banco de questões, listas de exercícios, resumos e relatório de desempenho. O objetivo é unir prática de questões com acompanhamento de evolução, num visual agradável.

> **Status:** em desenvolvimento ativo (fase de fundação).

## Funcionalidades

**Em desenvolvimento (MVP)**
- Autenticação com JWT (cadastro e login)
- Banco de questões de provas anteriores do ENEM, com filtros por matéria, assunto e ano
- Resolução de questões com histórico de respostas
- Listas de exercícios
- Relatório de desempenho (taxa de acerto, evolução, dias estudados)
- Resumos em Markdown por matéria

**Roadmap (pós-MVP)**
- Flashcards com repetição espaçada
- Calendário de estudos, streaks, metas e conquistas
- Simulados com cronômetro
- Cronograma de estudos automático

## Stack

| Camada | Tecnologias |
|---|---|
| Backend | Java 21, Spring Boot 4, Spring Security, Spring Data JPA, Flyway |
| Frontend | Angular, TypeScript, SCSS |
| Banco | PostgreSQL 16 |
| Infra | Docker Compose, GitHub Actions |
| Testes | JUnit (backend), Vitest (frontend) |

## Arquitetura

Monorepo com duas aplicações independentes que se comunicam por API REST.

```
EnemStudyHub/
├── backend/     API Spring Boot (monólito modular, organizado por feature)
├── frontend/    SPA Angular (core / shared / features)
├── docs/        Documentação e decisões de arquitetura
├── .github/     Workflows de CI
└── docker-compose.yml
```

Decisões principais:
- **Monólito modular por feature** no backend (`auth`, `user`, `question`, `attempt`, `report`...), em vez de organizar por camada técnica.
- **Banco versionado com Flyway:** o schema só muda por migration, nunca por `ddl-auto`.
- **Nunca expor entidades JPA na API:** apenas DTOs.
- **Segredos fora do código:** variáveis de ambiente (`.env` local, secrets no CI).

## Como rodar localmente

**Pré-requisitos:** JDK 21, Node.js LTS, Docker Desktop, Git.

1. **Variáveis de ambiente**
   ```bash
   cp .env.example .env
   ```
   Edite o `.env` e defina as senhas e segredos.

2. **Banco de dados**
   ```bash
   docker compose up -d
   ```

3. **Backend** (porta 8080). Com as variáveis do `.env` definidas no ambiente:
   ```bash
   cd backend
   ./mvnw spring-boot:run
   ```

4. **Frontend** (porta 4200)
   ```bash
   cd frontend
   npm ci
   npm start
   ```

## Testes

```bash
# Backend (precisa do Postgres no ar e das variáveis de ambiente)
cd backend && ./mvnw verify

# Frontend
cd frontend && npm test -- --watch=false
```

## Metodologia de trabalho

O projeto é desenvolvido de forma ágil, adaptando o **Scrum** para um time de uma pessoa.

**Planejamento**
- Gestão no **Jira** (projeto `ENEM`), com backlog, quadro e sprints.
- **Épicos** por área do produto: Fundação, Banco de questões, Listas de exercícios, Relatório de desempenho, Resumos e Qualidade/Entrega.
- **Histórias de usuário** escritas como "Como aluno, quero ... para ...", com critérios de aceite objetivos.
- **Sprints de 1 semana**, com escopo pequeno e entregável.
- Priorização por valor: primeiro o que destrava o resto (autenticação, depois questões e respostas).

**Fluxo do quadro**
`Backlog → A fazer → Em andamento → Em revisão (PR) → Concluído`

**Definition of Done**
- Código em Pull Request
- Testes passando
- CI verde
- Documentação atualizada quando necessário

**Fluxo de Git**
- `main` protegida: nada entra sem Pull Request e CI verde.
- Uma branch por história, com a chave do Jira no nome: `feature/ENEM-11-auth-jwt`.
- Commits no padrão [Conventional Commits](https://www.conventionalcommits.org/): `feat`, `fix`, `test`, `docs`, `chore`, `ci`.
- Todo PR referencia o card do Jira, o que liga código e planejamento.

**Integração contínua (GitHub Actions)**
- `Backend CI`: build e testes com PostgreSQL de serviço.
- `Frontend CI`: instalação, build e testes.
- Cada workflow só dispara quando a sua pasta muda.

## Progresso

- [x] Estrutura do monorepo e convenções
- [x] Backend com PostgreSQL (Docker) e Flyway
- [x] Frontend Angular
- [x] CI com GitHub Actions
- [ ] Autenticação JWT (em andamento)
- [ ] Layout base e tema do frontend
- [ ] Banco de questões

## Autor

**Jardel Dias**
