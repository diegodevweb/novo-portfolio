<template>
  <section :id="id" class="ai-section">
    <div class="container">
      <!-- Section Header -->
      <div class="text-center q-mb-xl" data-aos="fade-up">
        <div class="text-h5 text-primary text-weight-bold">AI-First</div>
        <h2 class="text-h3 text-weight-bold q-mb-sm">Engenharia com IA</h2>
        <p class="text-body1 text-grey-4" style="max-width: 720px; margin: 0 auto; line-height: 1.7;">
          Os agentes de IA escrevem o código. Eu respondo pela especificação, pela arquitetura e pelo
          que chega à produção. A especificação, os testes e os guardrails garantem o resultado, por isso o método
          vale em qualquer stack.
        </p>
      </div>

      <!-- Workflow steps -->
      <div class="text-h6 text-weight-bold q-mb-md" data-aos="fade-up">
        <q-icon name="route" class="text-primary q-mr-sm" />
        O fluxo de cada entrega
      </div>
      <div class="row q-col-gutter-md q-mb-xl">
        <div v-for="(step, index) in steps" :key="step.title" class="col-12 col-sm-6 col-md-4" data-aos="fade-up"
          :data-aos-delay="index * 80">
          <q-card flat class="step-card bg-grey-9 full-height">
            <q-card-section class="q-pa-lg">
              <div class="row items-center no-wrap q-mb-sm">
                <div class="step-number q-mr-md">{{ index + 1 }}</div>
                <div class="text-subtitle1 text-weight-bold">{{ step.title }}</div>
              </div>
              <div class="text-body2 text-grey-4" style="line-height: 1.6;">{{ step.description }}</div>
            </q-card-section>
          </q-card>
        </div>
      </div>

      <!-- Pillars -->
      <div class="text-h6 text-weight-bold q-mb-md" data-aos="fade-up">
        <q-icon name="foundation" class="text-primary q-mr-sm" />
        O que sustenta esse fluxo
      </div>
      <div class="row q-col-gutter-md q-mb-xl">
        <div v-for="(pillar, index) in pillars" :key="pillar.title" class="col-12 col-md-6" data-aos="fade-up"
          :data-aos-delay="(index % 2) * 100">
          <div class="pillar-item row no-wrap items-start full-height">
            <q-avatar size="44px" :class="`bg-${pillar.color}-9`" class="q-mr-md">
              <q-icon :name="pillar.icon" size="24px" :class="`text-${pillar.color}-3`" />
            </q-avatar>
            <div>
              <div class="text-subtitle2 text-weight-bold q-mb-xs">{{ pillar.title }}</div>
              <div class="text-body2 text-grey-4" style="line-height: 1.6;">{{ pillar.description }}</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Results + tools -->
      <div class="row q-col-gutter-lg">
        <div class="col-12 col-md-7" data-aos="fade-right">
          <q-card flat class="bg-grey-9 info-card full-height">
            <q-card-section class="q-pa-lg">
              <div class="row items-center q-mb-md">
                <q-icon name="insights" size="28px" class="text-primary q-mr-sm" />
                <div class="text-h6 text-weight-bold">Resultados com esse método</div>
              </div>
              <div class="row q-col-gutter-md">
                <div v-for="result in results" :key="result.label" class="col-12 col-sm-6">
                  <div class="result-item">
                    <div class="text-h5 text-weight-bold text-primary">{{ result.value }}</div>
                    <div class="text-body2 text-grey-3">{{ result.label }}</div>
                    <div class="text-caption text-grey-5">{{ result.context }}</div>
                  </div>
                </div>
              </div>
            </q-card-section>
          </q-card>
        </div>

        <div class="col-12 col-md-5" data-aos="fade-left">
          <q-card flat class="bg-grey-9 info-card full-height">
            <q-card-section class="q-pa-lg">
              <div class="row items-center q-mb-md">
                <q-icon name="smart_toy" size="28px" class="text-primary q-mr-sm" />
                <div class="text-h6 text-weight-bold">Ferramentas e técnicas</div>
              </div>
              <div class="chips-grid">
                <q-chip v-for="tool in tools" :key="tool" color="grey-8" text-color="grey-2" size="md"
                  class="tool-chip">
                  {{ tool }}
                </q-chip>
              </div>
              <q-separator dark class="q-my-md" />
              <div class="row items-center text-body2 text-grey-4">
                <q-icon name="workspace_premium" size="20px" class="text-primary q-mr-sm" />
                Certificação: Desenvolvimento Assistido com IA Avançado (Tech Leads Club, 2026)
              </div>
            </q-card-section>
          </q-card>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
defineProps({
  id: {
    type: String,
    default: 'ai'
  }
})

