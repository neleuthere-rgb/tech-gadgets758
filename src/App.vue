<script setup>
import { computed, ref } from 'vue'
import ShopHeader from './components/ShopHeader.vue'
import ShopFilters from './components/ShopFilters.vue'
import ProductCard from './components/ProductCard.vue'
import CartDrawer from './components/CartDrawer.vue'

const imageBasePath = `${import.meta.env.BASE_URL}product-images/`

const defaultProducts = [
  {
    id: 1,
    name: 'Wireless Noise-Canceling Headphones',
    category: 'Electronics',
    price: 119.99,
    rating: 4.5,
    reviews: 2931,
    fastDelivery: true,
    badge: 'Best Seller',
    image: `${imageBasePath}headphones.jpg`
  },
  {
    id: 2,
    name: 'Smart Fitness Watch',
    category: 'Electronics',
    price: 89.0,
    rating: 4.2,
    reviews: 1240,
    fastDelivery: false,
    badge: 'Deal',
    image: `${imageBasePath}watch.jpg`
  },
  {
    id: 3,
    name: 'Ergonomic Office Chair',
    category: 'Home',
    price: 199.5,
    rating: 4.7,
    reviews: 851,
    fastDelivery: true,
    badge: 'Top Rated',
    image: `${imageBasePath}chair.jpg`
  },
  {
    id: 4,
    name: 'Portable Espresso Machine',
    category: 'Kitchen',
    price: 54.75,
    rating: 4.1,
    reviews: 447,
    fastDelivery: false,
    badge: 'Popular',
    image: `${imageBasePath}espresso.jpg`
  },
  {
    id: 5,
    name: 'Minimalist Backpack 22L',
    category: 'Fashion',
    price: 42.25,
    rating: 4.4,
    reviews: 2102,
    fastDelivery: true,
    badge: 'Best Seller',
    image: `${imageBasePath}backpack.jpg`
  },
  {
    id: 6,
    name: 'Air Fryer 5.5L Digital',
    category: 'Kitchen',
    price: 74.99,
    rating: 4.6,
    reviews: 3850,
    fastDelivery: true,
    badge: 'Deal',
    image: `${imageBasePath}air-fryer.jpg`
  },
  {
    id: 7,
    name: 'Mechanical Keyboard RGB',
    category: 'Electronics',
    price: 64.99,
    rating: 4.3,
    reviews: 1714,
    fastDelivery: true,
    badge: 'Popular',
    image: `${imageBasePath}keyboard.jpg`
  },
  {
    id: 8,
    name: 'Running Shoes Pro',
    category: 'Fashion',
    price: 58.4,
    rating: 4.0,
    reviews: 932,
    fastDelivery: false,
    badge: 'New',
    image: `${imageBasePath}shoes.jpg`
  }
]

const products = ref(defaultProducts)

const searchTerm = ref('')
const selectedCategory = ref('All')
const sortBy = ref('featured')
const cartOpen = ref(false)
const cartItems = ref([])

const categories = computed(() => ['All', ...new Set(products.value.map((product) => product.category))])

const filteredProducts = computed(() => {
  return products.value.filter((product) => {
    const matchesCategory = selectedCategory.value === 'All' || product.category === selectedCategory.value
    const normalizedSearch = searchTerm.value.trim().toLowerCase()

    if (!normalizedSearch) {
      return matchesCategory
    }

    const searchableContent = [product.name, product.category, product.badge].join(' ').toLowerCase()
    return matchesCategory && searchableContent.includes(normalizedSearch)
  })
})

const visibleProducts = computed(() => {
  const copy = [...filteredProducts.value]

  if (sortBy.value === 'price-low') {
    return copy.sort((a, b) => a.price - b.price)
  }

  if (sortBy.value === 'price-high') {
    return copy.sort((a, b) => b.price - a.price)
  }

  if (sortBy.value === 'top-rated') {
    return copy.sort((a, b) => b.rating - a.rating)
  }

  return copy.sort((a, b) => b.reviews - a.reviews)
})

const cartCount = computed(() => cartItems.value.reduce((total, item) => total + item.quantity, 0))

