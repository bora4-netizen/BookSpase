<script setup>
defineProps({
  cartItems: {
    type: Array,
    required: true
  },
  totalBooks: {
    type: Number,
    required: true
  },
  totalPrice: {
    type: Number,
    required: true
  }
})

defineEmits([
  'increase-quantity',
  'decrease-quantity',
  'remove-book'
])
</script>

<template>
  <section id="cart" class="mx-auto max-w-7xl px-4 py-12 sm:px-6 lg:px-8">

    <!-- Cart Heading -->
    <div class="mb-8">
      <h2 class="text-2xl font-bold text-[#25251f] sm:text-3xl">
        Shopping Cart
      </h2>

      <p class="mt-2 text-gray-500">
        Your selected books and order summary.
      </p>
    </div>

    <!-- Empty Cart -->
    <div
      v-if="cartItems.length === 0"
      class="rounded-2xl border border-dashed border-gray-300 bg-white px-5 py-16 text-center"
    >
      <div class="mb-4 text-5xl">🛒</div>

      <h3 class="text-xl font-bold text-[#25251f]">
        Your Cart is Empty
      </h3>

      <p class="mt-2 text-sm text-gray-500">
        Start exploring and add your favorite books.
      </p>

      <a
        href="#books"
        class="mt-5 inline-block rounded-full bg-orange-600 px-6 py-3 text-sm font-semibold text-white hover:bg-orange-700"
      >
        Explore Books
      </a>
    </div>

    <!-- Cart Items -->
    <div v-else class="grid gap-8 lg:grid-cols-3">

      <!-- Book List -->
      <div class="space-y-4 lg:col-span-2">

        <article
          v-for="item in cartItems"
          :key="item.id"
          class="flex flex-col gap-4 rounded-2xl border border-gray-200 bg-white p-4 sm:flex-row sm:items-center"
        >
          <!-- Book Image -->
          <div class="flex h-28 w-full shrink-0 items-center justify-center rounded-xl bg-[#f5f2ed] p-3 sm:w-24">
            <img
              v-if="item.cover"
              :src="item.cover"
              :alt="item.title"
              class="h-full max-w-full object-contain"
            />

            <span v-else class="text-sm text-gray-400">
              No Cover
            </span>
          </div>

          <!-- Book Information -->
          <div class="min-w-0 flex-1">
            <h3 class="font-bold text-[#25251f]">
              {{ item.title }}
            </h3>

            <p class="mt-1 text-sm text-gray-500">
              {{ item.author }}
            </p>

            <p class="mt-2 font-bold text-orange-600">
              ${{ Number(item.price).toFixed(2) }}
            </p>
          </div>

          <!-- Quantity Controls -->
          <div class="flex items-center gap-3">
            <button
              @click="$emit('decrease-quantity', item.id)"
              class="flex h-9 w-9 items-center justify-center rounded-lg border border-gray-300 font-bold hover:bg-gray-100"
              aria-label="Decrease quantity"
            >
              −
            </button>

            <span class="min-w-6 text-center font-semibold">
              {{ item.quantity }}
            </span>

            <button
              @click="$emit('increase-quantity', item.id)"
              class="flex h-9 w-9 items-center justify-center rounded-lg border border-gray-300 font-bold hover:bg-gray-100"
              aria-label="Increase quantity"
            >
              +
            </button>
          </div>

          <!-- Subtotal and Remove -->
          <div class="flex items-center justify-between gap-4 sm:flex-col sm:items-end">
            <p class="font-bold text-[#25251f]">
              ${{ (item.price * item.quantity).toFixed(2) }}
            </p>

            <button
              @click="$emit('remove-book', item.id)"
              class="text-sm font-semibold text-red-500 hover:text-red-700"
            >
              Remove
            </button>
          </div>
        </article>

      </div>

      <!-- Order Summary -->
      <div class="h-fit rounded-2xl border border-gray-200 bg-white p-6">
        <h3 class="text-lg font-bold text-[#25251f]">
          Order Summary
        </h3>

        <div class="mt-6 space-y-4">
          <div class="flex justify-between text-sm text-gray-500">
            <span>Total Books</span>
            <span class="font-semibold text-[#25251f]">
              {{ totalBooks }}
            </span>
          </div>

          <div class="flex justify-between text-sm text-gray-500">
            <span>Subtotal</span>
            <span class="font-semibold text-[#25251f]">
              ${{ totalPrice.toFixed(2) }}
            </span>
          </div>

          <div class="border-t border-gray-200 pt-4">
            <div class="flex justify-between">
              <span class="font-bold text-[#25251f]">
                Total Price
              </span>

              <span class="text-xl font-extrabold text-orange-600">
                ${{ totalPrice.toFixed(2) }}
              </span>
            </div>
          </div>
        </div>

        <a
          href="#books"
          class="mt-6 block rounded-xl bg-orange-600 px-5 py-3 text-center font-semibold text-white transition hover:bg-orange-700"
        >
          Continue Shopping
        </a>
      </div>

    </div>
  </section>
</template>