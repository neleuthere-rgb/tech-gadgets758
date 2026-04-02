<script setup>
defineProps({
  cartCount: {
    type: Number,
    required: true
  }
})

const emit = defineEmits(['open-cart'])
</script>

<template>
  <header class="shop-header">
    <div class="brand">
      <strong>Tech-Gadgets758</strong>
      <span>Prime-style marketplace</span>
    </div>

    <nav aria-label="Main navigation">
      <a href="#">Today's Deals</a>
      <a href="#">Customer Service</a>
      <a href="#">Orders</a>
    </nav>

    <button class="cart-button" @click="emit('open-cart')">
      Cart <span>{{ cartCount }}</span>
    </button>
  </header>
</template>

<style scoped>
.shop-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
  border-radius: 14px;
  padding: 0.85rem 1rem;
  color: #f9fafb;
  background: linear-gradient(90deg, #0f172a, #1e293b);
}

.brand {
  display: grid;
  line-height: 1.1;
}

.brand strong {
  font-size: 1.15rem;
}

.brand span {
  font-size: 0.78rem;
  color: #cbd5e1;
}

nav {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

a {
  color: #e2e8f0;
  text-decoration: none;
  font-size: 0.9rem;
}

a:hover {
  text-decoration: underline;
}

.cart-button {
  border: none;
  border-radius: 10px;
  padding: 0.5rem 0.8rem;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
  color: #111827;
  background: #fbbf24;
}

.cart-button span {
  margin-left: 0.4rem;
  border-radius: 999px;
  padding: 0.12rem 0.45rem;
  background: #111827;
  color: #fbbf24;
}
</style>
