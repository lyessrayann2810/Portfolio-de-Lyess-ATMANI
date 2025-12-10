<template>
  <form class="contact-form" @submit.prevent="submitForm">
    <div class="contact-form__field">
      <label for="name">Nom&nbsp;:</label>
      <input id="name" v-model="name" type="text" required />
    </div>
    <div class="contact-form__field">
      <label for="firstName">Prénom&nbsp;:</label>
      <input id="firstName" v-model="firstName" type="text" required />
    </div>
    <div class="contact-form__field">
      <label for="email">Email&nbsp;:</label>
      <input id="email" v-model="email" type="email" required />
    </div>
    <div class="contact-form__field">
      <label for="subject">Objet&nbsp;:</label>
      <input id="subject" v-model="subject" type="text" required />
    </div>
    <div class="contact-form__field">
      <label for="message">Message&nbsp;:</label>
      <textarea id="message" v-model="message" rows="5" required></textarea>
    </div>
    <button type="submit" class="contact-form__submit">Envoyer</button>
  </form>
</template>

<script>
export default {
  name: 'ContactForm',
  data() {
    return {
      name: '',
      firstName: '',
      email: '',
      subject: '',
      message: '',
    }
  },
  methods: {
    submitForm() {
      // Utilisez l’adresse définie dans le fichier .env ; si aucune
      // variable n’est définie (par exemple lors de la prévisualisation
      // en ligne), l’adresse par défaut est votre email personnel.
      const recipient = import.meta.env.VITE_CONTACT_EMAIL || 'lyessbastita@yahoo.fr'
      const subject = encodeURIComponent(this.subject)
      const body = encodeURIComponent(
        `Nom: ${this.name}\nPrénom: ${this.firstName}\nEmail: ${this.email}\n\n${this.message}`,
      )
      const mailto = `mailto:${recipient}?subject=${subject}&body=${body}`
      window.open(mailto, '_blank')
      // Optionally reset the form after sending.
      this.name = ''
      this.firstName = ''
      this.email = ''
      this.subject = ''
      this.message = ''
    },
  },
}
</script>

<style scoped>
.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  max-width: 480px;
}
.contact-form__field {
  display: flex;
  flex-direction: column;
}
.contact-form__field label {
  margin-bottom: 0.25rem;
  font-weight: 500;
  color: #1e293b;
}
.contact-form__field input,
.contact-form__field textarea {
  padding: 0.5rem 0.75rem;
  border: 1px solid #cbd5e1;
  border-radius: 4px;
  font-size: 1rem;
  color: #334155;
  background-color: #ffffff;
}
.contact-form__field input:focus,
.contact-form__field textarea:focus {
  outline: none;
  border-color: #60a5fa;
  box-shadow: 0 0 0 3px rgba(96, 165, 250, 0.3);
}
.contact-form__submit {
  align-self: flex-start;
  padding: 0.75rem 1.5rem;
  background-color: #1e3a8a;
  color: #ffffff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}
.contact-form__submit:hover {
  background-color: #3652b3;
}
</style>