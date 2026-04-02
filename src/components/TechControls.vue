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

const emit = defineEmits(['update:searchTerm', 'update:selectedCategory', 'update:sortBy'])
</script>

<template>
  <section class="controls" aria-label="Topic controls">
    <label>
      Search topics
      <input
        :value="searchTerm"
        type="search"
        placeholder="Search AI, Cloud, Security..."
        @input="emit('update:searchTerm', $event.target.value)"
      />
    </label>

    <label>
      Category
      <select
        :value="selectedCategory"
        @change="emit('update:selectedCategory', $event.target.value)"
      >
        <option v-for="category in categories" :key="category" :value="category">{{ category }}</option>
      </select>
    </label>

    <label>
      Sort by
      <select :value="sortBy" @change="emit('update:sortBy', $event.target.value)">
        <option value="maturity">Maturity Score</option>
        <option value="newest">Newest Year</option>
        <option value="title">Title (A-Z)</option>
      </select>
    </label>
  </section>
</template>

<style scoped>
.controls {
  margin-top: 1.5rem;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 0.85rem;
}

label {
  display: grid;
  gap: 0.45rem;
  font-size: 0.9rem;
  color: #153243;
}

input,
select {
  width: 100%;
  border: 1px solid rgba(11, 63, 87, 0.2);
  border-radius: 12px;
  padding: 0.72rem 0.85rem;
  font: inherit;
  color: #102a43;
  background: #ffffff;
  transition: border-color 0.25s ease, box-shadow 0.25s ease;
}

input:focus,
select:focus {
  outline: none;
  border-color: #118ab2;
  box-shadow: 0 0 0 3px rgba(17, 138, 178, 0.18);
}
</style>
