# Documentação Completa do Backend - Plataforma E2E Treinamentos

## 📋 Índice

1. [Visão Geral](#visão-geral)
2. [Arquitetura e Tecnologias](#arquitetura-e-tecnologias)
3. [Modelo de Dados](#modelo-de-dados)
4. [Autenticação e Autorização](#autenticação-e-autorização)
5. [Histórias de Usuário](#histórias-de-usuário)
6. [Endpoints da API](#endpoints-da-api)
7. [Regras de Negócio](#regras-de-negócio)
8. [Validações e Segurança](#validações-e-segurança)
9. [Fluxos Principais](#fluxos-principais)

---

## 🎯 Visão Geral

A **Plataforma E2E Treinamentos** é um sistema de gestão de cursos online que permite:

- **Gestão de Usuários**: Administradores, Professores e Alunos
- **Gestão de Cursos**: Criação, edição, publicação e arquivamento de cursos
- **Gestão de Aulas**: Upload de vídeos, organização de aulas em sessões
- **Matrículas**: Alunos podem se matricular em cursos públicos ou privados
- **Progresso**: Acompanhamento do progresso dos alunos nas aulas
- **Certificados**: Emissão de certificados após conclusão dos cursos
- **Segurança**: Autenticação JWT, URLs assinadas, rate limiting, logging de acesso

---

## 🏗️ Arquitetura e Tecnologias

### Stack Tecnológico

- **Framework**: Spring Boot 3.4.1
- **Java**: 17/21
- **Banco de Dados**: MySQL 8.0
- **Build Tool**: Maven
- **Migrações**: Flyway
- **Segurança**: Spring Security + JWT
- **Documentação**: OpenAPI/Swagger 3
- **Validação**: Jakarta Validation
- **Logging**: SLF4J + Logback

### Padrões Arquiteturais

- **Clean Architecture**: Separação em camadas (domain, application, infrastructure)
- **DDD (Domain-Driven Design)**: Entidades de domínio ricas
- **Repository Pattern**: Abstração de acesso a dados
- **DTO Pattern**: Transferência de dados entre camadas
- **Service Layer**: Lógica de negócio centralizada

---

## 📊 Modelo de Dados

### Entidades Principais

#### 1. User (Usuário)
- **Campos**:
  - `id` (Long): Identificador único
  - `nome` (String, 100): Nome completo
  - `email` (String, 100, único): Email
  - `cpf` (String, 11, único): CPF (11 dígitos)
  - `senhaHash` (String): Senha criptografada (BCrypt)
  - `roles` (Set<Role>): Roles do usuário (ADMIN, PROFESSOR, ALUNO)
  - `ativo` (Boolean): Status ativo/inativo
  - `createdAt` (LocalDateTime): Data de criação
  - `updatedAt` (LocalDateTime): Data de atualização

- **Roles**:
  - `ADMIN`: Acesso total ao sistema
  - `PROFESSOR`: Pode criar e gerenciar cursos
  - `ALUNO`: Pode se matricular e assistir cursos

#### 2. Course (Curso)
- **Campos**:
  - `id` (Long): Identificador único
  - `titulo` (String, 200): Título do curso
  - `descricao` (TEXT): Descrição do curso
  - `status` (Status): DRAFT, PUBLISHED, ARCHIVED
  - `visibilidade` (Visibilidade): PUBLICO, PRIVADO, AMBOS
  - `professor` (User): Professor responsável
  - `cargaHoraria` (Integer): Carga horária em horas
  - `imagemUrl` (String, 500): URL da imagem do curso
  - `createdAt` (LocalDateTime): Data de criação
  - `updatedAt` (LocalDateTime): Data de atualização

- **Status**:
  - `DRAFT`: Rascunho (apenas professor e ADMIN podem ver)
  - `PUBLISHED`: Publicado (disponível conforme visibilidade)
  - `ARCHIVED`: Arquivado (apenas professor e ADMIN podem ver)

- **Visibilidade**:
  - `PUBLICO`: Qualquer um pode ver (se publicado)
  - `PRIVADO`: Apenas matriculados, professor e ADMIN podem ver
  - `AMBOS`: Aparece em listagens públicas e privadas

#### 3. Lesson (Aula)
- **Campos**:
  - `id` (Long): Identificador único
  - `course` (Course): Curso ao qual pertence
  - `titulo` (String, 200): Título da aula
  - `descricao` (TEXT): Descrição da aula
  - `ordem` (Integer): Ordem da aula no curso
  - `videoKey` (String, 500): Chave do vídeo no storage
  - `duracaoSegundos` (Integer): Duração em segundos
  - `published` (Boolean): Aula publicada
  - `createdAt` (LocalDateTime): Data de criação
  - `updatedAt` (LocalDateTime): Data de atualização

#### 4. Enrollment (Matrícula)
- **Campos**:
  - `id` (Long): Identificador único
  - `course` (Course): Curso
  - `aluno` (User): Aluno matriculado
  - `status` (Status): IN_PROGRESS, COMPLETED, CANCELLED
  - `startedAt` (LocalDateTime): Data de início
  - `completedAt` (LocalDateTime): Data de conclusão
  - `createdAt` (LocalDateTime): Data de criação
  - `updatedAt` (LocalDateTime): Data de atualização

- **Status**:
  - `IN_PROGRESS`: Em andamento
  - `COMPLETED`: Concluído
  - `CANCELLED`: Cancelado

#### 5. LessonProgress (Progresso da Aula)
- **Campos**:
  - `id` (Long): Identificador único
  - `enrollment` (Enrollment): Matrícula
  - `lesson` (Lesson): Aula
  - `watchedSeconds` (Integer): Segundos assistidos
  - `completed` (Boolean): Aula concluída
  - `lastWatchedAt` (LocalDateTime): Última visualização
  - `ipAddress` (String, 45): IP do cliente
  - `sessionStartedAt` (LocalDateTime): Início da sessão
  - `sessionDurationSeconds` (Integer): Duração da sessão em segundos

#### 6. LessonAccessLog (Log de Acesso à Aula)
- **Campos**:
  - `id` (Long): Identificador único
  - `user` (User): Usuário
  - `lesson` (Lesson): Aula
  - `enrollment` (Enrollment): Matrícula
  - `ipAddress` (String, 45): IP do cliente
  - `action` (String, 50): VIEW, PLAY, PAUSE, COMPLETE
  - `watchedSeconds` (Integer): Segundos assistidos
  - `sessionStartedAt` (LocalDateTime): Início da sessão
  - `sessionEndedAt` (LocalDateTime): Fim da sessão
  - `sessionDurationSeconds` (Integer): Duração da sessão
  - `createdAt` (LocalDateTime): Data de criação

#### 7. CourseSession (Sessão do Curso)
- **Campos**:
  - `id` (Long): Identificador único
  - `course` (Course): Curso
  - `titulo` (String, 200): Título da sessão
  - `descricao` (TEXT): Descrição da sessão
  - `ordem` (Integer): Ordem da sessão
  - `ativo` (Boolean): Sessão ativa
  - `createdAt` (LocalDateTime): Data de criação
  - `updatedAt` (LocalDateTime): Data de atualização

#### 8. AuditLog (Log de Auditoria)
- **Campos**:
  - `id` (Long): Identificador único
  - `user` (User): Usuário
  - `action` (String, 50): Ação realizada (LOGIN, LOGOUT, etc.)
  - `resource` (String, 200): Recurso afetado
  - `payloadJson` (TEXT): Payload da ação
  - `ipAddress` (String, 45): IP do cliente
  - `sessionId` (String, 255): ID da sessão
  - `createdAt` (LocalDateTime): Data de criação

#### 9. Certificate (Certificado)
- **Campos**:
  - `id` (Long): Identificador único
  - `enrollment` (Enrollment): Matrícula
  - `code` (String, 50, único): Código único do certificado
  - `issuedAt` (LocalDateTime): Data de emissão
  - `pdfUrl` (String, 500): URL do PDF do certificado

#### 10. PasswordResetToken (Token de Reset de Senha)
- **Campos**:
  - `id` (Long): Identificador único
  - `user` (User): Usuário
  - `token` (String, 255, único): Token único
  - `expiresAt` (LocalDateTime): Data de expiração
  - `used` (Boolean): Token usado
  - `createdAt` (LocalDateTime): Data de criação

---

## 🔐 Autenticação e Autorização


### Autorização por Roles

- **ADMIN**: Acesso total ao sistema
- **PROFESSOR**: Pode criar e gerenciar cursos, sessões, aulas, matrículas
- **ALUNO**: Pode se matricular, assistir aulas, ver progresso

### Regras de Acesso

1. **Cursos Públicos**: Qualquer um pode ver (se publicado)
2. **Cursos Privados**: Apenas matriculados, professor e ADMIN podem ver
3. **Cursos em Rascunho**: Apenas professor dono e ADMIN podem ver
4. **Cursos Arquivados**: Apenas professor dono e ADMIN podem ver
5. **Aulas**: Apenas matriculados, professor dono e ADMIN podem acessar
6. **Progresso**: Apenas o próprio aluno pode atualizar seu progresso
7. **Matrículas**: Alunos podem se matricular; Professores e ADMIN podem gerenciar




### Logging de Acesso

- **Login/Logout**: IP, sessão, timestamp
- **Acesso a Aulas**: IP, ação, duração, timestamp
- **Progresso**: IP, segundos assistidos, duração da sessão

---

## 📖 Histórias de Usuário

### Módulo 1: Autenticação e Usuários

#### US-001: Login no Sistema
**Como** um usuário (ADMIN, PROFESSOR ou ALUNO)  
**Eu quero** fazer login no sistema  
**Para que** eu possa acessar as funcionalidades da plataforma

**Critérios de Aceite**:
- ✅ Deve aceitar email ou CPF como identificador
- ✅ Deve validar senha usando BCrypt
- ✅ Deve verificar se o usuário está ativo
- ✅ Deve gerar token JWT com expiração de 60 minutos
- ✅ Deve gerar refresh token com expiração de 7 dias
- ✅ Deve registrar log de login com IP e sessão
- ✅ Deve retornar dados do usuário (id, nome, email, roles)
- ✅ Deve aplicar rate limiting (5 tentativas/minuto por IP)
- ✅ Deve retornar erro genérico em caso de falha (não expor detalhes)

**Endpoint**: `POST /api/auth/login`

**Request Body**:
```json
{
  "emailOuCpf": "usuario@email.com",
  "senha": "MinhaS3nha!"
}
```

**Response** (200 OK):
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiJ9...",
  "expiresIn": 3600,
  "sessionId": "uuid-session-id",
  "user": {
    "id": 1,
    "nome": "João Silva",
    "email": "usuario@email.com",
    "roles": ["ALUNO"]
  }
}
```

---

#### US-002: Cadastro Público de Aluno
**Como** um visitante  
**Eu quero** me cadastrar como aluno  
**Para que** eu possa acessar os cursos da plataforma

**Critérios de Aceite**:
- ✅ Deve aceitar nome, email, CPF e senha
- ✅ Deve validar email único
- ✅ Deve validar CPF único (11 dígitos)
- ✅ Deve validar senha conforme critérios de segurança
- ✅ Deve criar usuário com role ALUNO
- ✅ Deve criar usuário como ativo
- ✅ Deve criptografar senha com BCrypt
- ✅ Deve retornar erro se email ou CPF já existirem
- ✅ Deve retornar erro se senha não atender critérios

**Endpoint**: `POST /api/users/public` ou `POST /api/auth/register`

**Request Body**:
```json
{
  "nome": "João Silva",
  "email": "joao@email.com",
  "cpf": "12345678901",
  "senha": "MinhaS3nha!"
}
```

**Response** (201 Created):
```json
{
  "id": 1,
  "nome": "João Silva",
  "email": "joao@email.com",
  "cpf": "12345678901",
  "roles": ["ALUNO"],
  "ativo": true
}
```

---

#### US-003: Validação de Senha
**Como** um usuário  
**Eu quero** validar minha senha antes de cadastrar  
**Para que** eu saiba se a senha atende aos critérios de segurança

**Critérios de Aceite**:
- ✅ Deve retornar critérios de validação
- ✅ Deve validar senha fornecida
- ✅ Deve retornar mensagens de erro específicas
- ✅ Deve retornar exemplos de senhas válidas e inválidas

**Endpoints**:
- `GET /api/auth/password-criteria`: Retorna critérios de senha
- `POST /api/auth/validate-password`: Valida senha

**Critérios de Senha**:
- Mínimo 8 caracteres
- Máximo 15 caracteres
- Pelo menos 1 letra maiúscula (A-Z)
- Pelo menos 1 letra minúscula (a-z)
- Pelo menos 1 número (0-9)
- Pelo menos 1 caractere especial (!@#$%^&*()_+-=[]{}|;':\",./<>?)
- Não pode ter números repetidos em sequência (ex: 111, 222)
- Não pode ter sequências numéricas comuns (ex: 123, 456, 789)

---

#### US-004: Recuperação de Senha
**Como** um usuário  
**Eu quero** recuperar minha senha  
**Para que** eu possa acessar minha conta caso tenha esquecido a senha

**Critérios de Aceite**:
- ✅ Deve aceitar email para solicitar reset
- ✅ Deve gerar token único e seguro
- ✅ Deve enviar email com link de reset
- ✅ Deve expirar token após 30 minutos
- ✅ Deve validar token antes de permitir reset
- ✅ Deve validar nova senha conforme critérios
- ✅ Deve invalidar token após uso
- ✅ Deve registrar log de solicitação e reset

**Endpoints**:
- `POST /api/auth/forgot-password`: Solicitar reset
- `POST /api/auth/reset-password`: Resetar senha
- `GET /api/auth/validate-reset-token`: Validar token

---

#### US-005: Gestão de Usuários (ADMIN)
**Como** um administrador  
**Eu quero** gerenciar usuários do sistema  
**Para que** eu possa controlar acesso e permissões

**Critérios de Aceite**:
- ✅ Deve listar usuários com paginação
- ✅ Deve filtrar por role e status ativo
- ✅ Deve ordenar por nome, email, etc.
- ✅ Deve criar usuário com qualquer role
- ✅ Deve atualizar dados do usuário
- ✅ Deve atualizar roles do usuário
- ✅ Deve ativar/desativar usuário
- ✅ Deve alterar senha do usuário
- ✅ Deve deletar usuário
- ✅ Deve validar email e CPF únicos
- ✅ Deve validar senha conforme critérios

**Endpoints**:
- `GET /api/users`: Listar usuários (paginado)
- `GET /api/users/{id}`: Buscar usuário por ID
- `POST /api/users`: Criar usuário
- `PUT /api/users/{id}`: Atualizar usuário
- `DELETE /api/users/{id}`: Deletar usuário
- `PATCH /api/users/{id}/toggle-status`: Ativar/Desativar usuário
- `PATCH /api/users/{id}/change-password`: Alterar senha
- `POST /api/users/{id}/roles`: Atualizar roles

---

### Módulo 2: Cursos

#### US-006: Criar Curso
**Como** um professor ou administrador  
**Eu quero** criar um curso  
**Para que** eu possa disponibilizar conteúdo educacional

**Critérios de Aceite**:
- ✅ Deve aceitar título, descrição, carga horária, visibilidade
- ✅ Deve criar curso com status DRAFT
- ✅ Deve associar curso ao professor logado
- ✅ Deve validar título obrigatório
- ✅ Deve validar carga horária positiva
- ✅ Deve permitir upload de imagem do curso
- ✅ Deve retornar curso criado com ID

**Endpoint**: `POST /api/courses`

**Request Body**:
```json
{
  "titulo": "Curso de Java",
  "descricao": "Aprenda Java do zero",
  "cargaHoraria": 40,
  "visibilidade": "PUBLICO",
  "status": "DRAFT"
}
```

**Response** (201 Created):
```json
{
  "id": 1,
  "titulo": "Curso de Java",
  "descricao": "Aprenda Java do zero",
  "cargaHoraria": 40,
  "visibilidade": "PUBLICO",
  "status": "DRAFT",
  "professor": {
    "id": 2,
    "nome": "Professor Silva"
  }
}
```

---

#### US-007: Listar Cursos
**Como** um usuário  
**Eu quero** listar cursos disponíveis  
**Para que** eu possa encontrar cursos de meu interesse

**Critérios de Aceite**:
- ✅ Deve listar cursos públicos (se publicado)
- ✅ Deve listar cursos privados (se matriculado, professor ou ADMIN)
- ✅ Deve filtrar por visibilidade (PÚBLICO, PRIVADO, AMBOS)
- ✅ Deve ocultar cursos em rascunho (exceto professor e ADMIN)
- ✅ Deve ocultar cursos arquivados (exceto professor e ADMIN)
- ✅ ADMIN e PROFESSOR podem ver todos os cursos
- ✅ ALUNO pode ver cursos públicos e privados (se matriculado)

**Endpoints**:
- `GET /api/courses`: Listar todos os cursos (PROFESSOR, ADMIN)
- `GET /api/courses/public`: Listar cursos públicos (público)
- `GET /api/courses/private`: Listar cursos privados (ALUNO, PROFESSOR, ADMIN)
- `GET /api/courses/{id}`: Buscar curso por ID

---

#### US-008: Visualizar Curso
**Como** um usuário  
**Eu quero** visualizar detalhes de um curso  
**Para que** eu possa entender o conteúdo do curso

**Critérios de Aceite**:
- ✅ Deve retornar curso se for público e publicado
- ✅ Deve retornar curso privado se usuário estiver matriculado
- ✅ Deve retornar curso se usuário for professor dono
- ✅ Deve retornar curso se usuário for ADMIN
- ✅ Deve ocultar curso em rascunho (exceto professor dono e ADMIN)
- ✅ Deve ocultar curso arquivado (exceto professor dono e ADMIN)
- ✅ Deve retornar 404 se curso não encontrado
- ✅ Deve retornar 403 se usuário não tiver acesso

**Endpoint**: `GET /api/courses/{id}`

**Response** (200 OK):
```json
{
  "id": 1,
  "titulo": "Curso de Java",
  "descricao": "Aprenda Java do zero",
  "cargaHoraria": 40,
  "visibilidade": "PUBLICO",
  "status": "PUBLISHED",
  "professor": {
    "id": 2,
    "nome": "Professor Silva"
  },
  "imagemUrl": "http://.../imagem.jpg"
}
```

---

#### US-009: Editar Curso
**Como** um professor ou administrador  
**Eu quero** editar um curso  
**Para que** eu possa atualizar informações do curso

**Critérios de Aceite**:
- ✅ Deve permitir edição apenas ao professor dono ou ADMIN
- ✅ Deve validar dados de entrada
- ✅ Deve atualizar título, descrição, carga horária, visibilidade
- ✅ Deve permitir upload de nova imagem
- ✅ Deve retornar erro 403 se não for dono ou ADMIN
- ✅ Deve retornar erro 404 se curso não encontrado

**Endpoint**: `PUT /api/courses/{id}`

---

#### US-010: Publicar/Arquivar Curso
**Como** um professor ou administrador  
**Eu quero** publicar ou arquivar um curso  
**Para que** eu possa controlar a disponibilidade do curso

**Critérios de Aceite**:
- ✅ Deve permitir publicação apenas ao professor dono ou ADMIN
- ✅ Deve alterar status para PUBLISHED
- ✅ Deve alterar status para ARCHIVED
- ✅ Deve retornar erro 403 se não for dono ou ADMIN
- ✅ Deve retornar erro 404 se curso não encontrado

**Endpoint**: `PATCH /api/courses/{id}/publish`

**Request Body**:
```json
{
  "status": "PUBLISHED"
}
```

---

#### US-011: Deletar Curso
**Como** um professor ou administrador  
**Eu quero** deletar um curso  
**Para que** eu possa remover cursos indesejados

**Critérios de Aceite**:
- ✅ Deve permitir deleção apenas ao professor dono ou ADMIN
- ✅ Deve retornar erro 403 se não for dono ou ADMIN
- ✅ Deve retornar erro 404 se curso não encontrado
- ✅ Deve deletar curso e todas as dependências (cascata)

**Endpoint**: `DELETE /api/courses/{id}`

---

#### US-012: Upload de Imagem do Curso
**Como** um professor ou administrador  
**Eu quero** fazer upload de imagem do curso  
**Para que** eu possa personalizar a apresentação do curso

**Critérios de Aceite**:
- ✅ Deve aceitar apenas imagens (JPEG, PNG, GIF)
- ✅ Deve validar tamanho máximo (400MB)
- ✅ Deve validar magic bytes (assinatura do arquivo)
- ✅ Deve validar nome do arquivo (prevenir path traversal)
- ✅ Deve retornar URL da imagem salva
- ✅ Deve permitir apenas professor dono ou ADMIN

**Endpoint**: `POST /api/courses/{id}/image`

**Request**: `multipart/form-data`
- `file`: Arquivo de imagem
- `Content-Type`: image/jpeg, image/png, image/gif

---

### Módulo 3: Aulas e Vídeos

#### US-013: Criar Aula
**Como** um professor ou administrador  
**Eu quero** criar uma aula em um curso  
**Para que** eu possa adicionar conteúdo ao curso

**Critérios de Aceite**:
- ✅ Deve aceitar título, descrição, ordem, cursoId
- ✅ Deve validar título obrigatório
- ✅ Deve validar ordem positiva
- ✅ Deve validar curso existe
- ✅ Deve permitir apenas professor dono ou ADMIN
- ✅ Deve criar aula com published=false por padrão
- ✅ Deve retornar aula criada com ID

**Endpoint**: `POST /api/videos`

**Request Body**:
```json
{
  "titulo": "Introdução ao Java",
  "descricao": "Aula introdutória",
  "ordem": 1,
  "cursoId": 1,
  "duracaoSegundos": 3600,
  "published": true
}
```

---

#### US-014: Upload de Vídeo para Aula
**Como** um professor ou administrador  
**Eu quero** fazer upload de vídeo para uma aula  
**Para que** eu possa disponibilizar conteúdo em vídeo

**Critérios de Aceite**:
- ✅ Deve aceitar apenas vídeos (MP4, AVI, MOV, WMV)
- ✅ Deve validar tamanho máximo (400MB)
- ✅ Deve validar magic bytes (assinatura do arquivo)
- ✅ Deve validar nome do arquivo (prevenir path traversal)
- ✅ Deve validar extensão do arquivo
- ✅ Deve salvar vídeo no storage
- ✅ Deve associar videoKey à aula
- ✅ Deve permitir apenas professor dono ou ADMIN
- ✅ Deve criar aula automaticamente se não existir

**Endpoint**: `POST /api/videos/upload`

**Request**: `multipart/form-data`
- `arquivo`: Arquivo de vídeo
- `titulo`: Título da aula
- `descricao`: Descrição da aula (opcional)
- `ordem`: Ordem da aula
- `cursoId`: ID do curso
- `Content-Type`: video/mp4, video/avi, video/mov, video/wmv

**Response** (200 OK):
```json
{
  "id": 1,
  "downloadUrl": "videos/20250929165951_eeced678.mp4",
  "message": "Vídeo carregado com sucesso",
  "lesson": {
    "id": 1,
    "titulo": "Introdução ao Java",
    "videoKey": "videos/20250929165951_eeced678.mp4"
  }
}
```

---

#### US-015: Listar Aulas de um Curso
**Como** um usuário  
**Eu quero** listar aulas de um curso  
**Para que** eu possa ver o conteúdo disponível

**Critérios de Aceite**:
- ✅ Deve retornar aulas ordenadas por ordem
- ✅ Deve verificar acesso ao curso (matrícula, professor, ADMIN)
- ✅ Deve retornar erro 403 se não tiver acesso
- ✅ Deve retornar erro 404 se curso não encontrado
- ✅ Deve incluir informações da aula (título, descrição, ordem, duração)

**Endpoint**: `GET /api/videos/course/{courseId}`

**Response** (200 OK):
```json
[
  {
    "id": 1,
    "titulo": "Introdução ao Java",
    "descricao": "Aula introdutória",
    "ordem": 1,
    "duracaoSegundos": 3600,
    "published": true,
    "videoKey": "videos/20250929165951_eeced678.mp4"
  }
]
```

---

#### US-016: Visualizar Aula
**Como** um aluno, professor ou administrador  
**Eu quero** visualizar detalhes de uma aula  
**Para que** eu possa acessar o conteúdo da aula

**Critérios de Aceite**:
- ✅ Deve verificar acesso ao curso (matrícula, professor, ADMIN)
- ✅ Deve retornar detalhes da aula
- ✅ Deve registrar log de acesso (VIEW) para alunos
- ✅ Deve capturar IP do cliente
- ✅ Deve retornar erro 403 se não tiver acesso
- ✅ Deve retornar erro 404 se aula não encontrada

**Endpoint**: `GET /api/videos/{lessonId}`

---

#### US-017: Obter URL de Reprodução de Vídeo
**Como** um aluno, professor ou administrador  
**Eu quero** obter URL assinada para reproduzir vídeo  
**Para que** eu possa assistir o vídeo da aula

**Critérios de Aceite**:
- ✅ Deve verificar acesso ao curso (matrícula, professor, ADMIN)
- ✅ Deve gerar URL assinada com expiração de 1 hora
- ✅ Deve incluir expires e signature na URL
- ✅ Deve registrar log de acesso (PLAY) para alunos
- ✅ Deve capturar IP do cliente
- ✅ Deve retornar URL completa do stream
- ✅ Deve retornar erro 403 se não tiver acesso
- ✅ Deve retornar erro 404 se aula não encontrada

**Endpoint**: `GET /api/videos/{lessonId}/play`

**Response** (200 OK):
```json
{
  "videoKey": "videos/20250929165951_eeced678.mp4",
  "playUrl": "http://server:8080/api/videos/stream/videos/20250929165951_eeced678.mp4?expires=1234567890&signature=abc123...",
  "signedUrl": "http://server:8080/api/videos/stream/videos/20250929165951_eeced678.mp4?expires=1234567890&signature=abc123...",
  "expiresIn": 3600,
  "expires": 1234567890,
  "signature": "abc123..."
}
```

---

#### US-018: Stream de Vídeo
**Como** um player de vídeo  
**Eu quero** reproduzir vídeo da aula  
**Para que** o aluno possa assistir o conteúdo

**Critérios de Aceite**:
- ✅ Deve aceitar URL assinada (expires + signature)
- ✅ Deve validar assinatura HMAC SHA-256
- ✅ Deve verificar expiração da URL
- ✅ Deve verificar acesso à aula (se JWT fornecido)
- ✅ Deve retornar vídeo com headers corretos (Content-Type, Accept-Ranges)
- ✅ Deve suportar range requests (streaming)
- ✅ Deve retornar erro 403 se URL inválida ou expirada
- ✅ Deve retornar erro 404 se vídeo não encontrado

**Endpoint**: `GET /api/videos/stream/**`

**URL Assinada**:
```
GET /api/videos/stream/videos/20250929165951_eeced678.mp4?expires=1234567890&signature=abc123...
```

**Headers**:
- `Accept-Ranges: bytes`
- `Content-Type: video/mp4`
- `Cache-Control: private, max-age=3600`

---

#### US-019: Editar Aula
**Como** um professor ou administrador  
**Eu quero** editar uma aula  
**Para que** eu possa atualizar informações da aula

**Critérios de Aceite**:
- ✅ Deve permitir edição apenas ao professor dono ou ADMIN
- ✅ Deve validar dados de entrada
- ✅ Deve atualizar título, descrição, ordem, duração
- ✅ Deve retornar erro 403 se não for dono ou ADMIN
- ✅ Deve retornar erro 404 se aula não encontrada

**Endpoint**: `PUT /api/videos/{lessonId}`

---

#### US-020: Deletar Aula
**Como** um professor ou administrador  
**Eu quero** deletar uma aula  
**Para que** eu possa remover aulas indesejadas

**Critérios de Aceite**:
- ✅ Deve permitir deleção apenas ao professor dono ou ADMIN
- ✅ Deve retornar erro 403 se não for dono ou ADMIN
- ✅ Deve retornar erro 404 se aula não encontrada
- ✅ Deve deletar aula e vídeo do storage (opcional)

**Endpoint**: `DELETE /api/videos/{lessonId}`

---

#### US-021: Listar Aulas com Progresso
**Como** um aluno  
**Eu quero** listar aulas de um curso com meu progresso  
**Para que** eu possa ver quais aulas já completei

**Critérios de Aceite**:
- ✅ Deve retornar aulas ordenadas por ordem
- ✅ Deve verificar matrícula no curso
- ✅ Deve incluir progresso do aluno (watchedSeconds, completed)
- ✅ Deve verificar desbloqueio sequencial (aula anterior deve estar concluída)
- ✅ Deve retornar erro 403 se não estiver matriculado
- ✅ Deve retornar erro 404 se curso não encontrado

**Endpoint**: `GET /api/videos/course/{courseId}/lessons-with-progress`

**Response** (200 OK):
```json
{
  "lessons": [
    {
      "id": 1,
      "titulo": "Introdução ao Java",
      "ordem": 1,
      "unlocked": true,
      "progress": {
        "watchedSeconds": 1800,
        "completed": true
      }
    },
    {
      "id": 2,
      "titulo": "Variáveis e Tipos",
      "ordem": 2,
      "unlocked": true,
      "progress": {
        "watchedSeconds": 0,
        "completed": false
      }
    }
  ]
}
```

---

### Módulo 4: Matrículas

#### US-022: Matricular-se em Curso
**Como** um aluno  
**Eu quero** me matricular em um curso  
**Para que** eu possa acessar o conteúdo do curso

**Critérios de Aceite**:
- ✅ Deve permitir matrícula apenas para alunos
- ✅ Deve verificar se curso existe
- ✅ Deve verificar se já está matriculado
- ✅ Deve criar matrícula com status IN_PROGRESS
- ✅ Deve retornar erro 409 se já estiver matriculado
- ✅ Deve retornar erro 404 se curso não encontrado
- ✅ Deve retornar erro 403 se não for aluno

**Endpoint**: `POST /api/enrollments`

**Request Body**:
```json
{
  "courseId": 1
}
```

**Response** (201 Created):
```json
{
  "id": 1,
  "course": {
    "id": 1,
    "titulo": "Curso de Java"
  },
  "aluno": {
    "id": 1,
    "nome": "João Silva"
  },
  "status": "IN_PROGRESS",
  "startedAt": "2025-01-01T10:00:00"
}
```

---

#### US-023: Listar Minhas Matrículas
**Como** um aluno  
**Eu quero** listar minhas matrículas  
**Para que** eu possa ver em quais cursos estou matriculado

**Critérios de Aceite**:
- ✅ Deve retornar apenas matrículas do aluno logado
- ✅ Deve incluir informações do curso
- ✅ Deve incluir status da matrícula
- ✅ Deve incluir data de início e conclusão
- ✅ Deve retornar erro 403 se não for aluno

**Endpoint**: `GET /api/enrollments/me`

---

#### US-024: Listar Matrículas de um Curso
**Como** um professor ou administrador  
**Eu quero** listar matrículas de um curso  
**Para que** eu possa ver quantos alunos estão matriculados

**Critérios de Aceite**:
- ✅ Deve retornar matrículas do curso
- ✅ Deve incluir informações do aluno
- ✅ Deve incluir status da matrícula
- ✅ Deve permitir apenas professor dono ou ADMIN
- ✅ Deve retornar erro 403 se não for professor ou ADMIN
- ✅ Deve retornar erro 404 se curso não encontrado

**Endpoint**: `GET /api/enrollments/course/{courseId}`

---

#### US-025: Matricular Alunos em Lote
**Como** um professor ou administrador  
**Eu quero** matricular alunos em lote em um curso  
**Para que** eu possa facilitar o processo de matrícula

**Critérios de Aceite**:
- ✅ Deve aceitar lista de emails ou CPFs
- ✅ Deve criar matrícula para cada aluno válido
- ✅ Deve ignorar alunos já matriculados
- ✅ Deve retornar contagem de sucessos e erros
- ✅ Deve retornar lista de erros (usuário não encontrado, já matriculado)
- ✅ Deve permitir apenas professor dono ou ADMIN
- ✅ Deve retornar erro 403 se não for professor ou ADMIN

**Endpoint**: `POST /api/enrollments/batch`

**Request Body**:
```json
{
  "courseId": 1,
  "alunos": [
    {
      "emailOuCpf": "aluno1@email.com"
    },
    {
      "emailOuCpf": "12345678901"
    }
  ]
}
```

**Response** (200 OK):
```json
{
  "successCount": 2,
  "errorCount": 1,
  "errors": [
    {
      "input": "aluno3@email.com",
      "reason": "USER_NOT_FOUND"
    }
  ]
}
```

---

#### US-026: Atualizar Matrícula
**Como** um professor ou administrador  
**Eu quero** atualizar status de uma matrícula  
**Para que** eu possa marcar matrícula como concluída ou cancelada

**Critérios de Aceite**:
- ✅ Deve permitir atualização apenas ao professor dono ou ADMIN
- ✅ Deve atualizar status (IN_PROGRESS, COMPLETED, CANCELLED)
- ✅ Deve marcar como concluído automaticamente se todas as aulas forem completadas
- ✅ Deve retornar erro 403 se não for professor ou ADMIN
- ✅ Deve retornar erro 404 se matrícula não encontrada

**Endpoint**: `PUT /api/enrollments/{id}`

---

#### US-027: Cancelar Matrícula
**Como** um professor ou administrador  
**Eu quero** cancelar uma matrícula  
**Para que** eu possa remover alunos de cursos

**Critérios de Aceite**:
- ✅ Deve permitir cancelamento apenas ao professor dono ou ADMIN
- ✅ Deve deletar matrícula
- ✅ Deve retornar erro 403 se não for professor ou ADMIN
- ✅ Deve retornar erro 404 se matrícula não encontrada

**Endpoint**: `DELETE /api/enrollments/{id}`

---

### Módulo 5: Progresso

#### US-028: Atualizar Progresso da Aula
**Como** um aluno  
**Eu quero** atualizar meu progresso em uma aula  
**Para que** o sistema possa acompanhar meu avanço no curso

**Critérios de Aceite**:
- ✅ Deve permitir atualização apenas ao próprio aluno
- ✅ Deve verificar matrícula no curso
- ✅ Deve verificar aula pertence ao curso
- ✅ Deve verificar desbloqueio sequencial (aula anterior deve estar concluída)
- ✅ Deve atualizar segundos assistidos
- ✅ Deve marcar aula como concluída
- ✅ Deve capturar IP do cliente
- ✅ Deve registrar duração da sessão
- ✅ Deve registrar log de acesso (PLAY, COMPLETE)
- ✅ Deve marcar curso como concluído se todas as aulas forem completadas
- ✅ Deve retornar erro 403 se não for o próprio aluno
- ✅ Deve retornar erro 404 se matrícula ou aula não encontrada

**Endpoint**: `PUT /api/enrollments/{id}/progress/lessons/{lessonId}`

**Request Body**:
```json
{
  "watchedSeconds": 1800,
  "completed": true
}
```

**Response** (200 OK):
```json
{
  "message": "Progresso atualizado com sucesso",
  "lessonId": 1,
  "completed": true,
  "watchedSeconds": 1800,
  "sessionDurationSeconds": 3600
}
```

---

#### US-029: Ver Progresso do Curso
**Como** um aluno  
**Eu quero** ver meu progresso em um curso  
**Para que** eu possa saber quanto já completei

**Critérios de Aceite**:
- ✅ Deve retornar progresso apenas do próprio aluno
- ✅ Deve verificar matrícula no curso
- ✅ Deve incluir total de aulas
- ✅ Deve incluir aulas concluídas
- ✅ Deve incluir porcentagem de conclusão
- ✅ Deve retornar erro 403 se não for o próprio aluno
- ✅ Deve retornar erro 404 se curso não encontrado

**Endpoint**: `GET /api/videos/course/{courseId}/progress`

---

### Módulo 6: Certificados

#### US-030: Emitir Certificado
**Como** um professor ou administrador  
**Eu quero** emitir certificado para um aluno  
**Para que** o aluno receba certificado de conclusão do curso

**Critérios de Aceite**:
- ✅ Deve verificar matrícula concluída
- ✅ Deve gerar código único do certificado
- ✅ Deve gerar PDF do certificado
- ✅ Deve salvar certificado no banco
- ✅ Deve permitir apenas professor dono ou ADMIN
- ✅ Deve retornar erro 403 se não for professor ou ADMIN
- ✅ Deve retornar erro 404 se matrícula não encontrada
- ✅ Deve retornar erro 400 se matrícula não estiver concluída

**Endpoint**: `POST /api/certificates/issue?enrollmentId={id}`

**Response** (200 OK):
```json
{
  "id": 1,
  "enrollment": {
    "id": 1,
    "course": {
      "titulo": "Curso de Java"
    },
    "aluno": {
      "nome": "João Silva",
      "cpf": "12345678901"
    }
  },
  "code": "CERT-1234567890",
  "issuedAt": "2025-01-01T10:00:00",
  "pdfUrl": "http://.../certificado.pdf"
}
```

---

#### US-031: Verificar Certificado
**Como** um visitante  
**Eu quero** verificar um certificado  
**Para que** eu possa validar a autenticidade do certificado

**Critérios de Aceite**:
- ✅ Deve aceitar CPF e código do certificado
- ✅ Deve validar certificado existe
- ✅ Deve retornar informações do certificado
- ✅ Deve retornar erro se certificado não encontrado
- ✅ Não deve exigir autenticação

**Endpoint**: `GET /api/certificates/verify?cpf={cpf}&code={code}`

**Response** (200 OK):
```json
{
  "valid": true,
  "certificate": {
    "id": 1,
    "code": "CERT-1234567890",
    "course": {
      "titulo": "Curso de Java"
    },
    "aluno": {
      "nome": "João Silva",
      "cpf": "12345678901"
    },
    "issuedAt": "2025-01-01T10:00:00"
  }
}
```

---

#### US-032: Baixar Certificado
**Como** um visitante  
**Eu quero** baixar PDF do certificado  
**Para que** eu possa ter uma cópia do certificado

**Critérios de Aceite**:
- ✅ Deve aceitar código do certificado
- ✅ Deve retornar PDF do certificado
- ✅ Deve definir Content-Type como application/pdf
- ✅ Deve definir Content-Disposition como attachment
- ✅ Deve retornar erro 404 se certificado não encontrado
- ✅ Não deve exigir autenticação

**Endpoint**: `GET /api/certificates/{code}/download`

**Response** (200 OK):
- Content-Type: application/pdf
- Content-Disposition: attachment; filename=certificado-{code}.pdf
- Body: PDF bytes

---

### Módulo 7: Sessões de Curso

#### US-033: Criar Sessão de Curso
**Como** um professor ou administrador  
**Eu quero** criar uma sessão em um curso  
**Para que** eu possa organizar o curso em módulos

**Critérios de Aceite**:
- ✅ Deve aceitar título, descrição, ordem, cursoId
- ✅ Deve validar título obrigatório
- ✅ Deve validar ordem positiva
- ✅ Deve validar curso existe
- ✅ Deve permitir apenas professor dono ou ADMIN
- ✅ Deve criar sessão com ativo=true por padrão
- ✅ Deve retornar sessão criada com ID

**Endpoint**: `POST /api/course-sessions`

---

#### US-034: Listar Sessões de um Curso
**Como** um usuário  
**Eu quero** listar sessões de um curso  
**Para que** eu possa ver a organização do curso

**Critérios de Aceite**:
- ✅ Deve retornar sessões ativas ordenadas por ordem
- ✅ Deve incluir informações da sessão (título, descrição, ordem)
- ✅ Deve retornar erro 404 se curso não encontrado
- ✅ Não deve exigir autenticação (se curso público)

**Endpoint**: `GET /api/course-sessions/course/{courseId}`

---

#### US-035: Editar Sessão de Curso
**Como** um professor ou administrador  
**Eu quero** editar uma sessão de curso  
**Para que** eu possa atualizar informações da sessão

**Critérios de Aceite**:
- ✅ Deve permitir edição apenas ao professor dono ou ADMIN
- ✅ Deve validar dados de entrada
- ✅ Deve atualizar título, descrição, ordem
- ✅ Deve retornar erro 403 se não for dono ou ADMIN
- ✅ Deve retornar erro 404 se sessão não encontrada

**Endpoint**: `PUT /api/course-sessions/{id}`

---

#### US-036: Deletar Sessão de Curso
**Como** um professor ou administrador  
**Eu quero** deletar uma sessão de curso  
**Para que** eu possa remover sessões indesejadas

**Critérios de Aceite**:
- ✅ Deve permitir deleção apenas ao professor dono ou ADMIN
- ✅ Deve retornar erro 403 se não for dono ou ADMIN
- ✅ Deve retornar erro 404 se sessão não encontrada

**Endpoint**: `DELETE /api/course-sessions/{id}`

---

#### US-037: Ativar/Desativar Sessão
**Como** um professor ou administrador  
**Eu quero** ativar ou desativar uma sessão  
**Para que** eu possa controlar a visibilidade da sessão

**Critérios de Aceite**:
- ✅ Deve permitir alteração apenas ao professor dono ou ADMIN
- ✅ Deve alternar status ativo/inativo
- ✅ Deve retornar erro 403 se não for dono ou ADMIN
- ✅ Deve retornar erro 404 se sessão não encontrada

**Endpoint**: `PATCH /api/course-sessions/{id}/toggle-status`

---

### Módulo 8: Upload de Arquivos

#### US-038: Upload de Vídeo
**Como** um professor ou administrador  
**Eu quero** fazer upload de vídeo  
**Para que** eu possa disponibilizar conteúdo em vídeo

**Critérios de Aceite**:
- ✅ Deve aceitar apenas vídeos (MP4, AVI, MOV, WMV)
- ✅ Deve validar tamanho máximo (400MB)
- ✅ Deve validar magic bytes (assinatura do arquivo)
- ✅ Deve validar nome do arquivo (prevenir path traversal)
- ✅ Deve validar extensão do arquivo
- ✅ Deve salvar vídeo no storage
- ✅ Deve retornar URL do vídeo salvo
- ✅ Deve permitir apenas professor ou ADMIN

**Endpoint**: `POST /api/files/upload/video`

**Request**: `multipart/form-data`
- `file`: Arquivo de vídeo
- `sessionId`: ID da sessão (opcional)
- `nomeArquivo`: Nome do arquivo

---

#### US-039: Upload de Documento
**Como** um professor ou administrador  
**Eu quero** fazer upload de documento  
**Para que** eu possa disponibilizar material de apoio

**Critérios de Aceite**:
- ✅ Deve aceitar apenas documentos (PDF, DOC, DOCX)
- ✅ Deve validar tamanho máximo (400MB)
- ✅ Deve validar magic bytes (assinatura do arquivo)
- ✅ Deve validar nome do arquivo (prevenir path traversal)
- ✅ Deve validar extensão do arquivo
- ✅ Deve salvar documento no storage
- ✅ Deve retornar URL do documento salvo
- ✅ Deve permitir apenas professor ou ADMIN

**Endpoint**: `POST /api/files/upload/document`

---

#### US-040: Upload de Imagem
**Como** um professor ou administrador  
**Eu quero** fazer upload de imagem  
**Para que** eu possa disponibilizar imagens no curso

**Critérios de Aceite**:
- ✅ Deve aceitar apenas imagens (JPEG, PNG, GIF)
- ✅ Deve validar tamanho máximo (400MB)
- ✅ Deve validar magic bytes (assinatura do arquivo)
- ✅ Deve validar nome do arquivo (prevenir path traversal)
- ✅ Deve validar extensão do arquivo
- ✅ Deve salvar imagem no storage
- ✅ Deve retornar URL da imagem salva
- ✅ Deve permitir apenas professor ou ADMIN

**Endpoint**: `POST /api/files/upload/image`

---

#### US-041: Upload de Apresentação
**Como** um professor ou administrador  
**Eu quero** fazer upload de apresentação  
**Para que** eu possa disponibilizar slides no curso

**Critérios de Aceite**:
- ✅ Deve aceitar apenas apresentações (PPT, PPTX)
- ✅ Deve validar tamanho máximo (400MB)
- ✅ Deve validar magic bytes (assinatura do arquivo)
- ✅ Deve validar nome do arquivo (prevenir path traversal)
- ✅ Deve validar extensão do arquivo
- ✅ Deve salvar apresentação no storage
- ✅ Deve retornar URL da apresentação salva
- ✅ Deve permitir apenas professor ou ADMIN

**Endpoint**: `POST /api/files/upload/presentation`

---

#### US-042: Servir Arquivo Estático
**Como** um cliente  
**Eu quero** acessar arquivos estáticos  
**Para que** eu possa visualizar imagens, vídeos, documentos

**Critérios de Aceite**:
- ✅ Deve aceitar URL assinada (expires + signature)
- ✅ Deve validar assinatura HMAC SHA-256
- ✅ Deve verificar expiração da URL
- ✅ Deve retornar arquivo com Content-Type correto
- ✅ Deve retornar erro 403 se URL inválida ou expirada
- ✅ Deve retornar erro 404 se arquivo não encontrado
- ✅ Não deve exigir autenticação (se URL assinada válida)

**Endpoint**: `GET /files/**`

**URL Assinada**:
```
GET /files/videos/20250929165951_eeced678.mp4?expires=1234567890&signature=abc123...
```

---

## 🔌 Endpoints da API

### Autenticação (`/api/auth`)

| Método | Endpoint | Descrição | Autenticação | Roles |
|--------|----------|-----------|--------------|-------|
| POST | `/api/auth/login` | Fazer login | Não | - |
| POST | `/api/auth/register` | Cadastrar usuário | Não | - |
| GET | `/api/auth/me` | Obter perfil do usuário logado | Sim | - |
| GET | `/api/auth/test` | Teste de autenticação | Não | - |
| POST | `/api/auth/forgot-password` | Solicitar reset de senha | Não | - |
| POST | `/api/auth/reset-password` | Resetar senha | Não | - |
| GET | `/api/auth/validate-reset-token` | Validar token de reset | Não | - |
| POST | `/api/auth/cleanup-expired-tokens` | Limpar tokens expirados | Sim | ADMIN |
| POST | `/api/auth/validate-password` | Validar senha | Não | - |
| GET | `/api/auth/password-criteria` | Obter critérios de senha | Não | - |

### Usuários (`/api/users`)

| Método | Endpoint | Descrição | Autenticação | Roles |
|--------|----------|-----------|--------------|-------|
| GET | `/api/users` | Listar usuários (paginado) | Sim | ADMIN |
| GET | `/api/users/{id}` | Buscar usuário por ID | Sim | ADMIN |
| POST | `/api/users` | Criar usuário | Sim | ADMIN |
| POST | `/api/users/public` | Cadastrar aluno (público) | Não | - |
| PUT | `/api/users/{id}` | Atualizar usuário | Sim | ADMIN |
| DELETE | `/api/users/{id}` | Deletar usuário | Sim | ADMIN |
| PATCH | `/api/users/{id}/toggle-status` | Ativar/Desativar usuário | Sim | ADMIN |
| PATCH | `/api/users/{id}/change-password` | Alterar senha | Sim | ADMIN |
| POST | `/api/users/{id}/roles` | Atualizar roles | Sim | ADMIN |

### Cursos (`/api/courses`)

| Método | Endpoint | Descrição | Autenticação | Roles |
|--------|----------|-----------|--------------|-------|
| GET | `/api/courses` | Listar todos os cursos | Sim | PROFESSOR, ADMIN |
| GET | `/api/courses/public` | Listar cursos públicos | Não | - |
| GET | `/api/courses/private` | Listar cursos privados | Sim | ALUNO, PROFESSOR, ADMIN |
| GET | `/api/courses/{id}` | Buscar curso por ID | Condicional | - |
| POST | `/api/courses` | Criar curso | Sim | PROFESSOR, ADMIN |
| PUT | `/api/courses/{id}` | Atualizar curso | Sim | PROFESSOR, ADMIN |
| DELETE | `/api/courses/{id}` | Deletar curso | Sim | PROFESSOR, ADMIN |
| PATCH | `/api/courses/{id}/publish` | Publicar/Arquivar curso | Sim | PROFESSOR, ADMIN |
| POST | `/api/courses/{id}/image` | Upload de imagem do curso | Sim | PROFESSOR, ADMIN |

### Aulas/Vídeos (`/api/videos`)

| Método | Endpoint | Descrição | Autenticação | Roles |
|--------|----------|-----------|--------------|-------|
| GET | `/api/videos/course/{courseId}` | Listar aulas de um curso | Sim | ALUNO, PROFESSOR, ADMIN |
| GET | `/api/videos/course/{courseId}/progress` | Ver progresso do curso | Sim | ALUNO, PROFESSOR, ADMIN |
| GET | `/api/videos/course/{courseId}/lessons-with-progress` | Listar aulas com progresso | Sim | ALUNO, PROFESSOR, ADMIN |
| GET | `/api/videos/{lessonId}` | Buscar aula por ID | Sim | ALUNO, PROFESSOR, ADMIN |
| GET | `/api/videos/{lessonId}/play` | Obter URL de reprodução | Sim | ALUNO, PROFESSOR, ADMIN |
| GET | `/api/videos/stream/**` | Stream de vídeo | Condicional | - |
| POST | `/api/videos` | Criar aula | Sim | PROFESSOR, ADMIN |
| POST | `/api/videos/upload` | Upload de vídeo | Sim | PROFESSOR, ADMIN |
| POST | `/api/videos/upload-url` | Obter URL de upload | Sim | PROFESSOR, ADMIN |
| PUT | `/api/videos/{lessonId}` | Atualizar aula | Sim | PROFESSOR, ADMIN |
| DELETE | `/api/videos/{lessonId}` | Deletar aula | Sim | PROFESSOR, ADMIN |
| GET | `/api/videos/test-auth` | Teste de autenticação | Sim | ALUNO, PROFESSOR, ADMIN |
| GET | `/api/videos/test-stream/{videoKey}` | Teste de stream | Sim | ALUNO, PROFESSOR, ADMIN |

### Matrículas (`/api/enrollments`)

| Método | Endpoint | Descrição | Autenticação | Roles |
|--------|----------|-----------|--------------|-------|
| GET | `/api/enrollments/me` | Listar minhas matrículas | Sim | ALUNO |
| GET | `/api/enrollments/course/{courseId}` | Listar matrículas de um curso | Sim | PROFESSOR, ADMIN |
| POST | `/api/enrollments` | Matricular-se em curso | Sim | ALUNO |
| POST | `/api/enrollments/batch` | Matricular alunos em lote | Sim | PROFESSOR, ADMIN |
| PUT | `/api/enrollments/{id}` | Atualizar matrícula | Sim | PROFESSOR, ADMIN |
| DELETE | `/api/enrollments/{id}` | Cancelar matrícula | Sim | PROFESSOR, ADMIN |
| PUT | `/api/enrollments/{id}/progress/lessons/{lessonId}` | Atualizar progresso da aula | Sim | ALUNO |

### Certificados (`/api/certificates`)

| Método | Endpoint | Descrição | Autenticação | Roles |
|--------|----------|-----------|--------------|-------|
| POST | `/api/certificates/issue` | Emitir certificado | Sim | PROFESSOR, ADMIN |
| GET | `/api/certificates/verify` | Verificar certificado | Não | - |
| GET | `/api/certificates/{code}/download` | Baixar certificado | Não | - |

### Sessões de Curso (`/api/course-sessions`)

| Método | Endpoint | Descrição | Autenticação | Roles |
|--------|----------|-----------|--------------|-------|
| GET | `/api/course-sessions/course/{courseId}` | Listar sessões de um curso | Condicional | - |
| GET | `/api/course-sessions/{id}` | Buscar sessão por ID | Condicional | - |
| POST | `/api/course-sessions` | Criar sessão | Sim | PROFESSOR, ADMIN |
| PUT | `/api/course-sessions/{id}` | Atualizar sessão | Sim | PROFESSOR, ADMIN |
| DELETE | `/api/course-sessions/{id}` | Deletar sessão | Sim | PROFESSOR, ADMIN |
| PATCH | `/api/course-sessions/{id}/toggle-status` | Ativar/Desativar sessão | Sim | PROFESSOR, ADMIN |

### Upload de Arquivos (`/api/files`)

| Método | Endpoint | Descrição | Autenticação | Roles |
|--------|----------|-----------|--------------|-------|
| POST | `/api/files/upload/video` | Upload de vídeo | Sim | PROFESSOR, ADMIN |
| POST | `/api/files/upload/document` | Upload de documento | Sim | PROFESSOR, ADMIN |
| POST | `/api/files/upload/image` | Upload de imagem | Sim | PROFESSOR, ADMIN |
| POST | `/api/files/upload/presentation` | Upload de apresentação | Sim | PROFESSOR, ADMIN |

### Arquivos Estáticos (`/files`)

| Método | Endpoint | Descrição | Autenticação | Roles |
|--------|----------|-----------|--------------|-------|
| GET | `/files/**` | Servir arquivo estático | Condicional | - |

---

## 📐 Regras de Negócio

### 1. Autenticação e Autorização

1. **Login**:
   - Aceita email ou CPF como identificador
   - Valida senha usando BCrypt
   - Verifica se usuário está ativo
   - Gera token JWT com expiração de 60 minutos
   - Gera refresh token com expiração de 7 dias
   - Registra log de login com IP e sessão
   - Aplica rate limiting (5 tentativas/minuto por IP)

2. **Cadastro**:
   - Email e CPF devem ser únicos
   - Senha deve atender critérios de segurança
   - Usuários públicos são criados com role ALUNO
   - Senha é criptografada com BCrypt

3. **Autorização**:
   - ADMIN: Acesso total ao sistema
   - PROFESSOR: Pode criar e gerenciar cursos, sessões, aulas, matrículas
   - ALUNO: Pode se matricular, assistir aulas, ver progresso

### 2. Cursos

1. **Criação**:
   - Cursos são criados com status DRAFT por padrão
   - Cursos são associados ao professor logado
   - Título é obrigatório
   - Carga horária deve ser positiva

2. **Visibilidade**:
   - **PUBLICO**: Qualquer um pode ver (se publicado)
   - **PRIVADO**: Apenas matriculados, professor e ADMIN podem ver
   - **AMBOS**: Aparece em listagens públicas e privadas

3. **Status**:
   - **DRAFT**: Apenas professor dono e ADMIN podem ver
   - **PUBLISHED**: Disponível conforme visibilidade
   - **ARCHIVED**: Apenas professor dono e ADMIN podem ver

4. **Acesso**:
   - Cursos públicos: Qualquer um pode ver (se publicado)
   - Cursos privados: Apenas matriculados, professor e ADMIN podem ver
   - Cursos em rascunho: Apenas professor dono e ADMIN podem ver
   - Cursos arquivados: Apenas professor dono e ADMIN podem ver

### 3. Aulas

1. **Criação**:
   - Aulas são criadas com published=false por padrão
   - Ordem deve ser positiva
   - Aula deve pertencer a um curso

2. **Acesso**:
   - Apenas matriculados, professor dono e ADMIN podem acessar
   - Verifica matrícula no curso
   - Verifica status da matrícula (IN_PROGRESS)

3. **Desbloqueio Sequencial**:
   - Aulas são desbloqueadas sequencialmente
   - Aula N só é desbloqueada se aula N-1 estiver concluída
   - Primeira aula (ordem=1) sempre desbloqueada

4. **Streaming**:
   - URLs assinadas com expiração de 1 hora
   - Assinatura HMAC SHA-256
   - Validação de assinatura e expiração
   - Suporte a range requests (streaming)

### 4. Matrículas

1. **Criação**:
   - Apenas alunos podem se matricular
   - Verifica se já está matriculado
   - Cria matrícula com status IN_PROGRESS
   - Registra data de início

2. **Status**:
   - **IN_PROGRESS**: Em andamento
   - **COMPLETED**: Concluído (todas as aulas completadas)
   - **CANCELLED**: Cancelado

3. **Conclusão**:
   - Curso é marcado como concluído automaticamente quando todas as aulas forem completadas
   - Registra data de conclusão
   - Permite emissão de certificado

### 5. Progresso

1. **Atualização**:
   - Apenas o próprio aluno pode atualizar seu progresso
   - Verifica matrícula no curso
   - Verifica aula pertence ao curso
   - Verifica desbloqueio sequencial
   - Atualiza segundos assistidos
   - Marca aula como concluída
   - Captura IP do cliente
   - Registra duração da sessão
   - Registra log de acesso (PLAY, COMPLETE)

2. **Sessão**:
   - Registra início da sessão (sessionStartedAt)
   - Calcula duração da sessão (sessionDurationSeconds)
   - Registra IP do cliente
   - Registra ação (VIEW, PLAY, PAUSE, COMPLETE)

### 6. Certificados

1. **Emissão**:
   - Apenas professor dono ou ADMIN podem emitir
   - Verifica matrícula concluída
   - Gera código único do certificado
   - Gera PDF do certificado
   - Salva certificado no banco

2. **Verificação**:
   - Aceita CPF e código do certificado
   - Valida certificado existe
   - Retorna informações do certificado
   - Não exige autenticação

3. **Download**:
   - Aceita código do certificado
   - Retorna PDF do certificado
   - Não exige autenticação

### 7. Upload de Arquivos

1. **Validação**:
   - Valida tipo de arquivo (Content-Type)
   - Valida extensão do arquivo
   - Valida magic bytes (assinatura do arquivo)
   - Valida nome do arquivo (prevenir path traversal)
   - Valida tamanho máximo (400MB)

2. **Tipos Permitidos**:
   - **Vídeos**: MP4, AVI, MOV, WMV
   - **Documentos**: PDF, DOC, DOCX
   - **Imagens**: JPEG, PNG, GIF
   - **Apresentações**: PPT, PPTX

3. **Storage**:
   - Arquivos são salvos no storage local
   - Gera nome único para o arquivo
   - Retorna chave do arquivo (fileKey)
   - URLs assinadas para acesso seguro

### 8. Sessões de Curso

1. **Criação**:
   - Apenas professor dono ou ADMIN podem criar
   - Sessões são criadas com ativo=true por padrão
   - Ordem deve ser positiva
   - Sessão deve pertencer a um curso

2. **Ativação/Desativação**:
   - Apenas professor dono ou ADMIN podem alterar
   - Sessões inativas não aparecem em listagens
   - Sessões ativas aparecem ordenadas por ordem

---

## 🔒 Validações e Segurança

### 1. Validação de Dados

1. **Usuário**:
   - Nome: Obrigatório, máximo 100 caracteres
   - Email: Obrigatório, válido, único, máximo 100 caracteres
   - CPF: Obrigatório, 11 dígitos, único
   - Senha: Obrigatória, conforme critérios de segurança

2. **Curso**:
   - Título: Obrigatório, máximo 200 caracteres
   - Descrição: Opcional, TEXT
   - Carga horária: Obrigatória, positiva
   - Visibilidade: Obrigatória, enum (PUBLICO, PRIVADO, AMBOS)
   - Status: Obrigatório, enum (DRAFT, PUBLISHED, ARCHIVED)

3. **Aula**:
   - Título: Obrigatório, máximo 200 caracteres
   - Descrição: Opcional, TEXT
   - Ordem: Obrigatória, positiva
   - Duração: Obrigatória, zero ou positiva
   - Published: Boolean, padrão false

4. **Matrícula**:
   - Curso: Obrigatório, deve existir
   - Aluno: Obrigatório, deve existir
   - Status: Obrigatório, enum (IN_PROGRESS, COMPLETED, CANCELLED)

### 2. Segurança

1. **Autenticação JWT**:
   - Algoritmo: HS256 (HMAC SHA-256)
   - Expiração: 60 minutos (configurável)
   - Refresh Token: 7 dias (configurável)
   - Header: Authorization: Bearer {token}

2. **URLs Assinadas**:
   - Algoritmo: HMAC SHA-256
   - Expiração: 1 hora (3600 segundos)
   - Formato: {baseUrl}?expires={timestamp}&signature={hmac}
   - Validação: Comparação em tempo constante (evita timing attacks)

3. **Rate Limiting**:
   - Endpoint: /api/auth/login
   - Limite: 5 tentativas por minuto por IP
   - Resposta: 429 Too Many Requests

4. **Validação de Arquivos**:
   - Magic Bytes: Valida assinatura do arquivo
   - Extensão: Valida extensão do arquivo
   - Content-Type: Valida tipo MIME
   - Nome: Previne path traversal
   - Tamanho: Máximo 400MB

5. **Criptografia**:
   - Senhas: BCrypt (10 rounds)
   - Tokens: JWT (HS256)
   - URLs Assinadas: HMAC SHA-256

6. **Logging**:
   - Login/Logout: IP, sessão, timestamp
   - Acesso a Aulas: IP, ação, duração, timestamp
   - Progresso: IP, segundos assistidos, duração da sessão
   - Erros: Mensagens genéricas (não expõe detalhes)

7. **CORS**:
   - Desenvolvimento: Permite localhost e IPs locais
   - Produção: Apenas domínios específicos
   - Métodos: GET, POST, PUT, PATCH, DELETE, OPTIONS
   - Headers: Authorization, Content-Type, X-Requested-With, Accept, Origin
   - Credentials: true

8. **Headers de Segurança**:
   - Content-Security-Policy: Política de segurança de conteúdo
   - X-Frame-Options: DENY (previne clickjacking)
   - X-XSS-Protection: ENABLED (proteção XSS)

9. **Validação de Senha**:
   - Mínimo 8 caracteres
   - Máximo 15 caracteres
   - Pelo menos 1 letra maiúscula (A-Z)
   - Pelo menos 1 letra minúscula (a-z)
   - Pelo menos 1 número (0-9)
   - Pelo menos 1 caractere especial (!@#$%^&*()_+-=[]{}|;':\",./<>?)
   - Não pode ter números repetidos em sequência (ex: 111, 222)
   - Não pode ter sequências numéricas comuns (ex: 123, 456, 789)

---

## 🔄 Fluxos Principais

### 1. Fluxo de Login

1. Usuário envia email/CPF e senha
2. Sistema valida credenciais
3. Sistema verifica se usuário está ativo
4. Sistema gera token JWT
5. Sistema gera refresh token
6. Sistema registra log de login (IP, sessão)
7. Sistema retorna token, refresh token e dados do usuário

### 2. Fluxo de Cadastro

1. Usuário envia dados (nome, email, CPF, senha)
2. Sistema valida email único
3. Sistema valida CPF único
4. Sistema valida senha conforme critérios
5. Sistema criptografa senha com BCrypt
6. Sistema cria usuário com role ALUNO
7. Sistema retorna dados do usuário (sem senha)

### 3. Fluxo de Criação de Curso

1. Professor/ADMIN envia dados do curso
2. Sistema valida dados de entrada
3. Sistema associa curso ao professor logado
4. Sistema cria curso com status DRAFT
5. Sistema retorna curso criado com ID

### 4. Fluxo de Upload de Vídeo

1. Professor/ADMIN envia arquivo de vídeo
2. Sistema valida tipo de arquivo (Content-Type, extensão, magic bytes)
3. Sistema valida tamanho máximo (400MB)
4. Sistema valida nome do arquivo (prevenir path traversal)
5. Sistema salva vídeo no storage
6. Sistema cria aula com videoKey
7. Sistema retorna aula criada com URL do vídeo

### 5. Fluxo de Matrícula

1. Aluno solicita matrícula em curso
2. Sistema verifica se curso existe
3. Sistema verifica se já está matriculado
4. Sistema cria matrícula com status IN_PROGRESS
5. Sistema registra data de início
6. Sistema retorna matrícula criada

### 6. Fluxo de Reprodução de Vídeo

1. Aluno solicita URL de reprodução da aula
2. Sistema verifica acesso ao curso (matrícula, professor, ADMIN)
3. Sistema gera URL assinada com expiração de 1 hora
4. Sistema registra log de acesso (PLAY)
5. Sistema retorna URL assinada
6. Player de vídeo acessa URL assinada
7. Sistema valida assinatura e expiração
8. Sistema retorna vídeo com headers corretos

### 7. Fluxo de Atualização de Progresso

1. Aluno atualiza progresso da aula
2. Sistema verifica matrícula no curso
3. Sistema verifica aula pertence ao curso
4. Sistema verifica desbloqueio sequencial
5. Sistema atualiza segundos assistidos
6. Sistema marca aula como concluída (se aplicável)
7. Sistema captura IP do cliente
8. Sistema registra duração da sessão
9. Sistema registra log de acesso (PLAY, COMPLETE)
10. Sistema verifica se todas as aulas foram completadas
11. Sistema marca curso como concluído (se aplicável)
12. Sistema retorna progresso atualizado

### 8. Fluxo de Emissão de Certificado

1. Professor/ADMIN solicita emissão de certificado
2. Sistema verifica matrícula concluída
3. Sistema gera código único do certificado
4. Sistema gera PDF do certificado
5. Sistema salva certificado no banco
6. Sistema retorna certificado com código

### 9. Fluxo de Recuperação de Senha

1. Usuário solicita reset de senha
2. Sistema verifica se email existe
3. Sistema gera token único e seguro
4. Sistema envia email com link de reset
5. Sistema registra token no banco com expiração de 30 minutos
6. Usuário acessa link de reset
7. Sistema valida token
8. Sistema valida nova senha conforme critérios
9. Sistema atualiza senha do usuário
10. Sistema invalida token
11. Sistema registra log de reset

---

## 📝 Notas Adicionais

### Swagger UI

- **Desenvolvimento**: Disponível em `http://localhost:8080/swagger-ui.html`
- **Produção**: Desabilitado por padrão
- **Acesso**: 
  - Desenvolvimento: Público
  - Produção: Apenas PROFESSOR e ADMIN (se habilitado)

### Logging

- **Nível**: INFO (produção), DEBUG (desenvolvimento)
- **Logs de Acesso**: IP, ação, duração, timestamp
- **Logs de Erro**: Mensagens genéricas (não expõe detalhes)
- **Logs de Auditoria**: Login, logout, ações importantes

### Performance

- **Paginação**: Endpoints de listagem suportam paginação
- **Cache**: URLs assinadas têm cache de 1 hora
- **Streaming**: Suporte a range requests para vídeos
- **Índices**: Banco de dados possui índices para consultas frequentes

### Segurança

- **HTTPS**: Recomendado em produção
- **CORS**: Configurado por ambiente (dev/prod)
- **Rate Limiting**: Aplicado em endpoint de login
- **Validação**: Magic bytes, extensão, Content-Type, nome de arquivo
- **Logging**: IP, sessão, ações importantes

### Backup

- **Banco de Dados**: Recomenda-se backup regular
- **Arquivos**: Recomenda-se backup do storage
- **Logs**: Recomenda-se retenção de logs por período determinado

---

## 🎯 Conclusão

Esta documentação cobre todas as funcionalidades, regras de negócio, validações, segurança e fluxos principais do backend da Plataforma E2E Treinamentos. Para mais detalhes sobre endpoints específicos, consulte a documentação do Swagger UI.

**Última atualização**: 2025-01-11

