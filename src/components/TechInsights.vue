<script setup>
import { computed } from 'vue'

const props = defineProps({
  topics: {
    type: Array,
    required: true
  },
  savedTopics: {
    type: Array,
    required: true
  }
})

const averageMaturity = computed(() => {
  if (props.topics.length === 0) {
    return 0
  }

  const total = props.topics.reduce((sum, topic) => sum + topic.maturity, 0)
  return Math.round(total / props.topics.length)
})

const categoryShare = computed(() => {
  if (props.topics.length === 0) {
    return []
  }

  const counts = props.topics.reduce((accumulator, topic) => {
    accumulator[topic.category] = (accumulator[topic.category] || 0) + 1
    return accumulator
  }, {})

  return Object.entries(counts)
    .map(([category, count]) => ({
      category,
      count,
      percentage: Math.round((count / props.topics.length) * 100)
    }))
    .sort((a, b) => b.count - a.count)
})
</script>

<template>
  <aside class="insights" aria-label="Topic insights">
    <h2>Insights</h2>

    <div class="stat-cards">
      <article>
        <p>Average maturity</p>
        <strong>{{ averageMaturity }}%</strong>
      </article>
      <article>
        <p>Saved topics</p>
        <strong>{{ savedTopics.length }}</strong>
      </article>
    </div>

    <h3>Category distribution</h3>
    <div v-if="categoryShare.length" class="bars">
      <div v-for="item in categoryShare" :key="item.category" class="bar-item">
        <div class="bar-label">
          <span>{{ item.category }}</span>
          <span>{{ item.percentage }}%</span>
        </div>
        <div class="bar-track">
          <div class="bar-fill" :style="{ width: `${item.percentage}%` }"></div>
        </div>
      </div>
    </div>
    <p v-else class="empty">No data to show yet.</p>
  </aside>
</template>

<style scoped>
.insights {
  border-radius: 18px;
  border: 1px solid rgba(7, 59, 76, 0.15);
  padding: 1rem;
  background: #f9fcff;
  height: fit-content;
}

h2 {
  font-size: 1.2rem;
  color: #102a43;
}

.stat-cards {
  margin-top: 0.8rem;
  display: grid;
  gap: 0.55rem;
  grid-template-columns: repeat(2, minmax(0, 1fr));
}

.stat-cards article {
  border-radius: 12px;
  background: #ffffff;
  border: 1px solid rgba(17, 85, 124, 0.12);
  padding: 0.75rem;
}

.stat-cards p {
  font-size: 0.8rem;
  color: #486581;
}

.stat-cards strong {
  margin-top: 0.2rem;
  display: block;
  color: #0a4f71;
  font-size: 1.15rem;
}

h3 {
  margin-top: 1rem;
  font-size: 0.95rem;
  color: #153243;
}

.bars {
  margin-top: 0.6rem;
  display: grid;
  gap: 0.6rem;
}

.bar-item {
  display: grid;
  gap: 0.2rem;
}

.bar-label {
  display: flex;
  justify-content: space-between;
  font-size: 0.82rem;
  color: #334e68;
}

.bar-track {
  overflow: hidden;
  height: 8px;
  border-radius: 999px;
  background: #dce8ef;
}

.bar-fill {
  height: 100%;
  background: linear-gradient(90deg, #118ab2, #06d6a0);
}

.empty {
  margin-top: 0.55rem;
  color: #627d98;
}
</style>
