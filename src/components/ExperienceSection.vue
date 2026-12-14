<template>
  <section :id="id" class="experience-section">
    <div class="container">
      <!-- Section Header -->
      <div class="text-center q-mb-xl" data-aos="fade-up">
        <div class="text-h5 text-primary text-weight-bold">Trajetória</div>
        <h2 class="text-h3 text-weight-bold q-mb-sm">Experiência Profissional</h2>
        <p class="text-body1 text-grey-4" style="max-width: 600px; margin: 0 auto;">
          5 anos construindo soluções em diferentes segmentos, hoje com um fluxo AI-First
        </p>
      </div>

      <!-- Timeline -->
      <q-timeline color="primary" layout="comfortable" class="custom-timeline">
        <q-timeline-entry v-for="(job, index) in jobs" :key="index" :title="job.title" :subtitle="job.company"
          :icon="job.icon" :color="job.color" data-aos="fade-up" :data-aos-delay="index * 100">
          <template v-slot:subtitle>
            <div class="row items-center q-gutter-sm">
              <div class="text-weight-bold">{{ job.company }}</div>
              <q-separator vertical />
              <div class="text-caption">{{ job.period }}</div>
              <q-badge v-if="job.current" color="positive" label="Atual" class="q-ml-xs" />
            </div>
          </template>

          <q-card flat class="experience-card bg-grey-9" :class="{ 'expanded': expandedCards[index] }">
            <q-card-section>
              <!-- Description -->
              <div class="text-body2 text-grey-3 q-mb-md" style="line-height: 1.7;">
                {{ job.description }}
              </div>

              <!-- Key achievements (visible in expanded mode) -->
              <div v-if="expandedCards[index] && job.achievements.length > 0" class="q-mb-md">
                <div class="text-subtitle2 text-weight-bold q-mb-sm">
                  <q-icon name="emoji_events" size="18px" class="q-mr-xs text-primary" />
                  Principais Conquistas
                </div>
                <q-list dense class="achievements-list">
                  <q-item v-for="(achievement, idx) in job.achievements" :key="idx" class="q-px-none">
                    <q-item-section avatar style="min-width: 30px;">
                      <q-icon name="check_circle" size="16px" class="text-positive" />
                    </q-item-section>
                    <q-item-section>
                      <q-item-label class="text-body2 text-grey-3">
                        {{ achievement }}
                      </q-item-label>
                    </q-item-section>
                  </q-item>
                </q-list>
              </div>

              <!-- Technologies -->
              <div class="q-mb-sm">
                <div class="text-caption text-grey-5 q-mb-xs">Tecnologias utilizadas</div>
                <div class="row q-gutter-xs">
                  <q-chip v-for="tech in job.technologies" :key="tech.name" dense :color="tech.color" text-color="white"
                    size="sm" class="tech-chip">
                    <q-icon v-if="tech.icon" :name="tech.icon" size="14px" class="q-mr-xs" />
                    {{ tech.name }}
                  </q-chip>
                </div>
              </div>

              <!-- Expand/Collapse button -->
              <div class="text-center q-mt-md" v-if="job.achievements.length > 0">
                <q-btn flat dense size="sm" :label="expandedCards[index] ? 'Ver menos' : 'Ver mais detalhes'"
                  :icon-right="expandedCards[index] ? 'expand_less' : 'expand_more'" color="primary"
                  @click="toggleCard(index)" />
              </div>
            </q-card-section>
          </q-card>
        </q-timeline-entry>
      </q-timeline>

      <!-- Skills acquired section -->
      <div class="skills-acquired q-mt-xl" data-aos="fade-up">
        <q-card flat class="bg-grey-9">
          <q-card-section class="q-pa-lg">
            <div class="row items-center q-mb-md">
              <q-icon name="school" size="32px" class="text-primary q-mr-sm" />
              <div class="text-h6 text-weight-bold">Habilidades Desenvolvidas</div>
            </div>

            <div class="row q-col-gutter-md">
              <div class="col-12 col-md-4">
                <div class="skill-category">
                  <div class="text-subtitle2 text-primary q-mb-sm">
                    <q-icon name="code" class="q-mr-xs" />
                    Técnicas
                  </div>
                  <q-list dense>
                    <q-item v-for="skill in technicalSkills" :key="skill" class="q-px-none">
                      <q-item-section avatar style="min-width: 30px;">
                        <q-icon name="arrow_right" size="16px" class="text-primary" />
                      </q-item-section>
                      <q-item-section>
                        <q-item-label class="text-body2">{{ skill }}</q-item-label>
                      </q-item-section>
                    </q-item>
                  </q-list>
                </div>
              </div>

              <div class="col-12 col-md-4">
                <div class="skill-category">
                  <div class="text-subtitle2 text-green-7 q-mb-sm">
                    <q-icon name="groups" class="q-mr-xs" />
                    Soft Skills
                  </div>
                  <q-list dense>
                    <q-item v-for="skill in softSkills" :key="skill" class="q-px-none">
                      <q-item-section avatar style="min-width: 30px;">
                        <q-icon name="arrow_right" size="16px" class="text-green-7" />
                      </q-item-section>
                      <q-item-section>
                        <q-item-label class="text-body2">{{ skill }}</q-item-label>
                      </q-item-section>
                    </q-item>
                  </q-list>
                </div>
              </div>

              <div class="col-12 col-md-4">
                <div class="skill-category">
                  <div class="text-subtitle2 text-blue-7 q-mb-sm">
                    <q-icon name="business_center" class="q-mr-xs" />
                    Domínios
                  </div>
                  <q-list dense>
                    <q-item v-for="skill in domainSkills" :key="skill" class="q-px-none">
                      <q-item-section avatar style="min-width: 30px;">
                        <q-icon name="arrow_right" size="16px" class="text-blue-7" />
                      </q-item-section>
                      <q-item-section>
                        <q-item-label class="text-body2">{{ skill }}</q-item-label>
                      </q-item-section>
                    </q-item>
                  </q-list>
                </div>
              </div>
            </div>
          </q-card-section>
        </q-card>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'

