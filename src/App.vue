<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Find copies of your portraits</h1>
    <p>Portrait photographers can check where their subjects' images are reused without permission.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Subjects' consent applies to searching, too.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
