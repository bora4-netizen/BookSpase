<script setup>
defineProps({
  book: {
    type: Object,
    required: true
  }
})

defineEmits(['close'])
</script>

<template>
  <div
    class="fixed inset-0 z-[100] flex items-center justify-center bg-black/60 p-4"
    @click.self="$emit('close')"
  >
    <div class="relative w-full max-w-2xl rounded-2xl bg-white p-6 shadow-2xl sm:p-8">

      <!-- Close Button -->
      <button
        @click="$emit('close')"
        class="absolute right-5 top-5 text-2xl text-gray-400 hover:text-red-500"
        aria-label="Close book details"
      >
        &times;
      </button>

      <h2 class="mb-6 text-2xl font-bold text-[#25251f]">
        Book Details
      </h2>

      <div class="grid gap-6 sm:grid-cols-2">

        <!-- Book Cover -->
        <div class="flex min-h-64 items-center justify-center rounded-xl bg-[#f5f2ed] p-5">
          <img
            v-if="book.cover"
            :src="book.cover"
            :alt="book.title"
            class="max-h-80 max-w-full object-contain"
          />

          <span v-else class="text-gray-400">
            No Book Cover
          </span>
        </div>

        <!-- Book Information -->
        <div class="flex flex-col justify-center">

          <span class="w-fit rounded-full bg-orange-100 px-3 py-1 text-xs font-semibold text-orange-700">
            {{ book.category }}
          </span>

          <h3 class="mt-4 text-2xl font-extrabold text-[#25251f]">
            {{ book.title }}
          </h3>

          <p class="mt-3 text-gray-500">
            Author: {{ book.author }}
          </p>

          <p class="mt-4 text-sm text-gray-500">
            Category
          </p>

          <p class="font-semibold text-[#25251f]">
            {{ book.category }}
          </p>

          <p class="mt-4 text-sm text-gray-500">
            Price
          </p>

          <p class="text-2xl font-extrabold text-orange-600">
            ${{ Number(book.price).toFixed(2) }}
          </p>

        </div>
      </div>

      <!-- Close Button -->
      <div class="mt-8 flex justify-end">
        <button
          @click="$emit('close')"
          class="rounded-xl bg-orange-600 px-6 py-3 font-semibold text-white transition hover:bg-orange-700"
        >
          Close
        </button>
      </div>

    </div>
  </div>
</template>