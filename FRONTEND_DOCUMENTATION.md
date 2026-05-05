# Documentação Completa do Front End - AutoVagas

## 1. Visão Geral da Arquitetura

A plataforma **AutoVagas** é uma aplicação web moderna construída com:

- **React 18.3.1** com TypeScript
- **Vite** como bundler e dev server
- **Tailwind CSS** para estilização
- **shadcn/ui** para componentes base
- **React Router DOM v6** para roteamento
- **Zustand** para gerenciamento de estado global
- **Framer Motion** para animações
- **Lucide React** para ícones
- **Axios** para requisições HTTP

A arquitetura segue uma estrutura modular com separação clara entre páginas, componentes, serviços, stores e hooks.

---

## 2. Estrutura de Pastas

```
src/
├── pages/           # Páginas completas (views)
├── components/      # Componentes reutilizáveis
├── hooks/           # Custom React hooks
├── services/        # Lógica de negócio e APIs
├── store/           # Estado global (Zustand)
├── types/           # Interfaces e tipos TypeScript
├── routes/          # Configuração de rotas
├── utils/           # Utilitários (guards, helpers)
├── App.tsx          # Componente raiz
└── main.tsx         # Ponto de entrada
```

---

## 3. Sistema de Autenticação e Perfis

### 3.1 Tipos de Usuário

O sistema suporta três perfis distintos:

- **Candidato** (`candidate`) - Usuário padrão que busca vagas
- **Empresa** (`company`) - Recrutadores e gestores de RH
- **Administrador** (`admin`) - Gestão da plataforma

### 3.2 Páginas de Autenticação

#### Login (`/src/pages/Login.tsx`)
- Formulário de email e senha
- Opção "Lembrar-me"
- Recuperação de senha (link placeholder)
- **Modo Administrador**: toggle para login como admin
- Redirecionamento automático para `/dashboard` (usuário) ou `/admin` (admin)

#### Signup (`/src/pages/Signup.tsx`)
- Cadastro em 4 etapas via Stepper:
  1. **BasicInfo** - Dados pessoais e conta
  2. **ProfessionalProfile** - Experiência e habilidades
  3. **Documents** - Upload de currículo e documentos
  4. **Preferences** - Preferências de trabalho e vagas
- **Modo Demo**: dados pré-preenchidos para demonstração
- Animações de transição entre etapas

### 3.3 Profile (`/src/pages/Profile.tsx`)
- Construtor de perfil multi-etapas
- Sugestões de IA para melhorar o perfil
- Seletor de habilidades (skills)
- Expectativa salarial (range mín/máx)
- Importação de currículo

---

## 4. Dashboard do Candidato

### Dashboard Principal (`/src/pages/Dashboard.tsx`)
Interface central do candidato com tabs:

1. **Visão Geral** - Resumo das atividades e estatísticas
2. **Aplicações** - Histórico de candidaturas
3. **Cursos** - Cursos em andamento e recomendados
4. **Documentos** - Gerenciamento de currículos
5. **Assinaturas** - Gerenciamento de planos

#### Componentes do Dashboard:

- **AutoApplyCard** (`/src/components/dashboard/AutoApplyCard.tsx`)
  - Toggle para ativar/desativar bot de auto-aplicação
  - Links rápidos para Atividade e Painel do Robô
  - Versão compacta para mobile
  - Status com contador de aplicações diárias

- **SubscriptionCard** (`/src/components/dashboard/SubscriptionCard.tsx`)
  - Visualização do plano atual
  - Integração com Stripe para checkout
  - Lista de features por plano
  - Toggle de cobrança mensal/anual

- **ScraperControl** (`/src/components/dashboard/ScraperControl.tsx`)
  - Controle do bot de scraping
  - Estatísticas de vagas coletadas

- **PlatformLoginModal** (`/src/components/dashboard/PlatformLoginModal.tsx`)
  - Conexão com plataformas de vagas via OAuth/credenciais

---

## 5. Funcionalidades de IA

### 5.1 Chat com Assistente IA (`/src/pages/Chat.tsx`)
- Interface de chat com assistente virtual
- Integração com OpenAI GPT-4
- Histórico de conversas
- Sugestões rápidas de perguntas

### 5.2 Simulação de Entrevista (`/src/pages/InterviewChat.tsx`)
- Prática de entrevistas com IA
- Seleção de:
  - Tipo de entrevista (técnica, comportamental, etc.)
  - Cargo/posição desejada
  - Empresa (simulada)
  - Nível de dificuldade
