<template>
  <div class="col-md-6 mb-4">
    <div class="card shadow-sm">
      <img :src="url" class="card-img-top" />
      <div class="card-body">
        <h5 class="card-title fw-bold">{{ titulo }}</h5>
        <p class="card-text">{{ texto }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps(['url', 'titulo', 'texto'])
</script>
