<!-- <script setup lang="ts">
import { ref } from "vue";

interface NavItem {
  label: string;
  path: string;
}

const navItems: NavItem[] = [
  { label: "Início", path: "/inicio" },
  { label: "Sobre Mim", path: "/sobre-mim" },
  { label: "Trajetória", path: "/trajetoria" },
  { label: "Formação Acadêmica", path: "/formacao" },
  { label: "Projetos", path: "/projetos" },
];

const active = ref(navItems[0].path);
const menuOpen = ref(false);

function select(path: string) {
  active.value = path;
  menuOpen.value = false;
}
</script>

<template>
  <header class="navbar">
    <nav class="navbar__inner">
      <a href="/inicio" class="navbar__brand" @click.prevent="select('/inicio')">
        <span class="navbar__brand-glyph">&gt;_</span>
        <span class="navbar__brand-text">pedro<span class="navbar__brand-dim">.dev</span></span>
      </a>

      <ul class="navbar__links">
        <li v-for="item in navItems" :key="item.path">
          <a
            href="#"
            class="navbar__link"
            :class="{ 'navbar__link--active': active === item.path }"
            @click.prevent="select(item.path)"
          >
            <span class="navbar__link-slash">/</span>{{ item.label }}
          </a>
        </li>
      </ul>

      <button
        class="navbar__toggle"
        :class="{ 'navbar__toggle--open': menuOpen }"
        aria-label="Abrir menu"
        @click="menuOpen = !menuOpen"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>
    </nav>

    <ul class="navbar__mobile" :class="{ 'navbar__mobile--open': menuOpen }">
      <li v-for="item in navItems" :key="item.path">
        <a
          href="#"
          class="navbar__link navbar__link--mobile"
          :class="{ 'navbar__link--active': active === item.path }"
          @click.prevent="select(item.path)"
        >
          <span class="navbar__link-slash">/</span>{{ item.label }}
        </a>
      </li>
    </ul>
  </header>
</template>

<style scoped>
:root {
  --nav-bg: #0b1220;
  --nav-bg-soft: #0f1930;
  --nav-border: #1e293b;
  --nav-text: #e8ecf1;
  --nav-text-dim: #7d8aa3;
  --nav-accent: #5eead4;
}

* {
  box-sizing: border-box;
}

.navbar {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(11, 18, 32, 0.85);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--nav-border);
}

.navbar__inner {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0.9rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
}

.navbar__brand {
  display: flex;
  align-items: baseline;
  gap: 0.5rem;
  text-decoration: none;
  color: var(--nav-text);
  font-family: "JetBrains Mono", "Fira Code", ui-monospace, monospace;
  font-weight: 600;
  font-size: 1.05rem;
  letter-spacing: -0.02em;
}

.navbar__brand-glyph {
  color: var(--nav-accent);
  font-weight: 500;
}

.navbar__brand-dim {
  color: var(--nav-text-dim);
  font-weight: 400;
}

.navbar__links {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  list-style: none;
  margin: 0;
  padding: 0;
}

.navbar__link {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 0.15rem;
  padding: 0.5rem 0.75rem;
  border-radius: 6px;
  color: var(--nav-text-dim);
  text-decoration: none;
  font-family: "JetBrains Mono", "Fira Code", ui-monospace, monospace;
  font-size: 0.85rem;
  transition: color 0.15s ease, background-color 0.15s ease;
  white-space: nowrap;
}

.navbar__link-slash {
  color: var(--nav-accent);
  opacity: 0.7;
}

.navbar__link:hover {
  color: var(--nav-text);
  background: var(--nav-bg-soft);
}

.navbar__link--active {
  color: var(--nav-text);
}

.navbar__link--active::after {
  content: "";
  position: absolute;
  left: 0.75rem;
  right: 0.75rem;
  bottom: 0.15rem;
  height: 2px;
  background: var(--nav-accent);
  border-radius: 2px;
  animation: navbar-blink 1.6s steps(1) infinite;
}

@keyframes navbar-blink {
  0%, 55% { opacity: 1; }
  56%, 100% { opacity: 0.25; }
}

.navbar__toggle {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 32px;
  height: 32px;
  background: transparent;
  border: none;
  cursor: pointer;
  padding: 0;
}

.navbar__toggle span {
  display: block;
  height: 2px;
  background: var(--nav-text);
  border-radius: 2px;
  transition: transform 0.2s ease, opacity 0.2s ease;
}

.navbar__toggle--open span:nth-child(1) {
  transform: translateY(7px) rotate(45deg);
}
.navbar__toggle--open span:nth-child(2) {
  opacity: 0;
}
.navbar__toggle--open span:nth-child(3) {
  transform: translateY(-7px) rotate(-45deg);
}

.navbar__mobile {
  display: none;
  list-style: none;
  margin: 0;
  padding: 0.5rem 1.5rem 1rem;
  flex-direction: column;
  gap: 0.15rem;
  border-top: 1px solid var(--nav-border);
}

.navbar__link--mobile {
  width: 100%;
  padding: 0.65rem 0.75rem;
}

@media (max-width: 768px) {
  .navbar__links {
    display: none;
  }
  .navbar__toggle {
    display: flex;
  }
  .navbar__mobile--open {
    display: flex;
  }
}
</style> -->