- Sessão de perguntas e respostas
- Scoring e feedback da IA
- Persistência em localStorage

Serviço: `/src/services/interviewAI.service.ts`

### 5.3 Matchmaking de Vagas (`/src/pages/Matchmaking.tsx`)
- Sistema de matching estilo "cartão"
- Swipe left/right para vagas
- Algoritmo de compatibilidade por skills
- Histórico de matches
- Estatísticas de aceitação

### 5.4 Sugestões Personalizadas (`/src/pages/Suggestions.tsx`)
Recomendações baseadas no perfil:
- **Cursos** - Com links e descontos
- **Livros** - Recursos de aprendizado
- **Certificações** - Certificações relevantes
- **Habilidades** - Skills a desenvolver

Filtros por categoria, busca por texto, upload de CV para análise.

---

## 6. Gerenciamento de Documentos

Serviço: `/src/services/document.service.ts`

Funcionalidades:
- **Salvar currículo** - Upload e armazenamento
- **Melhoria com IA** - Sugestões de otimização
- **Conversão PDF** - Extrair texto de PDFs
- **Análise ATS** - Verificar compatibilidade com sistemas de tracking

---

## 7. Plataformas de Vagas e Conexões

Serviço: `/src/services/platformAuth.service.ts`

Suporte a múltiplas plataformas:
- LinkedIn (OAuth)
- InfoJobs
- Catho
- Indeed
- Vagas.com

Funcionalidades:
- Conexão via OAuth ou credenciais
- Sincronização de vagas
- Auto-aplicação em múltiplas plataformas
- Persistência em localStorage

---

## 8. Sistema de Cursos e Aprendizado

### 8.1 Serviço de Cursos (`/src/services/CourseService.ts`)
CRUD completo com localStorage:
- `getAllCourses()` - Listar todos
- `getCourseById(id)` - Buscar por ID
- `addCourse(data)` - Criar curso
- `updateCourse(id, data)` - Atualizar
- `deleteCourse(id)` - Remover
- `getRecommendedCourses(skills, jobTitle)` - Recomendação baseada em perfil

### 8.2 Páginas de Cursos

#### CourseDetails (`/src/pages/CourseDetails.tsx`)
- Visualização detalhada do curso
- Módulos expansíveis/colapsáveis
- Progresso do aluno
- Informações do instrutor
- Pré-requisitos e habilidades
- Certificado disponível/conquistado

#### CoursePlayer (`/src/pages/CoursePlayer.tsx`)
Player de vídeo completo:
- Controles customizados (play/pause, volume, fullscreen)
- Barra de progresso interativa
- Navegação por módulos e aulas
- Transcrição de vídeo
- Download de materiais
- Marcar aula como concluída
- Velocidade de reprodução (0.5x - 2x)
- Sidebar responsiva (mobile/desktop)

---

## 9. Desenvolvimento de Carreira

### 9.1 SkillDevelopment (`/src/pages/SkillDevelopment.tsx`)
Dashboard de desenvolvimento:
- Árvore de habilidades
- Progresso por skill
- Cursos recomendados
- Ações sugeridas

### 9.2 CareerGoals (`/src/pages/CareerGoals.tsx`)
Gestão de objetivos de carreira:
- Definição de metas
- Milestones e marcos
- Timeline salarial
- Progress tracking

---

## 10. Atividades e Scraping

### Activity (`/src/pages/Activity.tsx`)
- Log em tempo real de auto-aplicações
- Estatísticas de candidaturas
- Interface de aplicação manual
- Status das aplicações enviadas

### ScraperDashboard (`/src/pages/ScraperDashboard.tsx`)
Painel do bot de scraping:
- Estatísticas de vagas coletadas
- Distribuição por plataforma
- Vagas recentes encontradas
- Status dos scrapers

---

## 11. Sistema de Pagamentos

### Stripe Integration (`/src/services/StripeService.ts`)
- Checkout de planos via Stripe
- Atualização automática de plano após pagamento
- Gestão de créditos

### CheckoutSuccess (`/src/pages/CheckoutSuccess.tsx`)
- Verificação automática de status de pagamento
- Atualização do perfil com novo plano
- Estados: loading, success, error
- Redirecionamento para dashboard

