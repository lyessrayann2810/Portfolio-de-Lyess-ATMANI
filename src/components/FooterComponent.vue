<template>
  <footer class="site-footer">
    <div class="site-footer__container">
      <!-- Social links open in new tabs.  Use aria-labels for
           accessibility. -->
      <div class="site-footer__social">
        <a
          :href="githubUrl"
          target="_blank"
          rel="noopener noreferrer"
          aria-label="GitHub"
        >
          <font-awesome-icon :icon="['fab', 'github']" />
        </a>
        <a
          :href="linkedinUrl"
          target="_blank"
          rel="noopener noreferrer"
          aria-label="LinkedIn"
        >
          <font-awesome-icon :icon="['fab', 'linkedin']" />
        </a>
      </div>
      <!-- Last updated date can be pulled from a build script or
           environment variable.  For this example we compute it
           dynamically. -->
      <div class="site-footer__updated">
        Dernière mise à jour : {{ lastUpdated }}
      </div>
    </div>
  </footer>
</template>

<script>
import { computed } from 'vue'
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { library } from '@fortawesome/fontawesome-svg-core'
import { faGithub, faLinkedin } from '@fortawesome/free-brands-svg-icons'

// Add the icons to the library so that they are available globally.  If
// you wish to use additional icons, import and add them here.
library.add(faGithub, faLinkedin)

export default {
  name: 'FooterComponent',
  components: {
    FontAwesomeIcon,
  },
  data() {
    return {
      // Lien vers votre profil GitHub.  Remplacez par un autre si nécessaire.
      githubUrl: 'https://github.com/lyessrayann2810',
      // Lien vers votre profil LinkedIn.  Si vous ne disposez pas de
      // profil ou si le lien est différent, pensez à le mettre à jour.
      linkedinUrl: 'https://www.linkedin.com/in/lyess-atmani/',
    }
  },
  computed: {
    // Compute today’s date as the last updated value.  In a real
    // application you might derive this from the latest commit or
    // environment variable.
    lastUpdated() {
      const now = new Date()
      const day = String(now.getDate()).padStart(2, '0')
      const month = String(now.getMonth() + 1).padStart(2, '0')
      const year = now.getFullYear()
      return `${day}/${month}/${year}`
    },
  },
}
</script>

<style scoped>
.site-footer {
  background-color: #1e293b;
  color: #f1f5f9;
  padding: 1.5rem 1rem;
  margin-top: 4rem;
}
.site-footer__container {
  max-width: 960px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
}
.site-footer__social a {
  color: #f1f5f9;
  margin-right: 1rem;
  font-size: 1.4rem;
  transition: color 0.3s;
}
.site-footer__social a:last-child {
  margin-right: 0;
}
.site-footer__social a:hover {
  color: #60a5fa;
}
.site-footer__updated {
  margin-top: 0.5rem;
}
</style>