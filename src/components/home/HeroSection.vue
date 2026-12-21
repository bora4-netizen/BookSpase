<template>
  <section class="mx-auto grid max-w-7xl items-center gap-10 px-4 py-16 sm:px-6 md:grid-cols-2 md:py-24 lg:px-8">

    <!-- Hero Content -->
    <div>
      <span class="inline-block rounded-full bg-orange-100 px-4 py-2 text-sm font-semibold text-orange-700">
        Welcome to BookSpace
      </span>

      <h1 class="mt-6 text-4xl font-extrabold leading-tight tracking-tight text-[#25251f] sm:text-5xl lg:text-6xl">
        A World of Stories,
        <span class="text-orange-600">One Book</span>
        at a Time.
      </h1>

      <p class="mt-6 max-w-lg text-base leading-7 text-gray-500 sm:text-lg">
        Discover your next favorite book. Explore inspiring stories,
        learn something new, and enjoy reading with BookSpace.
      </p>

      <div class="mt-8 flex flex-wrap gap-4">
        <a
          href="#books"
          class="rounded-full bg-orange-600 px-7 py-3.5 font-semibold text-white transition hover:bg-orange-700"
        >
          Explore Books →
        </a>

        <a
          href="#books"
          class="rounded-full border border-gray-300 px-7 py-3.5 font-semibold text-[#25251f] transition hover:border-orange-500 hover:text-orange-600"
        >
          Discover More
        </a>
      </div>

      <!-- Statistics -->
      <div class="mt-12 flex flex-wrap gap-10">
        <div>
          <h3 class="text-2xl font-extrabold text-[#25251f]">1,000+</h3>
          <p class="mt-1 text-sm text-gray-500">Books Available</p>
        </div>

        <div>
          <h3 class="text-2xl font-extrabold text-[#25251f]">500+</h3>
          <p class="mt-1 text-sm text-gray-500">Happy Readers</p>
        </div>

        <div>
          <h3 class="text-2xl font-extrabold text-[#25251f]">50+</h3>
          <p class="mt-1 text-sm text-gray-500">Categories</p>
        </div>
      </div>
    </div>

    <!-- Hero Images -->
    <div class="relative flex items-center justify-center gap-5 sm:gap-8">
      <img
        src="https://covers.openlibrary.org/b/isbn/9780735211292-L.jpg"
        alt="Atomic Habits book cover"
        class="w-36 rotate-[-8deg] rounded-lg shadow-2xl transition hover:rotate-0 sm:w-48"
      />

      <img
        src="https://covers.openlibrary.org/b/isbn/9780132350884-L.jpg"
        alt="Clean Code book cover"
        class="w-36 rotate-[8deg] rounded-lg shadow-2xl transition hover:rotate-0 sm:w-48"
      />
    </div>

  </section>
</template>