<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from "vue";

/* ---------------------------------------------------------
   Design tokens (referenced via Tailwind arbitrary values)
   ink-950 #0B0E14  background
   ink-900 #12161F  section alt background
   ink-850 #161B25  card background
   line    #232B37  hairline borders
   fog-100 #E7EBF0  primary text
   fog-300 #99A3B1  secondary text
   fog-500 #67717F  tertiary / muted text
   signal  #E8B85C  single accent (amber "compiled" signal)
--------------------------------------------------------- */

const mobileMenuOpen = ref(false);

/* ---------------------------------------------------------
   i18n
--------------------------------------------------------- */
const lang = ref("en");

function toggleLang() {
  lang.value = lang.value === "en" ? "pt" : "en";
}

const ui = {
  en: {
    heroTitleLead: "Pedro Ferreira",
    heroTitleTrail: "Full-Stack Developer, ",
    heroTitleAccent: "architecture-minded.",
    heroP1:
      "I build scalable web applications and backend systems with a focus on clarity and maintainability. My work spans modern web technologies, backend development, and software architecture, with Domain-Driven Design and Clean Architecture guiding how I design systems that remain understandable as they evolve.",
    heroP2:
      "Currently integrating marketplace platforms at scale, and using AI-assisted, agentic workflows to move faster without cutting corners on structure.",
    viewProjects: "View my projects",
    contactMe: "Contact me",
    diagramAlt:
      "Diagram of layered software architecture: infrastructure, application and domain",
    diagramDomain: "domain",
    diagramInfra: "infrastructure",
    diagramApp: "application",
    pathTitle: "Professional Path",
    pathSubtitle:
      "Each role below, like a commit, is a checkpoint of what changed and why it mattered.",
    educationTitle: "Education",
    projectsTitle: "Projects",
    projectsSubtitle:
      "Side projects used to deliberately practice architecture and patterns beyond day-to-day work.",
    sourceCode: "Source code →",
    skillsHeading: "Skills & Tools",
    contactTitle: "Let's build something well-structured.",
    contactSubtitle:
      "Open to full-stack roles and collaboration with open-source projects.",
    footerBuilt: "Built with Vue & Tailwind.",
    langToggleLabel: "PT-BR",
    langToggleAria: "Switch language to Portuguese",
    navLinks: [
      { id: "about", label: "About me" },
      { id: "path", label: "Professional Path" },
      { id: "education", label: "Education" },
      { id: "projects", label: "Projects" },
    ],
  },
  pt: {
    heroTitleLead: "Pedro Ferreira",
    heroTitleTrail: "Desenvolvedor Full-Stack, ",
    heroTitleAccent: "focado em arquitetura.",
    heroP1:
      "Desenvolvo aplicações web escaláveis e sistemas backend com foco em clareza e manutenibilidade. Meu trabalho abrange tecnologias web modernas, desenvolvimento backend e arquitetura de software, tendo Domain-Driven Design e Clean Architecture como base para projetar sistemas que permanecem organizados e fáceis de entender à medida que evoluem.",
    heroP2:
      "Atualmente integrando plataformas de marketplace em escala, e usando fluxos de trabalho assistidos por IA e agênticos para ganhar velocidade sem abrir mão da estrutura.",
    viewProjects: "Ver meus projetos",
    contactMe: "Fale comigo",
    diagramAlt:
      "Diagrama de arquitetura de software em camadas: infraestrutura, aplicação e domínio",
    diagramDomain: "domínio",
    diagramInfra: "infraestrutura",
    diagramApp: "aplicação",
    pathTitle: "Trajetória Profissional",
    pathSubtitle:
      "Cada cargo abaixo, como um commit, é um marco do que mudou e por que isso importou.",
    educationTitle: "Formação",
    projectsTitle: "Projetos",
    projectsSubtitle:
      "Projetos pessoais usados para praticar arquitetura e padrões além do dia a dia de trabalho.",
    sourceCode: "Código-fonte →",
    skillsHeading: "Habilidades & Ferramentas",
    contactTitle: "Vamos construir algo bem estruturado.",
    contactSubtitle:
      "Disponível para vagas full-stack e colaboração com projetos de código aberto.",
    footerBuilt: "Construído com Vue & Tailwind.",
    langToggleLabel: "EN",
    langToggleAria: "Switch language to English",
    navLinks: [
      { id: "about", label: "Sobre mim" },
      { id: "path", label: "Trajetória Profissional" },
      { id: "education", label: "Formação" },
      { id: "projects", label: "Projetos" },
    ],
  },
};