defineProps({
  id: {
    type: String,
    default: 'experience'
  }
})

const expandedCards = ref<Record<number, boolean>>({})

const toggleCard = (index: number) => {
  expandedCards.value[index] = !expandedCards.value[index]
}

const jobs = [
  {
    title: 'Desenvolvedor Full Stack',
    company: 'EVNT Group',
    period: 'Jun/2026 - Atual',
    current: true,
    icon: 'event',
    color: 'deep-purple-6',
    description: 'Atuação full stack em plataforma multiempresa para eventos, hospedagem e marketplace, com milhões ' +
      'de registros: API em Laravel 11 / PHP 8.2 e front-end em Angular no backoffice e no portal do cliente. ' +
      'Fluxo AI-First em time: os agentes de IA implementam praticamente todo o código, em Spec-Driven Development com BDD.',
    achievements: [
      'Endpoints críticos de dashboard até 97% mais rápidos (22,9 s → 0,6 s; 9,8 s → 0,9 s), eliminando N+1 de agregação, hidratação excessiva de models e validações que geravam centenas de queries',
      'Desenvolvimento de telas e funcionalidades em Angular no backoffice e no portal do cliente, integradas à API Laravel',
      'Fluxo AI-First com Spec-Driven Development e BDD: cenários de comportamento viram especificação, implementação e validação',
      'Pipeline com agentes de implementação e de revisão próprios do projeto; hooks de pre-commit e pre-push e guardrails barram o que foge do padrão antes do pull request',
      'Skills escritas por mim para os agentes do projeto, como o método de performance: medir antes de concluir e validar valores financeiros centavo a centavo antes de entregar',
      'Geração de PDF, e-mails e exportações pesadas movidas para filas e streaming (Redis/SQS, chunkById), sem timeouts nem estouro de memória',
      'Qualidade no CI: PHPStan nível 7 com regras próprias, Pest com 86–96% de cobertura nos services alterados e mutation testing com Infection',
    ],
    technologies: [
      { name: 'Laravel 11 / PHP 8.2', color: 'red-8', icon: null },
      { name: 'Angular', color: 'red-6', icon: 'mdi-angular' },
      { name: 'TypeScript', color: 'blue-7', icon: null },
      { name: 'MySQL', color: 'blue-8', icon: null },
      { name: 'Redis / SQS', color: 'red-7', icon: null },
      { name: 'Pest', color: 'pink-7', icon: null },
      { name: 'PHPStan', color: 'indigo-6', icon: null },
      { name: 'Infection', color: 'orange-8', icon: null },
      { name: 'Agentes de IA', color: 'primary', icon: 'smart_toy' },
      { name: 'Spec-Driven / BDD', color: 'teal-7', icon: null },
    ]
  },
  {
    title: 'Desenvolvedor responsável pelo sistema de NF-e',
    company: 'Attimo Soluções',
    period: 'Mar/2025 - Set/2026 (Part-time)',
    current: false,
    icon: 'receipt_long',
    color: 'primary',
    description: 'Sistema de emissão e importação de NF-e usado por mais de 100 empresas: Laravel 10 / PHP 8.3, ' +
      'Filament 3, Vue 3 com Inertia, multiempresa, integrado à SEFAZ e ao ERP GFSis. Desenvolvido com agentes de ' +
      'IA da especificação ao deploy.',
    achievements: [
      'Cada entrega tem especificação, design, tarefas e validação, e sai por pull request (mais de 120) com deploy de homologação e produção via GitHub Actions',
      'Cada entrega passa por um agente verificador independente; os testes são postos à prova com mutation testing, e o que escapa vira lição reaproveitada nas especificações seguintes',
      'Decisões de arquitetura registradas com motivo, custo e escopo, com as mesmas regras de projeto valendo em Claude Code, Cursor, Windsurf e Codex',
      'Várias frentes ao mesmo tempo, cada uma com seu agente em uma worktree do Git, mantendo produção e homologação em paralelo',
      'Auditoria de segurança em três fases, todas em produção, incluindo a correção de exposição de dados entre empresas',
      'Diagnóstico de causa raiz em produção: rejeições da SEFAZ, instabilidade de banco de dados e lentidão de tela (formulário com 60 itens de 3,8 s para 1,1 s)',
      'Incident Tracker: central de incidentes que recebe logs de erro de outros sistemas por webhook autenticado por cliente, com fluxo de atendimento, histórico e relatórios (NestJS 11, Prisma, Next.js, React 19, Docker, S3), também desenvolvida com agentes de IA',
      'Preparação do sistema para a reforma tributária (IBS/CBS) e contato direto com o cliente: levantamento, proposta, documentação para usuários e suporte',
    ],
    technologies: [
      { name: 'Laravel 10 / PHP 8.3', color: 'red-8', icon: null },
      { name: 'Filament 3', color: 'orange-7', icon: null },
      { name: 'Vue 3 / Inertia', color: 'green-7', icon: null },
      { name: 'Integração SEFAZ', color: 'red-5', icon: null },
      { name: 'ERP', color: 'brown-6', icon: null },
      { name: 'GitHub Actions', color: 'grey-8', icon: null },
      { name: 'Claude Code', color: 'deep-orange-7', icon: 'smart_toy' },
      { name: 'Mutation testing', color: 'pink-7', icon: null },
      { name: 'NestJS / Next.js', color: 'grey-9', icon: null },
    ]
  },
  {
    title: 'Desenvolvedor Full Stack',
    company: 'Hitss Brasil (cliente Claro)',
    period: 'Abr/2025 - Mai/2026',
    current: false,
    icon: 'code',
    color: 'red-8',
    description: 'Back-end PHP/Laravel e integrações entre plataformas internas de uma operação corporativa da Claro, ' +
      'com painéis em Vue.js para grandes volumes de dados, automações, web scraping e processamento assíncrono.',
    achievements: [
      'Skill de contexto para agentes de IA no sistema legado (Laravel 7 + Vue 2): vocabulário de negócio, módulos e padrões de código, para que os agentes alterassem o legado sem quebrar regra de negócio',
      'Guardrails a partir de code review: transformei os apontamentos recorrentes dos revisores em regras executáveis, bloqueantes ou de aviso, aplicadas a cada arquivo editado pelo agente e ao diff antes do pull request',
      'Relatórios críticos até 37% mais rápidos com CTEs, índices e normalização de dados',
      'Sistema de web scraping para extração automática de dados de sistema legado, com tratamento de sessões e timeouts',
      'Arquitetura de jobs em fila com Redis para processamento assíncrono de grandes volumes de registros',
      'Dashboard em Vue.js com paginação server-side, filtros avançados e gráficos ApexCharts',
    ],
    technologies: [
      { name: 'PHP / Laravel', color: 'red-8', icon: null },
      { name: 'Vue.js', color: 'green-7', icon: null },
      { name: 'Redis/Queues', color: 'red-7', icon: null },
      { name: 'Web Scraping', color: 'grey-7', icon: null },
      { name: 'MySQL', color: 'blue-5', icon: null },
      { name: 'Azure Devops', color: 'blue-9', icon: null },
      { name: 'Jenkins', color: 'yellow-9', icon: null },
      { name: 'Kafka', color: 'cyan-8', icon: null },
      { name: 'Agentes de IA', color: 'primary', icon: 'smart_toy' },
    ]
  },
  {
    title: 'Fullstack Developer',
    company: 'BetSolve',
    period: 'Jun/2025 - Ago/2025 (Part-time)',
    current: false,
    icon: 'sports_esports',
    color: 'green-7',
    description: 'Atuação no desenvolvimento de plataforma de apostas esportivas e jogos online . ' +
      'Coordenação de equipe, implementação de sistemas transacionais com alto volume, processamento ' +
      'de pagamentos e gestão de prêmios.',
    achievements: [
      'Liderei equipe de 3 desenvolvedores coordenando sprints e entregas',
      'Implementei integração completa com gateways de pagamento (webhooks, callbacks)',
      'Desenvolvi sistema de gestão de prêmios e saques com auditoria completa',
      'Criei arquitetura para jogos digitais com alta disponibilidade',
      'Implementei boas práticas de segurança seguindo diretrizes OWASP'
    ],
    technologies: [
      { name: 'NodeJs', color: 'green-9', icon: null },
      { name: 'PHP / Laravel', color: 'red-8', icon: null },
      { name: 'Lúmen', color: 'red-6', icon: null },
      { name: 'WebSockets', color: 'purple-7', icon: null },
      { name: 'Alpine', color: 'orange-6', icon: null },
      { name: 'NextJs', color: 'blue-8', icon: null },
      { name: 'MySql', color: 'blue-7', icon: null },
      { name: 'Redis', color: 'red-7', icon: null },
      { name: 'Payment APIs', color: 'green-8', icon: null }
    ]
  },
  {
    title: 'Full Stack Developer',
    company: 'ProScore',
    period: 'Ago/2024 - Abr/2025',
    current: false,
    icon: 'speed',
    color: 'orange-7',
    description: 'Desenvolvimento e otimização de APIs com integrações de terceiros, emissão de boletos, ' +
      'lógica complexa no backend (cálculos financeiros) e frontend com jQuery/Ajax. Aplicação de design patterns ' +
      '(Services, Repositories, Observers, Jobs e index no banco) para melhorar performance e manutenibilidade.',
    achievements: [
      'Implementei integração com Pagarme, Neurotech, Sendgrid e outras APIs de terceiros',
      'Utilizei API do Banco do Brasil para emissão de boletos com validações e gestão de vencimentos',
      'Criei e mantive lógica complexa de negócio no backend com PHP / Laravel: ' +
      'Cálculo de juros, parcelas e lógica para financiamento de veículos',
      'Automatizei funcionalidades para facilitar o uso do sistema: ' +
      'Validação de regras personalizadas para aprovação ou recusa de crédito',
      'Criei regras de acesso com tabela pivot para restringir usuários não permitidos',
      'Desenvolvi interfaces dinâmicas com jQuery, Ajax e Bootstrap',
      'Apliquei design patterns reduzindo significativamente tempo de resposta das APIs',
      'Refatorei código legado seguindo princípios SOLID'
    ],
    technologies: [
      { name: 'PHP / Laravel', color: 'red-8', icon: null },
      { name: 'Silex', color: 'orange', icon: null },
      { name: 'jQuery', color: 'blue-7', icon: null },
      { name: 'Ajax', color: 'orange-7', icon: null },
      { name: 'Bootstrap', color: 'purple-7', icon: null },
      { name: 'APIs Terceiros', color: 'green-7', icon: null },
      { name: 'MySQL', color: 'blue-8', icon: null },
      { name: 'Bitbucket', color: 'blue-4', icon: null },
    ]
  },
  {
    title: 'Backend Developer',
    company: 'Grupo Águia',
    period: 'Out/2023 - Ago/2024',
    current: false,
    icon: 'api',
    color: 'blue-7',
    description: 'Desenvolvimento backend para aplicativos mobile com PHP / Laravel. Criação de APIs REST documentadas com Swagger, implementação de cronjobs, listeners para automação e sistema de notificações em tempo real. Trabalho em sprints ágeis com foco em qualidade.',
    achievements: [
      'Desenvolvi APIs REST completas documentadas com Swagger/OpenAPI',
      'Implementei sistema de notificações push em tempo real',
      'Criei cronjobs e listeners para automação de processos de negócio',
      'Implementei autenticação JWT com refresh tokens',
      'Participei ativamente de code reviews e pair programming'
    ],
    technologies: [
      { name: 'PHP / Laravel', color: 'red-8', icon: null },
      { name: 'APIs REST', color: 'blue-7', icon: null },
      { name: 'Swagger', color: 'green-8', icon: null },
      { name: 'MySQL', color: 'blue-8', icon: null },
      { name: 'JWT', color: 'purple-7', icon: null },
      { name: 'JIRA', color: 'blue-6', icon: null },
      { name: 'MongoDB', color: 'green-8', icon: null },
      { name: 'Payment APIs', color: 'orange-8', icon: null },
    ]
  },
  {
    title: 'Fullstack Developer',
    company: 'Freelancer',
    period: '2022',
    current: false,
    icon: 'laptop_mac',
    color: 'grey-7',
    description: 'Atuação como freelancer desenvolvendo projetos web sob demanda. ' +
      'Criação de aplicações personalizadas, landing pages e sites para clientes de pequeno ' +
      'e médio porte.',
    achievements: [],
    technologies: [
      { name: 'Laravel', color: 'red-8', icon: null },
      { name: 'Html', color: 'green-7', icon: null },
      { name: 'CSS', color: 'purple-7', icon: null },
      { name: 'JavaScript', color: 'orange-7', icon: null },
      { name: 'PHP', color: 'blue-8', icon: null },
      { name: 'WordPress', color: 'blue-7', icon: null },
    ]

  }
  // {
  //   title: 'Desenvolvedor Full Stack',
  //   company: 'Tevah Solutions',
  //   period: '2020 - Atual',
  //   current: true,
  //   icon: 'business',
  //   color: 'primary',
  //   description: 'Negócio próprio desenvolvendo projetos web sob demanda. Criação de aplicações personalizadas, integrações com meios de pagamento, automação de processos internos e desenvolvimento de sistemas para clientes de pequeno e médio porte.',
  //   achievements: [
  //     'Desenvolvi 20+ projetos para diferentes clientes e segmentos',
  //     'Criei integrações com diversos gateways de pagamento',
  //     'Implementei automações que reduziram trabalho manual em até 80%',
  //     'Mantive taxa de satisfação de clientes acima de 95%'
  //   ],
  //   technologies: [
  //     { name: 'Laravel', color: 'red-8', icon: null },
  //     { name: 'Vue.js', color: 'green-7', icon: null },
  //     { name: 'Quasar', color: 'blue-7', icon: null },
  //     { name: 'PostgreSQL', color: 'blue-7', icon: null },
  //     { name: 'Docker', color: 'blue-6', icon: null },
  //     { name: 'Payment APIs', color: 'green-8', icon: null },
  //   ]
  // }
]