const cartSubtotal = computed(() => {
  const subtotal = cartItems.value.reduce((total, item) => total + item.price * item.quantity, 0)
  return subtotal.toFixed(2)
})

function addToCart(product) {
  const found = cartItems.value.find((item) => item.id === product.id)

  if (found) {
    found.quantity += 1
    return
  }

  cartItems.value = [...cartItems.value, { ...product, quantity: 1 }]
}

function updateQuantity(productId, change) {
  cartItems.value = cartItems.value
    .map((item) => {
      if (item.id !== productId) {
        return item
      }

      return {
        ...item,
        quantity: item.quantity + change
      }
    })
    .filter((item) => item.quantity > 0)
}
</script>

<template>
  <div class="page-shell">
    <ShopHeader :cart-count="cartCount" @open-cart="cartOpen = true" />

    <main class="main-layout">
      <section class="hero-strip" aria-label="Today's ecommerce deals">
        <div>
          <p class="deal-label">Daily Deals</p>
          <h1>Everything you need, delivered fast.</h1>
          <p>
            Discover trending picks, compare ratings, and add products to your cart with a shopping
            experience inspired by major online marketplaces.
          </p>
        </div>
        <button class="hero-button" @click="cartOpen = true">View Cart</button>
      </section>

      <ShopFilters
        :search-term="searchTerm"
        :selected-category="selectedCategory"
        :sort-by="sortBy"
        :categories="categories"
        @update:search-term="searchTerm = $event"
        @update:selected-category="selectedCategory = $event"
        @update:sort-by="sortBy = $event"
      />

      <section class="product-grid" aria-label="Product catalog">
        <ProductCard
          v-for="product in visibleProducts"
          :key="product.id"
          :product="product"
          @add-to-cart="addToCart(product)"
        />

        <p v-if="visibleProducts.length === 0" class="empty-state">
          No products match your filters. Try another category or search term.
        </p>
      </section>

      <section class="trust-strip" aria-label="Store benefits">
        <article>
          <h2>Fast Delivery</h2>
          <p>Eligible products arrive in as little as next day.</p>
        </article>
        <article>
          <h2>Secure Checkout</h2>
          <p>Encrypted payments and reliable order tracking.</p>
        </article>
        <article>
          <h2>Easy Returns</h2>
          <p>Return most products within 30 days, hassle-free.</p>
        </article>
      </section>
    </main>

    <CartDrawer
      :open="cartOpen"
      :items="cartItems"
      :subtotal="cartSubtotal"
      @close="cartOpen = false"
      @increase="updateQuantity($event, 1)"
      @decrease="updateQuantity($event, -1)"
    />
  </div>
</template>

<style scoped>
.hero-strip {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
  border-radius: 16px;
  padding: 1.2rem;
  background: linear-gradient(115deg, #111827, #1f2937 60%, #3b4d63 130%);
  color: #f8fafc;
}

.deal-label {
  display: inline-block;
  margin-bottom: 0.5rem;
  border-radius: 999px;
  padding: 0.25rem 0.7rem;
  font-size: 0.72rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  background: rgba(251, 191, 36, 0.22);
}

h1 {
  font-size: clamp(1.4rem, 3vw, 2rem);
  line-height: 1.15;
}

.hero-strip p {
  max-width: 64ch;
}

.hero-button {
  align-self: center;
  border: none;
  border-radius: 10px;
  padding: 0.7rem 1rem;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
  color: #111827;
  background: #fbbf24;
}

.product-grid {
  display: grid;
  gap: 0.9rem;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
}

.trust-strip {
  display: grid;
  gap: 0.75rem;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
}

.trust-strip article {
  border-radius: 12px;
  padding: 0.9rem;
  border: 1px solid rgba(17, 24, 39, 0.12);
  background: #ffffff;
}

.trust-strip h2 {
  font-size: 1rem;
  color: #111827;
}

.trust-strip p {
  margin-top: 0.3rem;
  color: #4b5563;
}

.empty-state {
  grid-column: 1 / -1;
  border-radius: 12px;
  border: 1px dashed rgba(17, 24, 39, 0.2);
  background: rgba(255, 255, 255, 0.75);
  padding: 1rem;
  text-align: center;
  color: #4b5563;
}
</style>
