<template>
  <main class="home">

    <!-- Section d’accueil -->
    <section id="top" class="hero">
      <h1 class="hero__title">Lyess ATMANI</h1>
      <p class="hero__subtitle">Développeur web & créateur de solutions numériques</p>
      <p class="hero__description">
        Passionné par le développement et les technologies du web,
        j’imagine et construis des expériences numériques pour donner vie à vos idées.
      </p>
    </section>

    <!-- Présentation -->
    <section id="presentation" class="presentation">
      <h2>Présentation</h2>
      <p>
        Je m’appelle Lyess ATMANI et je suis étudiant en développement web.  
        J’ai commencé à me passionner pour la programmation en découvrant les possibilités offertes par JavaScript,
        et j’ai depuis approfondi mes compétences avec le framework Vue.js.
        À travers mes projets, je m’efforce de proposer des interfaces conviviales
        et des applications performantes répondant à des besoins concrets.
      </p>

      <p>
        Toujours curieux d’apprendre de nouvelles technologies et méthodologies,
        je travaille régulièrement sur des exercices et des projets personnels afin de consolider mes acquis
        et d’enrichir mon portfolio.
      </p>
    </section>

    <!-- Mes créations -->
    <section id="creations" class="creations">
      <h2>Mes créations</h2>
      <div class="creations__grid">
        <CreationCard
          v-for="creation in creations"
          :key="creation.id"
          :creation="creation"
          @select="openModal"
        />
      </div>

      <CreationModal
        :visible="modalVisible"
        :creation="selectedCreation"
        @close="closeModal"
      />
    </section>

    <!-- Contact -->
    <section id="contact" class="contact">
      <h2>Contact</h2>
      <p>N’hésitez pas à me contacter pour discuter d’un projet ou d’une collaboration.</p>
      <ContactForm />
    </section>

  </main>
</template>

<script>
import { ref } from 'vue'
import CreationCard from '../components/CreationCard.vue'
import CreationModal from '../components/CreationModal.vue'
import ContactForm from '../components/ContactForm.vue'

export default {
  name: 'Home',
  components: {
    CreationCard,
    CreationModal,
    ContactForm,
  },

  setup() {
    const creations = ref([
      {
        id: 1,
        title: 'TP Combats',
        date: '2025-03-10',
        technologies: ['HTML', 'CSS', 'JavaScript'],
        description:
          'Application réalisée dans le cadre d’un TP permettant de gérer des combats entre personnages.',
        image: new URL('../assets/creation1.png', import.meta.url).href,
        pdfUrl: '',
        githubUrl: 'https://github.com/lyessrayann2810/tp-combats',
      },
      {
        id: 2,
        title: 'TP Pièces autos',
        date: '2025-04-05',
        technologies: ['Vue', 'JavaScript', 'API'],
        description:
          'Projet de gestion de pièces automobiles utilisant Vue.js pour afficher dynamiquement des données.',
        image: new URL('../assets/creation2.png', import.meta.url).href,
        pdfUrl: '',
        githubUrl: 'https://github.com/lyessrayann2810/TP-Piece-autos',
      },
    ])

    const modalVisible = ref(false)
    const selectedCreation = ref(null)

    const openModal = (creation) => {
      selectedCreation.value = creation
      modalVisible.value = true
    }

    const closeModal = () => {
      modalVisible.value = false
    }

    return {
      creations,
      modalVisible,
      selectedCreation,
      openModal,
      closeModal,
    }
  },
}
</script>

<style scoped>
/* Espacement général des sections */
.home section {
  padding: 4rem 1rem;
  max-width: 960px;
  margin: 0 auto;
}

/* Bloc d’accueil */
.hero {
  text-align: center;
  background: linear-gradient(145deg, #e0f2fe, #cbd5e1);
  border-radius: 0 0 1rem 1rem;
  padding-top: 6rem;
  padding-bottom: 6rem;
}

.hero__title {
  font-size: 2.8rem;
  margin-bottom: 0.5rem;
  color: #1e3a8a;
}

.hero__subtitle {
  font-size: 1.4rem;
  margin-bottom: 1rem;
  color: #475569;
}

.hero__description {
  font-size: 1rem;
  max-width: 640px;
  margin: 0 auto;
  color: #475569;
}

/* Présentation */
.presentation h2 {
  color: #1e293b;
  margin-bottom: 1rem;
}

.presentation p {
  line-height: 1.7;
  color: #475569;
}

/* Créations */
.creations h2 {
  color: #1e293b;
  margin-bottom: 1rem;
}

.creations__grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 1.5rem;
}

/* Contact */
.contact {
  background-color: #e2e8f0;
  border-radius: 1rem;
  padding: 3rem 2rem;
}

.contact h2 {
  color: #1e293b;
  margin-bottom: 0.5rem;
}

.contact p {
  margin-bottom: 1.5rem;
  color: #475569;
}
</style>
