<script setup>
defineProps({
  topic: {
    type: Object,
    required: true
  },
  saved: {
    type: Boolean,
    required: true
  }
})

const emit = defineEmits(['toggleSaved', 'viewDetails'])
</script>

<template>
  <article class="card" :aria-label="topic.title">
    <div class="chip-row">
      <span class="chip category">{{ topic.category }}</span>
      <span class="chip muted">{{ topic.difficulty }}</span>
      <span class="chip accent">{{ topic.year }}</span>
    </div>

    <h3>{{ topic.title }}</h3>
    <p>{{ topic.summary }}</p>

    <div class="meter" role="img" :aria-label="`Maturity score ${topic.maturity}`">
      <div class="meter-fill" :style="{ width: `${topic.maturity}%` }"></div>
    </div>
    <small>{{ topic.maturity }}% maturity score</small>

    <div class="actions">
      <button class="primary" @click="emit('viewDetails')">Explore details</button>
      <button class="ghost" @click="emit('toggleSaved')">
        {{ saved ? 'Saved' : 'Save' }}
      </button>
    </div>
  </article>
</template>

<style scoped>
.card {
  display: grid;
  gap: 0.8rem;
  border-radius: 18px;
  padding: 1rem;
  background: #ffffff;
  border: 1px solid rgba(17, 85, 124, 0.15);
  box-shadow: 0 12px 24px rgba(16, 42, 67, 0.09);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 16px 32px rgba(16, 42, 67, 0.14);
}

.chip-row {
  display: flex;
  gap: 0.4rem;
  flex-wrap: wrap;
}

.chip {
  border-radius: 999px;
  padding: 0.2rem 0.6rem;
  font-size: 0.73rem;
  font-weight: 600;
}

.category {
  background: #d7f0ff;
  color: #0a4f71;
}

.muted {
  background: #e9f7ef;
  color: #21503a;
}

.accent {
  background: #ffeccc;
  color: #7a4a00;
}

h3 {
  line-height: 1.25;
  font-size: 1.2rem;
  color: #102a43;
}

p {
  color: #334e68;
}

.meter {
  width: 100%;
  height: 8px;
  border-radius: 999px;
  overflow: hidden;
  background: #dce8ef;
}

.meter-fill {
  height: 100%;
  border-radius: inherit;
  background: linear-gradient(90deg, #06d6a0, #118ab2);
}

small {
  color: #486581;
}

.actions {
  display: flex;
  gap: 0.55rem;
}

button {
  border: none;
  border-radius: 10px;
  padding: 0.55rem 0.75rem;
  font: inherit;
  cursor: pointer;
}

.primary {
  color: #f8fbff;
  background: #0a6f97;
}

.ghost {
  color: #0a6f97;
  background: #e8f5fb;
}
</style>