const t = computed(() => ui[lang.value]);

function scrollToSection(id) {
  mobileMenuOpen.value = false;
  const el = document.getElementById(id);
  if (!el) return;
  el.scrollIntoView({ behavior: "smooth", block: "start" });
}

const timeline = [
  {
    hash: "a3f9c2e",
    org: "SolHub — Sorocaba, SP",
    period: { en: "2025 — 2026", pt: "2025 — 2026" },
    role: { en: "Full-Stack Developer", pt: "Desenvolvedor Full-Stack" },
    description: {
      en: "Built and maintained an e-commerce platform, connecting a unified database to multiple platforms.",
      pt: "Construiu e manteve uma plataforma de e-commerce, conectando uma base de dados unificada a múltiplas plataformas."
    },
    points: {
      en: [
        "Built integrations for the biggest players in the e-commerce industry",
        "Optimized high-traffic queries and background jobs to keep sync latency low",
        "Implemented LLM-assisted workflows to speed up catalog management"
      ],
      pt: [
        "Construiu integrações para os maiores nomes da indústria de e-commerce",
        "Otimizou consultas de alto tráfego e tarefas em segundo plano para manter a latência de sincronização baixa",
        "Implementou fluxos de trabalho assistidos por LLM para agilizar o gerenciamento de catálogos",
      ],
    },
    stack: [
      "PHP",
      "Laravel",
      "JavaScript",
      "Bootstrap",
      "MySQL",
      "RabbitMQ",
      "Bitbucket Pipelines",
    ],
  },
  {
    hash: "7c1d0f4",
    period: { en: "2024 — Present", pt: "2024 — Presente" },
    role: {
      en: "Freelance Full-Stack Developer",
      pt: "Desenvolvedor Full-Stack Freelancer",
    },
    description: {
      en: "Delivered small to mid-sized web applications for independent clients, from scoping to deployment.",
      pt: "Entregou aplicações web de pequeno a médio porte para clientes independentes, do levantamento de escopo ao deploy.",
    },
    points: {
      en: [
        "Shipped custom dashboards and admin panels with Laravel and Blade/Bootstrap UI",
        "Handled full project lifecycle: requirements, estimates, delivery and post-launch support",
        "Worked directly with non-technical clients to translate business needs into working software",
      ],
      pt: [
        "Entregou dashboards e painéis administrativos personalizados com Laravel e UI em Blade/Bootstrap",
        "Conduziu o ciclo completo do projeto: levantamento de requisitos, estimativas, entrega e suporte pós-lançamento",
        "Trabalhou diretamente com clientes não técnicos para traduzir necessidades de negócio em software funcional",
      ],
    },
    stack: [
      "PHP",
      "Laravel",
      "JavaScript",
      "Bootstrap",
    ],
  },
];

const education = [
  {
    hash: "f0e2b91",
    org: "Universidade de Sorocaba (Uniso)",
    period: { en: "2023 — 2025", pt: "2023 — 2025" },
    degree: {
      en: "Technology Degree in Systems Analysis and Development",
      pt: "Tecnólogo em Análise e Desenvolvimento de Sistemas",
    },
    description: {
      en: "Applied systems analysis and software engineering program, combining theory with hands-on development projects.",
      pt: "Programa aplicado de análise de sistemas e engenharia de software, combinando teoria com projetos práticos de desenvolvimento.",
    },
    areas: {
      en: [
        "Software Architecture",
        "Databases",
        "Systems Analysis",
        "Web Development",
      ],
      pt: [
        "Arquitetura de Software",
        "Bancos de Dados",
        "Análise de Sistemas",
        "Desenvolvimento Web",
      ],
    },
  },
];

