<template>
  <header class="site-header">
    <div class="site-header__container">
      <!-- Logo linking back to the top of the home page -->
      <a href="#top" class="site-header__logo">
        <img :src="logo" alt="Logo du portfolio" />
      </a>
      <!-- Navigation menu with anchor links -->
      <nav class="site-header__nav">
        <ul>
          <li>
            <a href="#presentation" :class="{ active: activeSection === 'presentation' }">Présentation</a>
          </li>
          <li>
            <a href="#creations" :class="{ active: activeSection === 'creations' }">Créations</a>
          </li>
          <li>
            <a href="#contact" :class="{ active: activeSection === 'contact' }">Contact</a>
          </li>
        </ul>
      </nav>
    </div>
  </header>
</template>

<script>
export default {
  name: 'HeaderComponent',
  data() {
    return {
      logo: new URL('../assets/logo.png', import.meta.url).href,
      activeSection: '',
    }
  },
  mounted() {
    // Listen for scroll events to update the active menu item.  When the
    // user scrolls, the handler checks which section is currently
    // visible and underlines the corresponding navigation link.
    window.addEventListener('scroll', this.onScroll)
  },
  beforeUnmount() {
    window.removeEventListener('scroll', this.onScroll)
  },
  methods: {
    onScroll() {
      const sectionIds = ['presentation', 'creations', 'contact']
      const threshold = 100
      for (const id of sectionIds) {
        const el = document.getElementById(id)
        if (el) {
          const rect = el.getBoundingClientRect()
          if (rect.top <= threshold && rect.bottom - threshold > 0) {
            this.activeSection = id
            return
          }
        }
      }
      this.activeSection = ''
    },
  },
}
</script>

<style scoped>
.site-header {
  position: sticky;
  top: 0;
  width: 100%;
  background-color: #ffffff;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  z-index: 1000;
}
.site-header__container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 960px;
  padding: 0.5rem 1rem;
  margin: 0 auto;
}
.site-header__logo img {
  height: 40px;
  width: auto;
}
.site-header__nav ul {
  list-style: none;
  display: flex;
  gap: 1.5rem;
  margin: 0;
  padding: 0;
}
.site-header__nav a {
  text-decoration: none;
  color: #1e293b;
  font-weight: 500;
  position: relative;
}
.site-header__nav a::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background-color: #1e3a8a;
  transition: width 0.3s;
}
.site-header__nav a:hover::after,
.site-header__nav a.active::after {
  width: 100%;
}
</style>