const steps = [
  {
    title: 'Especificar',
    description: 'Requisitos testáveis e cenários de comportamento (BDD) escritos antes de qualquer código.'
  },
  {
    title: 'Desenhar',
    description: 'Decisões de arquitetura registradas junto ao código, com motivo, custo e escopo.'
  },
  {
    title: 'Quebrar em tarefas',
    description: 'Tarefas atômicas, cada uma rastreada ao requisito que atende.'
  },
  {
    title: 'Implementar com agentes',
    description: 'Um agente por tarefa, várias tarefas em paralelo em worktrees do Git.'
  },
  {
    title: 'Verificar',
    description: 'Um segundo agente confere a entrega de forma independente, com evidência, e os guardrails rodam sozinhos.'
  },
  {
    title: 'Revisar e publicar',
    description: 'Revisão humana do diff, pull request e deploy por pipeline de CI/CD.'
  }
]

const pillars = [
  {
    icon: 'description',
    color: 'green',
    title: 'Spec-Driven Development',
    description: 'Especificação, design, tarefas e validação versionados por entrega, com rastreabilidade entre requisito, teste e commit.'
  },
  {
    icon: 'account_tree',
    color: 'blue',
    title: 'Pipeline com agentes',
    description: 'Agentes e subagentes com papéis separados (implementação, verificação, revisão de código): quem escreve não é quem aprova.'
  },
  {
    icon: 'webhook',
    color: 'purple',
    title: 'Hooks',
    description: 'Verificações disparadas a cada arquivo que o agente edita, além de pre-commit e pre-push, para barrar o erro antes do pull request.'
  },
  {
    icon: 'shield',
    color: 'red',
    title: 'Guardrails',
    description: 'Apontamentos recorrentes de code review transformados em regras executáveis e em regras próprias de análise estática no CI.'
  },
  {
    icon: 'school',
    color: 'orange',
    title: 'Skills próprias',
    description: 'Skills que ensinam aos agentes o método do time e o domínio do sistema: investigação de performance, vocabulário de legado, padrão visual.'
  },
  {
    icon: 'memory',
    color: 'cyan',
    title: 'Contexto e memória',
    description: 'As mesmas regras (AGENTS.md, CLAUDE.md, skills) valem em Claude Code, Cursor, Windsurf e Codex; MCP conecta os agentes a ferramentas externas.'
  },
  {
    icon: 'science',
    color: 'pink',
    title: 'Qualidade medida',
    description: 'Testes automatizados, cobertura e mutation testing mostram se os testes que o agente escreveu realmente detectam erro.'
  }
]

const results = [
  { value: 'até 97%', label: 'mais rápido em dashboards críticos', context: 'EVNT · 22,9 s → 0,6 s' },
  { value: '100+', label: 'empresas usando o sistema de NF-e', context: 'Attimo · desenvolvido com agentes' },
  { value: '120+', label: 'pull requests entregues com o fluxo', context: 'Attimo · deploy via GitHub Actions' },
  { value: '86–96%', label: 'de cobertura nos services alterados', context: 'EVNT · Pest + mutation testing' }
]

const tools = [
  'Claude Code',
  'Cursor',
  'Windsurf',
  'Codex',
  'Agentes e subagentes',
  'Pipelines multiagente',
  'Hooks',
  'Guardrails',
  'Skills',
  'MCP',
  'RAG',
  'Spec-Driven Development',
  'BDD',
  'Engenharia de contexto',
  'Engenharia de prompts',
  'Git worktrees'
]
</script>

<style scoped lang="scss">
.ai-section {
  padding: 80px 0;
  background: linear-gradient(180deg, transparent 0%, rgba(0, 129, 75, 0.03) 50%, transparent 100%);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 48px;
}

.step-card,
.info-card {
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  transition: all 0.3s ease;

  &:hover {
    transform: translateY(-4px);
    border-color: rgba(0, 129, 75, 0.3);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
  }
}

.step-number {
  flex-shrink: 0;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  color: #fff;
  background: linear-gradient(135deg, #00814b 0%, #00c775 100%);
}

.pillar-item {
  padding: 20px;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 12px;
  transition: all 0.3s ease;

  &:hover {
    background: rgba(0, 129, 75, 0.06);
    border-color: rgba(0, 129, 75, 0.25);
  }
}

.result-item {
  padding: 16px;
  background: rgba(0, 129, 75, 0.05);
  border: 1px solid rgba(0, 129, 75, 0.1);
  border-radius: 8px;
  height: 100%;
}

.chips-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.tool-chip {
  transition: all 0.3s ease;

  &:hover {
    transform: scale(1.05);
    background: rgba(0, 129, 75, 0.25) !important;
  }
}

@media (max-width: 1023px) {
  .container {
    padding: 0 24px;
  }

  .ai-section {
    padding: 60px 0;
  }
}
</style>
