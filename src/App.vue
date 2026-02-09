<template>
  <div class="container">
    <h2>Live Product Search</h2>

    <input
      type="text"
      v-model="search"
      placeholder="Search product..."
      class="search-input"
    />

    <ul v-if="filteredProducts.length" ref="dropdown" class="dropdown">
      <li v-for="(item, index) in filteredProducts" :key="index">
        {{ item }}
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, computed, onUpdated } from 'vue'

const search = ref('')
const dropdown = ref(null)

const products = ref([
  'Laptop',
  'Phone',
  'Keyboard',
  'Mouse',
  'Monitor',
  'Headphones',
  'Speaker',
  'Charger',
  'USB Cable'
])

const filteredProducts = computed(() => {
  return products.value.filter(item =>
    item.toLowerCase().includes(search.value.toLowerCase())
  )
})

onUpdated(() => {
  console.log('Filtered results:', filteredProducts.value)

  if (dropdown.value) {
    console.log('Dropdown height:', dropdown.value.offsetHeight + 'px')
  }
})
</script>

<style>
.container {
  width: 320px;
  margin: 50px auto;
  font-family: Arial, sans-serif;
}

.search-input {
  width: 100%;
  padding: 10px;
  font-size: 16px;
}

.dropdown {
  border: 1px solid #ccc;
  list-style: none;
  padding: 0;
  margin: 0;
}

.dropdown li {
  padding: 8px;
  border-bottom: 1px solid #eee;
}

.dropdown li:hover {
  background: #f2f2f2;
  cursor: pointer;
}
</style>
