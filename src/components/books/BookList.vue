<script setup>
import { ref, computed } from 'vue'
import BookCard from './BookCard.vue'

const props = defineProps({
  books: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['view-detail', 'add-to-cart'])

// Reactive data
const searchQuery = ref('')
const selectedCategory = ref('all')

// Get categories dynamically
const categories = computed(() => {
  return [...new Set(props.books.map(book => book.category))]
})

// Filter books dynamically
const filteredBooks = computed(() => {
  return props.books.filter(book => {
    const query = searchQuery.value.toLowerCase().trim()

    const matchesSearch =
      book.title.toLowerCase().includes(query) ||
      book.category.toLowerCase().includes(query)

    const matchesCategory =
      selectedCategory.value === 'all' ||
      book.category === selectedCategory.value

    return matchesSearch && matchesCategory
  })
})

// Event handling
function handleSearch(event) {
  searchQuery.value = event.target.value
}

function handleCategoryChange(event) {
  selectedCategory.value = event.target.value
}

function clearFilters() {
  searchQuery.value = ''
  selectedCategory.value = 'all'
}
</script>

<template>
  <div>
    <!-- Search and Filter -->
    <div class="mb-8 flex flex-col gap-4 sm:flex-row">

      <!-- Search Event -->
      <input
        type="text"
        :value="searchQuery"
        @input="handleSearch"
        placeholder="Search by title or category..."
        class="w-full rounded-xl border border-gray-300 bg-white px-4 py-3 outline-none focus:border-orange-500 sm:flex-1"
      />

      <!-- Category Change Event -->
      <select
        :value="selectedCategory"
        @change="handleCategoryChange"
        class="w-full rounded-xl border border-gray-300 bg-white px-4 py-3 outline-none focus:border-orange-500 sm:w-56"
      >
        <option value="all">All Categories</option>

        <option
          v-for="category in categories"
          :key="category"
          :value="category"
        >
          {{ category }}
        </option>
      </select>
    </div>

    <!-- Book Count -->
    <p class="mb-5 text-sm text-gray-500">
      Showing {{ filteredBooks.length }} of {{ books.length }} books
    </p>

    <!-- Display Books -->
    <div
      v-if="filteredBooks.length > 0"
      class="grid grid-cols-1 gap-5 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4"
    >
      <BookCard
        v-for="book in filteredBooks"
        :key="book.id"
        :book="book"
        @view-detail="emit('view-detail', $event)"
        @add-to-cart="emit('add-to-cart', $event)"
      />
    </div>

    <!-- No Results -->
    <div
      v-else
      class="rounded-2xl border border-dashed border-gray-300 bg-white px-5 py-16 text-center"
    >
      <h3 class="text-xl font-bold text-[#25251f]">
        No Books Found
      </h3>

      <p class="mt-2 text-sm text-gray-500">
        Try another book title or category.
      </p>

      <button
        @click="clearFilters"
        class="mt-5 rounded-full bg-orange-600 px-5 py-2.5 text-sm font-semibold text-white hover:bg-orange-700"
      >
        Clear Filters
      </button>
    </div>
  </div>
</template>