const projects = [
  {
    name: "Paladar",
    description: {
      en: "Smart restaurant recommendation system through a graph database",
      pt: "Sistema inteligente de recomendação de restaurantes através de banco de dados em grafo",
    },
    features: {
      en: [
        "Restaurant recommendations based on users with similar interests",
        "Recommendations are rendered through Jinja",
      ],
      pt: [
        "Lista de restaurantes é criada a partir de outros usuários com interesses similares",
        "Recomendações são exibidas através do Jinja",
      ],
    },
    stack: ["Python", "FastAPI", "Neo4j", "Jinja"],
    repo: "https://github.com/pedrof-2203/paladar",
  },
  {
    name: "Laravel Notes",
    description: {
      en: "Web application built with Laravel for taking notes",
      pt: "Aplicação web desenvolvida com Laravel para anotações",
    },
    features: {
      en: [
        "Model-View-Controller Pattern",
        "Database management with Migrations and Seeders",
        "Blade Templates",
      ],
      pt: [
        "Padrão Model-View-Controller",
        "Gerenciamento de banco de dados com Migrations e Seeders",
        "Blade Templates",
      ],
    },
    stack: ["PHP/Laravel", "Bootstrap", "MySQL"],
    repo: "https://github.com/pedrof-2203/laravel-notes",
  },
  {
    name: "Sou Drop",
    description: {
      en: "E-commerce application focused on product management, authentication, and AI-assisted workflows.",
      pt: "Aplicação de e-commerce com foco em gerenciamento de produtos, autenticação e fluxos de trabalho assistidos por IA.",
    },
    features: {
      en: [
        "User authentication",
        "Reusable components",
        "Groq LLM integration",
      ],
      pt: [
        "Autenticação de usuários",
        "Componentes reutilizáveis",
        "Integrações com a LLM do Groq",
      ],
    },
    stack: ["PHP/Laravel", "Bootstrap", "SQLite", "LLM"],
    repo: "https://github.com/pedrof-2203/sou-drop",
  },
  {
    name: "Babble",
    description: {
      en: "Real-time messaging web application — Work in progress",
      pt: "Aplicação web para troca de mensagens em tempo real — Em desenvolvimento",
    },
    features: {
      en: [
        "Authentication",
        "Profile customization",
        "Private and group chats",
      ],
      pt: [
        "Autenticação",
        "Customização de perfil",
        "Chats privados e em grupo",
      ],
    },
    stack: ["Nuxt", "NestJS", "Prisma", "PostgreSQL"],
    repo: "https://github.com/pedrof-2203/babble-app",
  },
];

const skills = [
  "HTML",
  "CSS",
  "JavaScript",
  "Bootstrap",
  "TailwindCSS",
  "React",
  "Vue",
  "Next.js",
  "Astro",
  "PHP",
  "Laravel",
  "TypeScript",
  "NestJS",
  "Python",
  "FastAPI",
  "MySQL",
  "PostgreSQL",
  "MongoDB",
  "Neo4j",
  "Domain-Driven Design",
  "Clean Architecture",
  "Test-Driven Development",
  "Clean Code",
  "Agentic Development",
];

/* Localized views of the data arrays, resolved per current language */
const localizedTimeline = computed(() =>
  timeline.map((job) => ({
    hash: job.hash,
    org: job.org,
    stack: job.stack,
    period: job.period[lang.value],
    role: job.role[lang.value],
    description: job.description[lang.value],
    points: job.points[lang.value],
  })),
);

const localizedEducation = computed(() =>
  education.map((entry) => ({
    hash: entry.hash,
    org: entry.org,
    period: entry.period[lang.value],
    degree: entry.degree[lang.value],
    description: entry.description[lang.value],
    areas: entry.areas[lang.value],
  })),
);

const localizedProjects = computed(() =>
  projects.map((project) => ({
    name: project.name,
    stack: project.stack,
    repo: project.repo,
    demo: project.demo,
    description: project.description[lang.value],
    features: project.features[lang.value],
  })),
);

/* Scroll-reveal: always attaches an observer, but respects
   prefers-reduced-motion via the motion-reduce: transition
   utilities on the elements themselves (instant, no animation). */
let observer;
onMounted(() => {
  const targets = document.querySelectorAll("[data-reveal]");
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("opacity-100", "translate-y-0");
          entry.target.classList.remove("opacity-0", "translate-y-4");
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.15 },
  );
  targets.forEach((t) => observer.observe(t));
});
onBeforeUnmount(() => observer && observer.disconnect());
</script>

