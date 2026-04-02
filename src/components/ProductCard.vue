<script setup>
const props = defineProps({
  product: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['add-to-cart'])

const fullStars = Math.floor(props.product.rating)
const hasHalf = props.product.rating % 1 >= 0.5
</script>

<template>
  <article class="card" :aria-label="product.name">
    <div class="image-wrap">
      <img v-if="product.image" :src="product.image" :alt="product.name" loading="lazy" />
      <div v-else class="placeholder">No image available</div>
      <span class="badge">{{ product.badge }}</span>
    </div>

    <h3>{{ product.name }}</h3>

    <p class="price">${{ product.price.toFixed(2) }}</p>

    <p class="meta">
      <span class="stars">{{ '★'.repeat(fullStars) }}{{ hasHalf ? '☆' : '' }}</span>
      <span>{{ product.rating }} ({{ product.reviews.toLocaleString() }})</span>
    </p>

    <p v-if="product.fastDelivery" class="delivery">Fast delivery available</p>

    <div class="actions">
      <button @click="emit('add-to-cart')">Add to Cart</button>
    </div>
  </article>
</template>

<style scoped>
.card {
  display: grid;
  gap: 0.6rem;
  border-radius: 12px;
  border: 1px solid rgba(17, 24, 39, 0.14);
  background: #ffffff;
  padding: 0.75rem;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.card:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 24px rgba(15, 23, 42, 0.12);
}

.image-wrap {
  position: relative;
  border-radius: 10px;
  overflow: hidden;
  aspect-ratio: 4 / 3;
  background: #e5e7eb;
}

img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.placeholder {
  width: 100%;
  height: 100%;
  display: grid;
  place-items: center;
  font-size: 0.9rem;
  color: #475569;
  background: linear-gradient(135deg, #e5e7eb, #cbd5e1);
}

.badge {
  position: absolute;
  top: 0.5rem;
  left: 0.5rem;
  border-radius: 999px;
  padding: 0.18rem 0.55rem;
  font-size: 0.72rem;
  color: #111827;
  background: #fbbf24;
}

h3 {
  font-size: 1rem;
  line-height: 1.3;
  color: #111827;
}

.price {
  font-size: 1.2rem;
  font-weight: 700;
  color: #0f172a;
}

.meta {
  display: flex;
  gap: 0.35rem;
  flex-wrap: wrap;
  font-size: 0.82rem;
  color: #4b5563;
}

.stars {
  color: #f59e0b;
}

.delivery {
  font-size: 0.82rem;
  color: #047857;
}

button {
  border: none;
  border-radius: 10px;
  padding: 0.55rem 0.8rem;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
  color: #111827;
  background: #fcd34d;
}

.actions {
  display: grid;
  gap: 0.5rem;
}
</style>