const technicalSkills = [
  'Desenvolvimento AI-First com agentes de IA',
  'Spec-Driven Development, hooks e guardrails',
  'Arquitetura de sistemas complexos',
  'Design Patterns (SOLID, Repository, Service)',
  'APIs RESTful e integrações',
  'Filas e processamento assíncrono',
  'Otimização de queries e performance',
  'Testes automatizados'
]

const softSkills = [
  'Metodologias ágeis (SCRUM)',
  'Comunicação com stakeholders',
  'Trabalho remoto autônomo',
  'Resolução de problemas complexos',
  'Code review e mentoria'
]

const domainSkills = [
  'Plataformas transacionais',
  'E-commerce e pagamentos',
  'Automação e web scraping',
  'Dashboards e relatórios',
  'Multi-tenancy'
]
</script>

<style scoped lang="scss">
.experience-section {
  padding: 80px 0;
  background: linear-gradient(180deg, transparent 0%, rgba(0, 129, 75, 0.02) 50%, transparent 100%);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 48px;
}

// Custom timeline
.custom-timeline {
  :deep(.q-timeline__subtitle) {
    opacity: 1;
  }

  :deep(.q-timeline__dot) {
    &:before {
      animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
    }
  }
}

@keyframes pulse {

  0%,
  100% {
    opacity: 1;
  }

  50% {
    opacity: 0.5;
  }
}

