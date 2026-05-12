<script setup>
import 'bootstrap/dist/css/bootstrap.min.css'
import 'bootstrap'

import { ref } from 'vue'

const services = ref([
  {
    id: 1,
    title: 'Konsultasi Sistem',
    description: 'Konsultasi untuk pengebangan sistem aplikasi yang dapat mendukung bisnis Anda.',
    image: 'src/assets/konsul.png'
  },
  {
    id: 2,
    title: 'Pengembangan Website',
    description: 'Pembuatan dan pengembangan website profesional dan responsif.',
    image: 'src/assets/webapps.png'
  },
  {
    id: 3,
    title: 'Pengembangan Aplikasi Mobile',
    description: 'Pembuatan dan pengembangan aplikasi mobile untuk Android dan iOS.',
    image: 'src/assets/mobileapps.png'
  }
])

</script>

<template>
    <div class="container py-5">
    <h2 class="text-center mb-5">Layanan Kami</h2>
    
    <!-- Row untuk menampung Cards -->
    <div class="row row-cols-1 row-cols-md-3 g-4">
      
      <!-- Loop Data Layanan -->
      <div class="col" v-for="service in services" :key="service.id">
        <div class="card h-100 shadow-sm">
          <img :src="service.image" class="card-img-top" :alt="service.title">
          <div class="card-body">
            <h5 class="card-title">{{ service.title }}</h5>
            <p class="card-text">{{ service.description }}</p>
          </div>
          <div class="card-footer bg-transparent border-top-0">
            <button class="btn btn-outline-primary w-100">Pesan Sekarang</button>
          </div>
        </div>
      </div>
      
    </div>
  </div>
</template>

<style scoped>
.card-img-top {
  height: 200px;
  object-fit: scale-down;
}
</style>