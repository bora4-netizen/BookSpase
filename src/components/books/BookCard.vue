<script setup>
defineProps({
  book: {
    type: Object,
    required: true
  }
})

defineEmits(['view-detail', 'add-to-cart'])
</script>

<template>
  <article class="flex h-full flex-col rounded-2xl border border-gray-200 bg-white p-4 shadow-sm transition hover:-translate-y-1 hover:shadow-lg">

    <div class="flex h-56 items-center justify-center rounded-xl bg-[#f5f2ed] p-4">
      <img
        v-if="book.cover"
        :src="book.cover"
        :alt="book.title"
        class="h-full max-w-full object-contain"
      />
      <span v-else class="text-gray-400">No Book Cover</span>
    </div>

    <div class="flex flex-1 flex-col pt-4">
      <span class="w-fit rounded-full bg-orange-100 px-3 py-1 text-xs font-semibold text-orange-700">
        {{ book.category }}
      </span>

      <h3 class="mt-3 text-lg font-bold text-[#25251f]">
        {{ book.title }}
      </h3>

      <p class="mt-1 text-sm text-gray-500">
        {{ book.author }}
      </p>

      <div class="mt-auto pt-5">
        <p class="text-xl font-bold text-orange-600">
          ${{ Number(book.price).toFixed(2) }}
        </p>

        <div class="mt-4 flex flex-col gap-2 sm:flex-row">
          <button
            @click="$emit('view-detail', book)"
            class="flex-1 rounded-xl border border-gray-300 px-3 py-2.5 text-sm font-semibold hover:border-orange-500 hover:text-orange-600"
          >
            Details
          </button>

          <button
            @click="$emit('add-to-cart', book)"
            class="flex-1 rounded-xl bg-orange-600 px-3 py-2.5 text-sm font-semibold text-white hover:bg-orange-700"
          >
            Add to Cart
          </button>
        </div>
      </div>
    </div>

  </article>
</template>