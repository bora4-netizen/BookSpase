<script setup>
defineProps({
  cartCount: {
    type: Number,
    default: 0
  }
})
</script>

<template>
  <header class="sticky top-0 z-50 border-b border-gray-200 bg-[#faf9f6]/95 backdrop-blur-md">
    <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">

      <!-- Logo -->
      <a
        href="#"
        class="text-2xl font-extrabold tracking-tight text-[#25251f]"
      >
        Book<span class="text-orange-600">Space.</span>
      </a>

      <!-- Navigation -->
      <nav class="hidden items-center gap-8 md:flex">
        <a
          href="#"
          class="font-medium text-gray-700 transition hover:text-orange-600"
        >
          Home
        </a>

        <a
          href="#books"
          class="font-medium text-gray-700 transition hover:text-orange-600"
        >
          Explore Books
        </a>
      </nav>

      <!-- Actions -->
      <div class="flex items-center gap-3">

        <!-- Shopping Cart -->
        <a
          href="#cart"
          class="relative rounded-full border border-gray-300 px-4 py-2 text-sm font-semibold text-[#25251f] transition hover:border-orange-500 hover:text-orange-600"
        >
          Cart

          <span class="ml-1 rounded-full bg-orange-600 px-2 py-0.5 text-xs text-white">
            {{ cartCount }}
          </span>
        </a>

        <!-- Get Started -->
        <a
          href="#books"
          class="hidden rounded-full bg-orange-600 px-5 py-2.5 text-sm font-semibold text-white transition hover:bg-orange-700 sm:block"
        >
          Get Started
        </a>

      </div>
    </div>
  </header>
</template>