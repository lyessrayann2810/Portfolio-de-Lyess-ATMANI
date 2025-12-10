<template>
  <div class="creation-card" @click="onClick">
    <div class="creation-card__image-wrapper">
      <img :src="creation.image" :alt="creation.title" />
    </div>
    <h3 class="creation-card__title">{{ creation.title }}</h3>
  </div>
</template>

<script>
export default {
  name: 'CreationCard',
  props: {
    creation: {
      type: Object,
      required: true,
    },
  },
  methods: {
    onClick() {
      this.$emit('select', this.creation)
    },
  },
}
</script>

<style scoped>
.creation-card {
  background-color: #ffffff;
  border-radius: 8px;
  overflow: hidden;
  cursor: pointer;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s, box-shadow 0.3s;
}
.creation-card:hover {
  transform: translate(-4px, -4px);
  box-shadow: 6px 6px 12px rgba(0, 0, 0, 0.1);
}
.creation-card__image-wrapper {
  width: 100%;
  height: 160px;
  overflow: hidden;
}
.creation-card__image-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.creation-card__title {
  padding: 0.75rem 1rem;
  font-size: 1.1rem;
  color: #1e293b;
  margin: 0;
}
</style>