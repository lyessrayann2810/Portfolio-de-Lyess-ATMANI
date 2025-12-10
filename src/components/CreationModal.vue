<template>
  <!-- Modal overlay covers the entire viewport.  The @click.self
       handler ensures that only clicks outside of the content area
       dismiss the modal. -->
  <div v-if="visible" class="modal-overlay" @click.self="close">
    <div class="modal-content">
      <button class="modal-close" @click="close" aria-label="Fermer">
        ×
      </button>
      <h2 class="modal-title">{{ creation.title }}</h2>
      <p><strong>Date de création :</strong> {{ creation.date }}</p>
      <p><strong>Technologies :</strong> {{ creation.technologies.join(', ') }}</p>
      <p class="modal-description">{{ creation.description }}</p>
      <div class="modal-links">
        <a
          v-if="creation.siteUrl"
          :href="creation.siteUrl"
          target="_blank"
          rel="noopener noreferrer"
        >Visiter le site</a>
        <a
          v-if="creation.pdfUrl"
          :href="creation.pdfUrl"
          target="_blank"
          rel="noopener noreferrer"
        >Voir le PDF</a>
        <a
          v-if="creation.githubUrl"
          :href="creation.githubUrl"
          target="_blank"
          rel="noopener noreferrer"
        >Repository GitHub</a>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CreationModal',
  props: {
    visible: {
      type: Boolean,
      required: true,
    },
    creation: {
      type: Object,
      default: () => ({}),
    },
  },
  emits: ['close'],
  methods: {
    close() {
      this.$emit('close')
    },
  },
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 1rem;
}
.modal-content {
  background-color: #ffffff;
  border-radius: 8px;
  padding: 2rem;
  max-width: 500px;
  width: 100%;
  position: relative;
  overflow-y: auto;
  max-height: 90vh;
}
.modal-close {
  position: absolute;
  top: 0.5rem;
  right: 0.5rem;
  border: none;
  background: transparent;
  font-size: 1.5rem;
  cursor: pointer;
}
.modal-title {
  margin-top: 0;
  color: #1e293b;
}
.modal-description {
  margin-top: 1rem;
  color: #475569;
  line-height: 1.6;
}
.modal-links {
  margin-top: 1.5rem;
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
.modal-links a {
  padding: 0.5rem 1rem;
  background-color: #1e3a8a;
  color: #ffffff;
  border-radius: 4px;
  text-decoration: none;
  transition: background-color 0.3s;
}
.modal-links a:hover {
  background-color: #3652b3;
}
</style>