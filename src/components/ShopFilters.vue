<script setup>
defineProps({
  searchTerm: {
    type: String,
    required: true
  },
  selectedCategory: {
    type: String,
    required: true
  },
  sortBy: {
    type: String,
    required: true
  },
  categories: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['update:search-term', 'update:selected-category', 'update:sort-by'])
</script>

<template>
  <section class="filters" aria-label="Product filters">
    <label>
      Search products
      <input
        :value="searchTerm"
        type="search"
        placeholder="Search headphones, kitchen, shoes..."
        @input="emit('update:search-term', $event.target.value)"
      />
    </label>

    <label>
      Category
      <select
        :value="selectedCategory"
        @change="emit('update:selected-category', $event.target.value)"
      >
        <option v-for="category in categories" :key="category" :value="category">{{ category }}</option>
      </select>
    </label>

    <label>
      Sort by
      <select :value="sortBy" @change="emit('update:sort-by', $event.target.value)">
        <option value="featured">Featured</option>
        <option value="top-rated">Top Rated</option>
        <option value="price-low">Price: Low to High</option>
        <option value="price-high">Price: High to Low</option>
      </select>
    </label>
  </section>
</template>

<style scoped>
.filters {
  display: grid;
  gap: 0.8rem;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
}

label {
  display: grid;
  gap: 0.4rem;
  color: #334155;
  font-size: 0.9rem;
}

input,
select {
  width: 100%;
  border-radius: 10px;
  border: 1px solid rgba(15, 23, 42, 0.2);
  background: #ffffff;
  color: #111827;
  padding: 0.65rem 0.75rem;
  font: inherit;
}

input:focus,
select:focus {
  outline: none;
  border-color: #1d4ed8;
  box-shadow: 0 0 0 3px rgba(29, 78, 216, 0.18);
}
</style>