<template>
  <div
    class="min-h-screen bg-[#0B0E14] text-[#E7EBF0] font-['Inter',system-ui,sans-serif] antialiased"
  >
    <!-- ============ NAVBAR ============ -->
    <header
      class="sticky top-0 z-50 border-b border-[#232B37]/80 bg-[#0B0E14]/90 backdrop-blur"
    >
      <nav
        class="mx-auto flex max-w-6xl items-center justify-between px-6 py-4"
        aria-label="Primary"
      >
        <button
          @click="scrollToSection('about')"
          class="flex items-center gap-3 rounded focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[#E8B85C]"
          aria-label="Go to top"
        >
          <span
            class="hidden text-sm font-medium tracking-wide text-[#E7EBF0] sm:inline"
            >Pedro Ferreira
            <span class="text-[#67717F]">/ Full-Stack Dev</span></span
          >
        </button>

        <ul class="hidden items-center gap-1 md:flex">
          <li v-for="link in t.navLinks" :key="link.id">
            <button
              @click="scrollToSection(link.id)"
              class="rounded-md px-4 py-2 text-sm text-[#99A3B1] transition-colors hover:text-[#E7EBF0] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#E8B85C]"
            >
              {{ link.label }}
            </button>
          </li>
        </ul>

        <div class="hidden items-center gap-3 md:flex">
          <button
            @click="toggleLang"
            :aria-label="t.langToggleAria"
            class="flex items-center gap-1.5 rounded-md border border-[#232B37] px-3 py-2 font-['JetBrains_Mono',monospace] text-xs font-medium text-[#99A3B1] transition-colors hover:border-[#E8B85C]/50 hover:text-[#E8B85C] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#E8B85C]"
          >
            <svg
              class="h-3.5 w-3.5"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.75"
              aria-hidden="true"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M3 5h12M9 3v2m5.5 12L21 9m-6.5 8L11 9m8 0h-6M3 19l4-9 4 9M4.5 16h5"
              />
            </svg>
            {{ t.langToggleLabel }}
          </button>

          <a
            href="mailto:dev.paferreira@gmail.com"
            class="rounded-md border border-[#E8B85C]/50 px-4 py-2 text-sm font-medium text-[#E8B85C] transition-colors hover:bg-[#E8B85C]/10 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#E8B85C]"
          >
            {{ t.contactMe }}
          </a>
        </div>

        <div class="flex items-center gap-2 md:hidden">
          <button
            @click="toggleLang"
            :aria-label="t.langToggleAria"
            class="inline-flex h-10 items-center gap-1 rounded-md border border-[#232B37] px-3 font-['JetBrains_Mono',monospace] text-xs font-medium text-[#99A3B1] transition-colors hover:border-[#E8B85C]/50 hover:text-[#E8B85C] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#E8B85C]"
          >
            {{ t.langToggleLabel }}
          </button>

          <button
            @click="mobileMenuOpen = !mobileMenuOpen"
            class="inline-flex h-10 w-10 items-center justify-center rounded-md border border-[#232B37] text-[#E7EBF0] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#E8B85C]"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
          >
            <svg
              v-if="!mobileMenuOpen"
              class="h-5 w-5"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
              stroke-width="1.75"
              aria-hidden="true"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M3.75 6.75h16.5M3.75 12h16.5M3.75 17.25h16.5"
              />
            </svg>
            <svg
              v-else
              class="h-5 w-5"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
              stroke-width="1.75"
              aria-hidden="true"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M6 18L18 6M6 6l12 12"
              />
            </svg>
          </button>
        </div>
      </nav>

      <Transition
        enter-active-class="motion-safe:transition motion-safe:duration-200 motion-safe:ease-out"
        enter-from-class="motion-safe:opacity-0 motion-safe:-translate-y-2"
        enter-to-class="motion-safe:opacity-100 motion-safe:translate-y-0"
        leave-active-class="motion-safe:transition motion-safe:duration-150 motion-safe:ease-in"
        leave-from-class="motion-safe:opacity-100"
        leave-to-class="motion-safe:opacity-0"
      >
        <div
          v-if="mobileMenuOpen"
          id="mobile-menu"
          class="border-t border-[#232B37] bg-[#0B0E14] px-6 py-4 md:hidden"
        >
          <ul class="flex flex-col gap-1">
            <li v-for="link in t.navLinks" :key="link.id">
              <button
                @click="scrollToSection(link.id)"
                class="block w-full rounded-md px-3 py-3 text-left text-base text-[#99A3B1] transition-colors hover:bg-[#161B25] hover:text-[#E7EBF0] focus-visible:outline focus-visible:outline-2 focus-visible:outline-[#E8B85C]"
              >
                {{ link.label }}
              </button>
            </li>
            <li class="pt-2">
              <a
                href="mailto:dev.paferreira@gmail.com"
                class="block rounded-md border border-[#E8B85C]/50 px-3 py-3 text-center text-sm font-medium text-[#E8B85C]"
              >
                {{ t.contactMe }}
              </a>
            </li>
          </ul>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- ============ ABOUT / HERO ============ -->
      <section
        id="about"
        class="relative overflow-hidden border-b border-[#232B37] px-6 py-20 sm:py-28"
      >
        <div
          class="mx-auto grid max-w-6xl items-center gap-16 lg:grid-cols-[1.1fr_0.9fr]"
        >
          <div>
            <h1
              class="text-4xl font-semibold leading-tight tracking-tight text-[#E7EBF0] sm:text-5xl lg:text-6xl"
            >
              {{ t.heroTitleLead }} <span class="text-[#67717F]">—</span
              ><br class="hidden sm:block" />
              {{ t.heroTitleTrail
              }}<span class="text-[#E8B85C]">{{ t.heroTitleAccent }}</span>
            </h1>

            <p class="mt-6 max-w-xl text-lg leading-relaxed text-[#99A3B1]">
              {{ t.heroP1 }}
            </p>

            <div class="mt-10 flex flex-wrap items-center gap-4">
              <button
                @click="scrollToSection('projects')"
                class="rounded-md bg-[#E8B85C] px-6 py-3 text-sm font-semibold text-[#0B0E14] transition-transform motion-safe:hover:-translate-y-0.5 hover:bg-[#f0c576] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#E8B85C]"
              >
                {{ t.viewProjects }}
              </button>
              <a
                href="mailto:dev.paferreira@gmail.com"
                class="rounded-md border border-[#232B37] px-6 py-3 text-sm font-semibold text-[#E7EBF0] transition-colors hover:border-[#E8B85C]/60 hover:text-[#E8B85C] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#E8B85C]"
              >
                {{ t.contactMe }}
              </a>
            </div>

            <ul
              class="mt-10 flex items-center gap-5 text-[#67717F]"
              aria-label="Social links"
            >
              <li>
                <a
                  href="https://github.com/pedrof-2203"
                  class="transition-colors hover:text-[#E8B85C]"
                  aria-label="GitHub profile"
                >
                  <svg
                    class="h-5 w-5"
                    viewBox="0 0 24 24"
                    fill="currentColor"
                    aria-hidden="true"
                  >
                    <path
                      d="M12 .5C5.65.5.5 5.65.5 12c0 5.08 3.29 9.39 7.86 10.91.57.1.78-.25.78-.55 0-.27-.01-1.17-.02-2.12-3.2.7-3.88-1.35-3.88-1.35-.52-1.33-1.28-1.68-1.28-1.68-1.04-.71.08-.7.08-.7 1.15.08 1.76 1.18 1.76 1.18 1.03 1.76 2.7 1.25 3.36.96.1-.75.4-1.25.73-1.54-2.55-.29-5.24-1.28-5.24-5.68 0-1.26.45-2.29 1.18-3.09-.12-.29-.51-1.46.11-3.05 0 0 .96-.31 3.15 1.18a10.9 10.9 0 0 1 5.73 0c2.19-1.49 3.15-1.18 3.15-1.18.62 1.59.23 2.76.11 3.05.74.8 1.18 1.83 1.18 3.09 0 4.41-2.7 5.38-5.27 5.67.42.36.78 1.07.78 2.16 0 1.56-.01 2.82-.01 3.2 0 .3.2.66.79.55A10.52 10.52 0 0 0 23.5 12c0-6.35-5.15-11.5-11.5-11.5Z"
                    />
                  </svg>
                </a>
              </li>
              <li>
                <a
                  href="https://www.linkedin.com/in/pedro-antonio-f/"
                  class="transition-colors hover:text-[#E8B85C]"
                  aria-label="LinkedIn profile"
                >
                  <svg
                    class="h-5 w-5"
                    viewBox="0 0 24 24"
                    fill="currentColor"
                    aria-hidden="true"
                  >
                    <path
                      d="M20.45 20.45h-3.55v-5.57c0-1.33-.02-3.04-1.85-3.04-1.86 0-2.14 1.45-2.14 2.94v5.67H9.36V9h3.41v1.56h.05c.47-.9 1.63-1.85 3.36-1.85 3.6 0 4.27 2.37 4.27 5.45v6.29ZM5.34 7.43a2.06 2.06 0 1 1 0-4.12 2.06 2.06 0 0 1 0 4.12ZM7.12 20.45H3.56V9h3.56v11.45Z"
                    />
                  </svg>
                </a>
              </li>
              <li>
                <a
                  href="mailto:dev.paferreira@gmail.com"
                  class="transition-colors hover:text-[#E8B85C]"
                  aria-label="Send an email"
                >
                  <svg
                    class="h-5 w-5"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="1.75"
                    aria-hidden="true"
                  >
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      d="M2.25 6.75c0-.83.67-1.5 1.5-1.5h16.5c.83 0 1.5.67 1.5 1.5v10.5c0 .83-.67 1.5-1.5 1.5H3.75c-.83 0-1.5-.67-1.5-1.5V6.75Z"
                    />
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      d="m3 7 9 6 9-6"
                    />
                  </svg>
                </a>
              </li>
            </ul>
          </div>

          <!-- Signature visual: layered architecture rings, standing in for a portrait -->
          <div
            class="relative mx-auto flex h-72 w-72 items-center justify-center sm:h-80 sm:w-80"
            role="img"
            :aria-label="t.diagramAlt"
          >
            <div
              class="absolute inset-0 rounded-full border border-dashed border-[#232B37] motion-safe:animate-[spin_28s_linear_infinite]"
            ></div>
            <div
              class="absolute inset-6 rounded-full border border-[#2c3644] motion-safe:animate-[spin_20s_linear_infinite] [animation-direction:reverse]"
            ></div>
            <div
              class="absolute inset-14 rounded-full border border-[#E8B85C]/40 bg-[#12161F]"
            ></div>
            <div
              class="absolute inset-24 flex items-center justify-center rounded-full bg-[#E8B85C]/10 ring-1 ring-[#E8B85C]/50"
            >
              <span
                class="font-['JetBrains_Mono',monospace] text-xs font-medium text-[#E8B85C]"
                >{{ t.diagramDomain }}</span
              >
            </div>
            <span
              class="absolute left-1 top-8 font-['JetBrains_Mono',monospace] text-[10px] uppercase tracking-widest text-[#67717F]"
              >{{ t.diagramInfra }}</span
            >
            <span
              class="absolute bottom-8 right-1 font-['JetBrains_Mono',monospace] text-[10px] uppercase tracking-widest text-[#67717F]"
              >{{ t.diagramApp }}</span
            >
          </div>
        </div>
      </section>

      <!-- ============ PROFESSIONAL PATH ============ -->
      <section
        id="path"
        class="border-b border-[#232B37] bg-[#0d1119] px-6 py-20 sm:py-28"
      >
        <div class="mx-auto max-w-4xl">
          <div
            data-reveal
            class="mb-14 translate-y-4 opacity-0 motion-safe:transition motion-safe:duration-700 motion-reduce:transition-none"
          >
            <h2
              class="mt-3 text-3xl font-semibold tracking-tight text-[#E7EBF0] sm:text-4xl"
            >
              {{ t.pathTitle }}
            </h2>
            <p class="mt-3 max-w-xl text-[#99A3B1]">{{ t.pathSubtitle }}</p>
          </div>

          <ol class="relative border-l border-[#232B37] pl-8 sm:pl-10">
            <li
              v-for="job in localizedTimeline"
              :key="job.hash"
              data-reveal
              class="relative mb-14 translate-y-4 opacity-0 last:mb-0 motion-safe:transition motion-safe:duration-700 motion-reduce:transition-none"
            >
              <span
                class="absolute -left-[calc(2rem+5px)] top-1 h-2.5 w-2.5 rounded-full bg-[#E8B85C] ring-4 ring-[#0d1119] sm:-left-[calc(2.5rem+5px)]"
              ></span>

              <article
                class="rounded-lg border border-[#232B37] bg-[#12161F] p-6 transition-colors hover:border-[#E8B85C]/40 sm:p-7"
              >
                <div
                  class="flex flex-wrap items-baseline justify-between gap-2"
                >
                  <h3 class="text-lg font-semibold text-[#E7EBF0]">
                    {{ job.role }}
                  </h3>
                  <span
                    class="font-['JetBrains_Mono',monospace] text-xs text-[#67717F]"
                    >#{{ job.hash }}</span
                  >
                </div>
                <p class="mt-1 text-sm font-medium text-[#E8B85C]">
                  {{ job.org }}
                </p>
                <p class="mt-0.5 text-sm text-[#67717F]">{{ job.period }}</p>
                <p class="mt-4 leading-relaxed text-[#99A3B1]">
                  {{ job.description }}
                </p>

                <ul class="mt-4 space-y-2">
                  <li
                    v-for="point in job.points"
                    :key="point"
                    class="flex gap-2.5 text-sm leading-relaxed text-[#99A3B1]"
                  >
                    <span
                      class="mt-2 h-1 w-1 shrink-0 rounded-full bg-[#67717F]"
                    ></span>
                    {{ point }}
                  </li>
                </ul>

                <div class="mt-5 flex flex-wrap gap-2">
                  <span
                    v-for="tech in job.stack"
                    :key="tech"
                    class="rounded border border-[#232B37] bg-[#0d1119] px-2.5 py-1 font-['JetBrains_Mono',monospace] text-xs text-[#99A3B1]"
                  >
                    {{ tech }}
                  </span>
                </div>
              </article>
            </li>
          </ol>
        </div>
      </section>

      <!-- ============ EDUCATION ============ -->
      <section
        id="education"
        class="border-b border-[#232B37] px-6 py-20 sm:py-28"
      >
        <div class="mx-auto max-w-4xl">
          <div
            data-reveal
            class="mb-14 translate-y-4 opacity-0 motion-safe:transition motion-safe:duration-700 motion-reduce:transition-none"
          >
            <h2
              class="mt-3 text-3xl font-semibold tracking-tight text-[#E7EBF0] sm:text-4xl"
            >
              {{ t.educationTitle }}
            </h2>
          </div>

          <article
            v-for="entry in localizedEducation"
            :key="entry.hash"
            data-reveal
            class="translate-y-4 rounded-lg border border-[#232B37] bg-[#12161F] p-6 opacity-0 transition-colors hover:border-[#E8B85C]/40 motion-safe:duration-700 motion-safe:transition motion-reduce:transition-none sm:p-7"
          >
            <div class="flex flex-wrap items-baseline justify-between gap-2">
              <h3 class="text-lg font-semibold text-[#E7EBF0]">
                {{ entry.degree }}
              </h3>
              <span
                class="font-['JetBrains_Mono',monospace] text-xs text-[#67717F]"
                >#{{ entry.hash }}</span
              >
            </div>
            <p class="mt-1 text-sm font-medium text-[#E8B85C]">
              {{ entry.org }}
            </p>
            <p class="mt-0.5 text-sm text-[#67717F]">{{ entry.period }}</p>
            <p class="mt-4 leading-relaxed text-[#99A3B1]">
              {{ entry.description }}
            </p>

            <div class="mt-5 flex flex-wrap gap-2">
              <span
                v-for="area in entry.areas"
                :key="area"
                class="rounded border border-[#232B37] bg-[#0d1119] px-2.5 py-1 font-['JetBrains_Mono',monospace] text-xs text-[#99A3B1]"
              >
                {{ area }}
              </span>
            </div>
          </article>
        </div>
      </section>

      <!-- ============ PROJECTS ============ -->
      <section
        id="projects"
        class="border-b border-[#232B37] bg-[#0d1119] px-6 py-20 sm:py-28"
      >
        <div class="mx-auto max-w-6xl">
          <div
            data-reveal
            class="mb-14 translate-y-4 opacity-0 motion-safe:transition motion-safe:duration-700 motion-reduce:transition-none"
          >
            <h2
              class="mt-3 text-3xl font-semibold tracking-tight text-[#E7EBF0] sm:text-4xl"
            >
              {{ t.projectsTitle }}
            </h2>
            <p class="mt-3 max-w-xl text-[#99A3B1]">{{ t.projectsSubtitle }}</p>
          </div>

          <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <article
              v-for="project in localizedProjects"
              :key="project.name"
              data-reveal
              class="group flex translate-y-4 flex-col rounded-lg border border-[#232B37] bg-[#12161F] p-6 opacity-0 transition-all motion-safe:duration-700 motion-safe:transition motion-safe:hover:-translate-y-1 hover:border-[#E8B85C]/50 motion-reduce:transition-none"
            >
              <h3
                class="font-['JetBrains_Mono',monospace] text-base font-semibold text-[#E7EBF0]"
              >
                {{ project.name }}
              </h3>
              <p class="mt-3 text-sm leading-relaxed text-[#99A3B1]">
                {{ project.description }}
              </p>

              <ul class="mt-4 space-y-2">
                <li
                  v-for="feature in project.features"
                  :key="feature"
                  class="flex gap-2.5 text-sm leading-relaxed text-[#99A3B1]"
                >
                  <span
                    class="mt-2 h-1 w-1 shrink-0 rounded-full bg-[#67717F]"
                  ></span>
                  {{ feature }}
                </li>
              </ul>

              <div class="mt-5 flex flex-wrap gap-2">
                <span
                  v-for="tech in project.stack"
                  :key="tech"
                  class="rounded border border-[#232B37] bg-[#0d1119] px-2 py-1 font-['JetBrains_Mono',monospace] text-[11px] text-[#99A3B1]"
                >
                  {{ tech }}
                </span>
              </div>

              <div class="mt-6 flex gap-4 border-t border-[#232B37] pt-4">
                <a
                  :href="project.repo"
                  class="text-sm font-medium text-[#E8B85C] transition-colors hover:text-[#f0c576] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#E8B85C]"
                >
                  {{ t.sourceCode }}
                </a>
                <a
                  :href="project.demo"
                  class="text-sm font-medium text-[#67717F] transition-colors hover:text-[#E7EBF0] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#E8B85C]"
                >
                </a>
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- ============ SKILLS (supporting) ============ -->
      <section
        aria-labelledby="skills-heading"
        class="border-b border-[#232B37] px-6 py-16"
      >
        <div class="mx-auto max-w-6xl">
          <h2
            id="skills-heading"
            class="font-['JetBrains_Mono',monospace] text-xs uppercase tracking-widest text-[#67717F]"
          >
            {{ t.skillsHeading }}
          </h2>
          <ul class="mt-5 flex flex-wrap gap-2.5">
            <li
              v-for="skill in skills"
              :key="skill"
              class="rounded-full border border-[#232B37] px-3.5 py-1.5 text-sm text-[#99A3B1] transition-colors hover:border-[#E8B85C]/40 hover:text-[#E7EBF0]"
            >
              {{ skill }}
            </li>
          </ul>
        </div>
      </section>

      <!-- ============ CONTACT (supporting) ============ -->
      <section aria-labelledby="contact-heading" class="px-6 py-20 sm:py-24">
        <div class="mx-auto max-w-2xl text-center">
          <h2
            id="contact-heading"
            class="text-2xl font-semibold tracking-tight text-[#E7EBF0] sm:text-3xl"
          >
            {{ t.contactTitle }}
          </h2>
          <p class="mt-3 text-[#99A3B1]">{{ t.contactSubtitle }}</p>
          <a
            href="mailto:dev.paferreira@gmail.com"
            class="mt-8 inline-block rounded-md bg-[#E8B85C] px-6 py-3 text-sm font-semibold text-[#0B0E14] transition-transform motion-safe:hover:-translate-y-0.5 hover:bg-[#f0c576] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#E8B85C]"
          >
            dev.paferreira@gmail.com
          </a>
        </div>
      </section>
    </main>

    <!-- ============ FOOTER ============ -->
    <footer class="border-t border-[#232B37] px-6 py-8">
      <div
        class="mx-auto flex max-w-6xl flex-col items-center justify-between gap-4 text-sm text-[#67717F] sm:flex-row"
      >
        <p class="font-['JetBrains_Mono',monospace]">
          © {{ new Date().getFullYear() }} Pedro Ferreira. {{ t.footerBuilt }}
        </p>
        <ul class="flex items-center gap-5" aria-label="Social links">
          <li>
            <a
              href="https://github.com/pedrof-2203"
              class="transition-colors hover:text-[#E8B85C]"
              >GitHub</a
            >
          </li>
          <li>
            <a
              href="https://www.linkedin.com/in/pedro-antonio-f/"
              class="transition-colors hover:text-[#E8B85C]"
              >LinkedIn</a
            >
          </li>
          <li>
            <a
              href="mailto:dev.paferreira@gmail.com"
              class="transition-colors hover:text-[#E8B85C]"
              >Email</a
            >
          </li>
        </ul>
      </div>
    </footer>
  </div>
</template>
