<script setup>
import { ref, computed } from 'vue'

import AppHeader from './components/layout/AppHeader.vue'
import AppFooter from './components/layout/AppFooter.vue'
import HeroSection from './components/home/HeroSection.vue'
import BookList from './components/books/BookList.vue'
import BookDetails from './components/books/BookDetails.vue'
import ShoppingCart from './components/cart/ShoppingCart.vue'

import { books as bookData } from './data/books.js'

// Book data
const bookList = ref(bookData)

// Shopping cart data
const cartItems = ref([])

// Selected book for details popup
const selectedBook = ref(null)

// Calculate total quantity
const totalBooks = computed(() => {
  return cartItems.value.reduce(
    (total, item) => total + item.quantity,
    0
  )
})

// Calculate total price
const totalPrice = computed(() => {
  return cartItems.value.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  )
})

// View book details
function viewBookDetails(book) {
  selectedBook.value = book
}

// Close book details
function closeBookDetails() {
  selectedBook.value = null
}

// Add book to cart
function addBookToCart(book) {
  const existingBook = cartItems.value.find(
    item => item.id === book.id
  )

  if (existingBook) {
    existingBook.quantity++
  } else {
    cartItems.value.push({
      ...book,
      quantity: 1
    })
  }
}

// Increase book quantity
function increaseBookQuantity(bookId) {
  const book = cartItems.value.find(
    item => item.id === bookId
  )

  if (book) {
    book.quantity++
  }
}

// Decrease book quantity
function decreaseBookQuantity(bookId) {
  const book = cartItems.value.find(
    item => item.id === bookId
  )

  if (!book) return

  if (book.quantity > 1) {
    book.quantity--
  } else {
    removeBookFromCart(bookId)
  }
}

// Remove book from cart
function removeBookFromCart(bookId) {
  cartItems.value = cartItems.value.filter(
    item => item.id !== bookId
  )
}
</script>

<template>
  <div class="min-h-screen bg-[#faf9f6]">

    <!-- Header -->
    <AppHeader :cart-count="totalBooks" />

    <main>
      <!-- Hero Section -->
      <HeroSection />

      <!-- Book Listing -->
      <section
        id="books"
        class="mx-auto max-w-7xl px-4 py-12 sm:px-6 lg:px-8"
      >
        <div class="mb-8">
          <h2 class="text-2xl font-bold text-[#25251f] sm:text-3xl">
            Explore Our Books
          </h2>

          <p class="mt-2 text-gray-500">
            Discover your next favorite book.
          </p>
        </div>

        <BookList
          :books="bookList"
          @view-detail="viewBookDetails"
          @add-to-cart="addBookToCart"
        />
      </section>

      <!-- Shopping Cart -->
      <ShoppingCart
        :cart-items="cartItems"
        :total-books="totalBooks"
        :total-price="totalPrice"
        @increase-quantity="increaseBookQuantity"
        @decrease-quantity="decreaseBookQuantity"
        @remove-book="removeBookFromCart"
      />
    </main>

    <!-- Footer -->
    <AppFooter />

    <!-- Book Details Popup -->
    <BookDetails
      v-if="selectedBook"
      :book="selectedBook"
      @close="closeBookDetails"
    />

  </div>
</template>