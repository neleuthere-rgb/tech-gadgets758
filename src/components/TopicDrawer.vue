<script setup>
defineProps({
  topic: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['close'])
</script>

<template>
  <transition name="fade">
    <div v-if="topic" class="overlay" @click.self="emit('close')">
      <section class="drawer" aria-label="Topic details">
        <button class="close" @click="emit('close')">Close</button>
        <p class="tag">{{ topic.category }} technology</p>
        <h2>{{ topic.title }}</h2>
        <p>{{ topic.summary }}</p>

        <div class="detail-group">
          <h3>Use cases</h3>
          <ul>
            <li v-for="item in topic.useCases" :key="item">{{ item }}</li>
          </ul>
        </div>

        <div class="detail-group">
          <h3>Advantages</h3>
          <ul>
            <li v-for="item in topic.pros" :key="item">{{ item }}</li>
          </ul>
        </div>

        <div class="detail-group">
          <h3>Constraints</h3>
          <ul>
            <li v-for="item in topic.cons" :key="item">{{ item }}</li>
          </ul>
        </div>

        <div class="detail-group">
          <h3>Starter resources</h3>
          <ul>
            <li v-for="item in topic.resources" :key="item">{{ item }}</li>
          </ul>
        </div>
      </section>
    </div>
  </transition>
</template>

<style scoped>
.overlay {
  position: fixed;
  inset: 0;
  z-index: 20;
  display: grid;
  place-items: center;
  background: rgba(2, 16, 29, 0.45);
  padding: 1rem;
}

.drawer {
  width: min(720px, 100%);
  max-height: 90vh;
  overflow: auto;
  border-radius: 18px;
  padding: 1.2rem;
  background: #ffffff;
  border: 1px solid rgba(17, 85, 124, 0.16);
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.22);
}

.close {
  margin-left: auto;
  display: block;
  border: none;
  border-radius: 8px;
  padding: 0.45rem 0.75rem;
  color: #f8fbff;
  background: #073b4c;
  cursor: pointer;
}

.tag {
  margin-top: 0.8rem;
  color: #0a6f97;
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

h2 {
  margin-top: 0.45rem;
  color: #102a43;
}

p {
  color: #334e68;
}

.detail-group {
  margin-top: 0.85rem;
}

h3 {
  color: #153243;
  font-size: 0.95rem;
}

ul {
  margin-top: 0.4rem;
  padding-left: 1rem;
  color: #243b53;
}

li + li {
  margin-top: 0.2rem;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