### Planos Disponíveis (`/src/types/auth.ts`)
- **Basic** - 10 créditos, auto-aplicação via extensão
- **Plus** - 100 créditos, mais features
- **Premium** - 1000 créditos, acesso total

---

## 12. Área da Empresa (Recrutador)

### 12.1 CompanyDashboard (`/src/pages/CompanyDashboard.tsx`)
Painel principal da empresa:
- Publicação de vagas
- Busca de candidatos
- Analytics de recrutamento
- Talent pool

### 12.2 TalentCRM (`/src/pages/company/TalentCRM.tsx`)
Gestão de pipeline de candidatos:
- Kanban de estágios do processo
- Pool de talentos
- Busca avançada
- Filtros por habilidades

### 12.3 AdmissionSystem (`/src/pages/company/AdmissionSystem.tsx`)
Fluxo de admissão digital:
- Etapas customizáveis do processo
- Upload de documentos
- Status do candidato

### 12.4 DigitalSignature (`/src/pages/company/DigitalSignature.tsx`)
Gestão de assinaturas digitais:
- Contratos e documentos HR
- Status de assinatura
- Envio para candidatos

### 12.5 CompanyChat (`/src/pages/CompanyChat.tsx`)
- Comunicação com candidatos
- Histórico de mensagens

---

## 13. Área Administrativa

### AdminDashboard (`/src/pages/admin/AdminDashboard.tsx`)
Painel de controle administrativo:
- **Gerenciamento de Usuários** - CRUD de usuários
- **Analytics da Plataforma** - Estatísticas gerais
- **Monitoramento do Sistema** - Status de serviços
- **Gerenciamento de Cursos** - CRUD de cursos
- **Gerenciamento de Assinaturas** - Planos e pagamentos

### Componentes Admin:
- **AdminLayout** (`/src/components/admin/AdminLayout.tsx`) - Layout com sidebar
- **AdminSidebar** (`/src/components/admin/AdminSidebar.tsx`) - Navegação lateral
- **AdminHeader** (`/src/components/admin/AdminHeader.tsx`) - Header admin
- **AdminRoute** (`/src/components/admin/AdminRoute.tsx`) - Guard de rota admin
- **UserFormModal** - Modal de criação/edição de usuários
- **CourseForm** - Formulário de cursos
- **SubscriptionFormModal** - Modal de planos

---

## 14. Configurações e Preferências

### Settings (`/src/pages/Settings.tsx`)
Página de configurações com abas:

1. **ProfileSettings** (`/src/components/settings/ProfileSettings.tsx`)
   - Edição de dados pessoais
   - Validação de campos
   - Upload de foto

2. **NotificationSettings** (`/src/components/settings/NotificationSettings.tsx`)
   - Preferências de notificação por email/push
   - Frequência de alertas

3. **PrivacySettings** (`/src/components/settings/PrivacySettings.tsx`)
   - Visibilidade do perfil
   - Compartilhamento de dados

4. **AccountSettings** (`/src/components/settings/SecuritySettings.tsx`)
   - Alteração de senha
   - Autenticação de dois fatores
   - Exclusão de conta

5. **BillingSettings** (`/src/components/settings/BillingSettings.tsx`)
   - Histórico de pagamentos
   - Faturas
   - Atualização de cartão

---

## 15. Sistema de Roteamento

### Configuração Principal (`/src/routes/index.tsx`)

Rotas públicas:
- `/` - Landing page
- `/login` - Login
- `/signup` - Cadastro

Rotas do candidato (protegidas):
- `/dashboard` - Dashboard principal
- `/profile` - Perfil
- `/settings` - Configurações
- `/activity` - Atividades
- `/chat` - Chat com IA
- `/interview-chat` - Simulação de entrevista
- `/matchmaking` - Matching de vagas
- `/skill-development` - Desenvolvimento
- `/career-goals` - Objetivos de carreira
- `/suggestions` - Sugestões personalizadas
- `/course/:courseId` - Detalhes do curso
- `/course/:courseId/watch` - Player do curso
- `/checkout/success` - Confirmação de pagamento

Rotas da empresa (protegidas):
- `/company/dashboard` - Dashboard empresa
- `/company/talent-crm` - CRM de talentos
- `/company/admission` - Sistema de admissão
- `/company/signatures` - Assinaturas digitais
- `/company/chat` - Chat com candidatos

Rotas admin (protegidas):
- `/admin/dashboard` - Dashboard admin