// Experience cards
.experience-card {
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  transition: all 0.3s ease;
  overflow: hidden;

  &:hover {
    border-color: rgba(0, 129, 75, 0.3);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
    transform: translateX(8px);
  }

  &.expanded {
    border-color: rgba(0, 129, 75, 0.4);
  }
}

// Achievements list
.achievements-list {
  background: rgba(0, 129, 75, 0.05);
  border-radius: 8px;
  padding: 12px;
}

// Tech chips
.tech-chip {
  transition: all 0.3s ease;

  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
  }
}

// Skills acquired section
.skills-acquired {
  :deep(.q-card) {
    border: 1px solid rgba(255, 255, 255, 0.1);
    transition: all 0.3s ease;

    &:hover {
      border-color: rgba(0, 129, 75, 0.3);
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
    }
  }
}

.skill-category {
  padding: 16px;
  background: rgba(255, 255, 255, 0.02);
  border-radius: 8px;
  height: 100%;
}

// Responsive
@media (max-width: 1023px) {
  .container {
    padding: 0 24px;
  }

  .experience-section {
    padding: 60px 0;
  }

  .experience-card {
    &:hover {
      transform: translateX(0) translateY(-4px);
    }
  }
}

@media (max-width: 599px) {
  :deep(.q-timeline) {
    padding-left: 24px;
  }
}
</style>
