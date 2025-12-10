<template>
  <div class="not-found">
    <img class="error-img"/>
    <h1>Oups ! Cette page est introuvable.</h1>
    <p>
      La page que vous recherchez n’existe pas ou a été déplacée. Vérifiez l’URL ou
      retournez à la page d’accueil.
    </p>
    <router-link  class="error-btn">Retour à l’accueil</router-link>
  </div>
</template>

<script>
export default {
  name: 'NotFound',
  // Import de l'image 404
  data() {
    return {
      image: '../assets/404.png',
    }
  },
}
</script>

<style scoped>
.not-found {
  text-align: center;
  padding: 4rem 1rem;
  color: #334155;
}
.error-img {
  max-width: 320px;
  margin: 0 auto 2rem auto;
}
.error-btn {
  display: inline-block;
  margin-top: 1.5rem;
  padding: 0.75rem 1.5rem;
  background-color: #1e3a8a;
  color: #ffffff;
  border-radius: 4px;
  text-decoration: none;
  transition: background-color 0.3s;
}
.error-btn:hover {
  background-color: #3652b3;
}
</style>