### Guards (`/src/utils/routeGuards.tsx`)
- `RoleBasedRoute` - Verificação de permissões por papel
- Redirecionamento baseado no role do usuário

---

## 16. Gerenciamento de Estado (Zustand)

### Auth Store (`/src/store/auth.ts`)
Estado de autenticação:
- `user` - Dados do usuário logado
- `isAuthenticated` - Status de auth
- `isAdmin` - Flag de administrador
- `currentStep` - Etapa atual do signup
- `steps` - Configuração do stepper
- `login(credentials)` - Autenticação
- `logout()` - Logout
- `updateProfile(data)` - Atualizar dados
- `setMockProfile()` - Perfil demo
- `setAdminProfile()` - Perfil admin demo

### Platform Store (`/src/store/platform.ts`)
Estado de conexões com plataformas:
- Conexões ativas (LinkedIn, InfoJobs, etc.)
- Status de sincronização
- Credenciais salvas

### Chat Store (`/src/store/chat.ts`)
Estado do chat:
- Mensagens atuais
- Histórico de conversas
- Status de digitação da IA

### Settings Store (`/src/store/settings.ts`)
Preferências do usuário:
- Tema (dark/light)
- Notificações
- Idioma

---

## 17. Hooks Personalizados

### useAuth (`/src/hooks/useAuth.ts`)
- Verificação de autenticação
- Dados do usuário atual
- Helpers de permissão

### useRoleBasedRedirect (`/src/hooks/useRoleBasedRedirect.ts`)
- Redirecionamento baseado no papel do usuário
- Lógica de "fallback" de rotas

### usePlatformConnections (`/src/hooks/usePlatformConnections.ts`)
- Gerenciamento de conexões com plataformas
- Status de sincronização

### useToast (`/src/hooks/useToast.ts`)
- Sistema de notificações toast
- Sucesso, erro, warning, info

---

## 18. Estilização e UI

### Tailwind CSS
- Tema escuro predominante
- Cores principais: roxo (purple), âmbar (amber), verde (green)
- Classes utilitárias para glassmorphism (`backdrop-blur`, `bg-white/10`)
- Responsividade mobile-first

### shadcn/ui
Componentes base utilizados:
- Button, Card, Dialog
- Input, Select, Textarea
- Tabs, Accordion
- Toast/Toaster

### Animações
- **Framer Motion** - Animações de página e componentes
- Transições suaves entre rotas
- Animações de entrada/saída
- Pulse e glow effects

---

## 19. Extensão Chrome

O projeto inclui uma extensão para Chrome (`/autovagas-chrome-extension/`):
- **background.js** - Service worker
- **content-scripts** - Scripts de injeção em páginas de vagas
- **popup** - Interface popup da extensão
- **manifest.json** - Configuração da extensão

Funcionalidades:
- Auto-apply em sites de vagas
- Coleta de dados de vagas
- Comunicação com a API da plataforma

---

## 20. Integrações Externas

### 20.1 OpenAI GPT-4
- Chat assistente
- Simulação de entrevistas
- Melhoria de currículos
- Análise ATS

### 20.2 Stripe
- Processamento de pagamentos
- Checkout de planos
- Webhooks de confirmação

### 20.3 Plataformas de Vagas
- LinkedIn API
- InfoJobs, Catho, Indeed, Vagas.com
- OAuth e credenciais

---

## 21. Mobile App

O projeto também conta com uma aplicação mobile (`/mobile-app/`):
- React com Vite
- Interface otimizada para mobile
- Componentes compartilhados com a web app

---

## 22. Padrões e Convenções

### Nomenclatura
- Componentes: PascalCase (ex: `AutoApplyCard.tsx`)
- Hooks: camelCase com prefixo `use` (ex: `useAuth.ts`)
- Serviços: camelCase com sufixo `Service` (ex: `CourseService.ts`)
- Stores: camelCase (ex: `auth.ts`)

### Persistência Local
Vários serviços utilizam `localStorage` para mock/persistência:
- Cursos (`aiapply_courses`)
- Sessões de entrevista
- Conexões com plataformas
- Preferências do usuário

### Tratamento de Erros
- Try/catch em chamadas assíncronas
- Toast notifications para feedback
- Estados de loading em todas as páginas
- Fallbacks para dados mockados

---

## 23. Componentes Reutilizáveis Principais

