<script setup>
defineProps({
  open: {
    type: Boolean,
    required: true
  },
  items: {
    type: Array,
    required: true
  },
  subtotal: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['close', 'increase', 'decrease'])
</script>

<template>
  <transition name="fade">
    <div v-if="open" class="overlay" @click.self="emit('close')">
      <aside class="drawer" aria-label="Cart items">
        <header>
          <h2>Your Cart</h2>
          <button @click="emit('close')">Close</button>
        </header>

        <p v-if="!items.length" class="empty">Your cart is empty.</p>

        <ul v-else>
          <li v-for="item in items" :key="item.id">
            <div>
              <strong>{{ item.name }}</strong>
              <p>${{ item.price.toFixed(2) }} each</p>
            </div>

            <div class="qty-row">
              <button @click="emit('decrease', item.id)">-</button>
              <span>{{ item.quantity }}</span>
              <button @click="emit('increase', item.id)">+</button>
            </div>
          </li>
        </ul>

        <footer>
          <p>Subtotal</p>
          <strong>${{ subtotal }}</strong>
          <button class="checkout" :disabled="!items.length">Proceed to Checkout</button>
        </footer>
      </aside>
    </div>
  </transition>
</template>

<style scoped>
.overlay {
  position: fixed;
  inset: 0;
  z-index: 30;
  background: rgba(2, 6, 23, 0.56);
  display: flex;
  justify-content: flex-end;
}

.drawer {
  width: min(420px, 100%);
  height: 100%;
  background: #ffffff;
  padding: 1rem;
  display: grid;
  grid-template-rows: auto 1fr auto;
  gap: 0.8rem;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

header button {
  border: none;
  border-radius: 8px;
  padding: 0.4rem 0.65rem;
  font: inherit;
  cursor: pointer;
  background: #e2e8f0;
}

.empty {
  color: #6b7280;
}

ul {
  overflow: auto;
  display: grid;
  gap: 0.7rem;
}

li {
  display: flex;
  justify-content: space-between;
  gap: 0.6rem;
  border: 1px solid rgba(15, 23, 42, 0.12);
  border-radius: 10px;
  padding: 0.65rem;
}

li p {
  margin-top: 0.25rem;
  color: #6b7280;
  font-size: 0.85rem;
}

.qty-row {
  display: flex;
  align-items: center;
  gap: 0.45rem;
}

.qty-row button {
  width: 28px;
  height: 28px;
  border: none;
  border-radius: 6px;
  font: inherit;
  font-weight: 700;
  cursor: pointer;
  color: #111827;
  background: #fcd34d;
}

footer {
  border-top: 1px solid rgba(15, 23, 42, 0.1);
  padding-top: 0.8rem;
  display: grid;
  gap: 0.4rem;
}

footer p {
  color: #475569;
}

footer strong {
  font-size: 1.3rem;
}

.checkout {
  margin-top: 0.45rem;
  border: none;
  border-radius: 10px;
  padding: 0.65rem;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
  color: #0f172a;
  background: #fbbf24;
}

.checkout:disabled {
  cursor: not-allowed;
  opacity: 0.55;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
