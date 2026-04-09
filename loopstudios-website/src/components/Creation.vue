<script setup>
const creations = [
  {
    name: "deep earth",
    desktop: new URL("../assets/desktop/image-deep-earth.jpg", import.meta.url)
      .href,
    mobile: new URL("../assets/mobile/image-deep-earth.jpg", import.meta.url)
      .href,
  },
  {
    name: "night arcade",
    desktop: new URL(
      "../assets/desktop/image-night-arcade.jpg",
      import.meta.url,
    ).href,
    mobile: new URL("../assets/mobile/image-night-arcade.jpg", import.meta.url)
      .href,
  },
  {
    name: "soccer team",
    desktop: new URL("../assets/desktop/image-soccer-team.jpg", import.meta.url)
      .href,
    mobile: new URL("../assets/mobile/image-soccer-team.jpg", import.meta.url)
      .href,
  },
  {
    name: "grid",
    desktop: new URL("../assets/desktop/image-grid.jpg", import.meta.url).href,
    mobile: new URL("../assets/mobile/image-grid.jpg", import.meta.url).href,
  },
  {
    name: "from up above vr",
    desktop: new URL("../assets/desktop/image-from-above.jpg", import.meta.url).href,
    mobile: new URL("../assets/mobile/image-from-above.jpg", import.meta.url).href,
  },
  {
    name: "pecket borealis",
    desktop: new URL("../assets/desktop/image-pocket-borealis.jpg", import.meta.url).href,
    mobile: new URL("../assets/mobile/image-pocket-borealis.jpg", import.meta.url).href,
  },
  {
    name: "the curiosity",
    desktop: new URL("../assets/desktop/image-curiosity.jpg", import.meta.url).href,
    mobile: new URL("../assets/mobile/image-curiosity.jpg", import.meta.url).href,
  },
  {
    name: "make it fisheye",
    desktop: new URL("../assets/desktop/image-fisheye.jpg", import.meta.url).href,
    mobile: new URL("../assets/mobile/image-fisheye.jpg", import.meta.url).href,
  },
];
</script>

<template>
  <section>
    <div class="max-w-6xl mx-auto my-32 px-6 text-gray-900 md:px-0">
      <div class="flex justify-center mb-20 md:justify-between">
        <h2 class="text-4xl text-center uppercase md:text-5xl md:text-left">
          our creations
        </h2>

        <button
          class="hidden px-10 py-2 font-bold tracking-widest uppercase border-2 border-black hover:bg-black hover:text-white"
        >
          see all
        </button>
      </div>

      <!-- CARD -->
      <div
        class="grid grid-cols-1 gap-6 md:grid-cols-4"
      >
        <div
          v-for="item in creations"
          :key="item.name"
          class="relative group overflow-hidden "
        >
          <img
            :src="item.desktop"
            class="hidden w-full duration-200 md:block group-hover:scale-110"
          />
          <!-- Mobile Image -->
          <img :src="item.mobile" class="w-full md:hidden" />
          <!-- Gradient -->
          <div
            class="absolute inset-0 bg-gradient-to-b from-transparent to-gray-900 group-hover:from-gray-200 group-hover:to-white"
          ></div>

          <!-- Text -->
          <h5
            class="absolute bottom-4 px-6 text-2xl text-white uppercase md:px-10 md:bottom-8 group-hover:scale-110 group-hover:text-black duration-200"
          >
            {{ item.name }}
          </h5>
        </div>
      </div>

    </div>

  </section>
</template>

<style scoped></style>
