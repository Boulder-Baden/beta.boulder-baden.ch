<template>
  <h1>Gutscheine</h1>

  <div id="drp-booking" data-gift-card="true"></div>
</template>

<script setup lang="ts">
definePageMeta({
  footer: true,
  order: 140,
  title: "Gutscheine",
});

const name = "Gutscheine";

useHead({
  script: [
    {
      id: "drp-script",
      src: "https://www.dr-plano.com/ch/static/booking-plugin/code.js",
      "data-backend-url": "https://backend.dr-plano.com",
      "data-id": "371288419",
      "data-frontend-url": "https://www.dr-plano.com/ch",
      tagPosition: "bodyClose",
    },
  ],
});
</script>

<style scoped>
@media (max-width: 767px) {
  h1 {
    font-size: clamp(var(--font-size-h2), calc(35vw / 2), var(--font-size-h1));
  }
}
</style>