### Layout
- **PageContainer** (`/src/components/layout/PageContainer.tsx`) - Container padrão de páginas

### Dashboard
- **AutoApplyCard** - Card de controle do bot
- **SubscriptionCard** - Card de plano/assinatura
- **CourseRecommendations** - Lista de cursos recomendados
- **CareerRoadmap** - Mapa de carreira visual
- **DocumentUpload** - Componente de upload com preview
- **ExtensionInstallButton** - Botão de instalação da extensão

### Configurações
- **ProfileSettings** - Formulário de perfil
- **NotificationSettings** - Preferências de notificação
- **PrivacySettings** - Configurações de privacidade
- **SecuritySettings** - Segurança da conta
- **BillingSettings** - Faturamento

### Cadastro
- **Stepper** - Indicador de progresso em etapas
- **BasicInfo** - Dados básicos
- **ProfessionalProfile** - Perfil profissional
- **Documents** - Upload de documentos
- **Preferences** - Preferências de vaga

### Matchmaking
- **MatchmakingCard** - Card de vaga estilo Tinder
- **MatchmakingSettings** - Filtros de matching

### Skill Development
- **ProgressOverview** - Visão geral de progresso
- **RoadmapCard** - Card de roadmap
- **CreateCareerGoalModal** - Modal de nova meta

### Admin
- **AdminLayout** - Layout administrativo
- **UserFormModal** - Modal de usuário
- **CourseForm** - Formulário de curso

---

## 24. Serviços Principais

| Serviço | Arquivo | Descrição |
|---------|---------|-----------|
| CourseService | `/src/services/CourseService.ts` | CRUD de cursos e recomendações |
| StripeService | `/src/services/StripeService.ts` | Pagamentos e checkout |
| InterviewAI | `/src/services/interviewAI.service.ts` | Simulação de entrevistas com GPT-4 |
| DocumentService | `/src/services/document.service.ts` | Gerenciamento de currículos |
| PlatformAuth | `/src/services/platformAuth.service.ts` | Conexão com plataformas de vagas |
| AutoApplyRobot | `/src/services/AutoApplyRobotService.ts` | Bot de auto-aplicação |
| CareerGoals | `/src/services/careerGoals.service.ts` | Metas de carreira |
| CitiesService | `/src/services/cities.service.ts` | Autocomplete de cidades |

---

## 25. Tipos e Interfaces Principais

### UserProfile (`/src/types/auth.ts`)
```typescript
interface UserProfile {
  id?: string;
  email: string;
  fullName: string;
  phone: string;
  location: string;
  title: string;
  experience: number;
  skills: string[];
  bio: string;
  profileImage?: string;
  portfolioUrl?: string;
  linkedinUrl?: string;
  githubUrl?: string;
  resume?: File;
  jobTypes: string[];
  workModels: string[];
  salaryExpectation: { min: number; max: number };
  industries: string[];
  locations: string[];
  role?: 'candidate' | 'company' | 'admin';
  subscription: {
    plan: 'basic' | 'plus' | 'premium';
    credits: number;
    autoApply: boolean;
    autoApplyConfig?: {
      workHours: number;
      internationalJobs: boolean;
    };
  };
}
```

### Plan (`/src/types/auth.ts`)
```typescript
interface Plan {
  id: 'basic' | 'plus' | 'premium';
  name: string;
  price: number;
  annualPrice: number;
  credits: number;
  features: string[];
  isPopular?: boolean;
  automationType: 'extension' | 'cloud';
  description: string;
}
```

---

## 26. Build e Deploy

### Scripts disponíveis (package.json):
- `npm run dev` - Servidor de desenvolvimento Vite
- `npm run build` - Build de produção
- `npm run preview` - Preview do build
- `npm run lint` - ESLint
- `npm run test` - Testes

### Configuração Vite (`vite.config.ts`):
- Porta padrão: 3000
- Proxy para API backend
- Otimizações de build

### Docker:
- `Dockerfile` - Container da aplicação
- `docker-compose.yml` - Orquestração completa
- `docker-compose.prod.yml` - Produção

---

## 27. Testes

- **Jest** para testes unitários
- **Playwright** para testes E2E
- Configuração em `/jest.config.js` e `/jest-e2e.config.js`
- Mocks em `/tests/mocks/`
- Setup em `/tests/setup.ts`

---

*Documentação gerada em: 2026-05-03*
*Versão do projeto: baseada no código atual do repositório*
