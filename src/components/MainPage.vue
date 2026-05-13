<script setup>
import Beranda from './Beranda.vue';
import Layanan from './Layanan.vue';
import Kontak from './Kontak.vue';
import Teknologi from './Teknologi.vue';

import 'bootstrap/dist/css/bootstrap.min.css'
import 'bootstrap/dist/js/bootstrap.bundle.min.js'

</script>

<template>
   <nav class="navbar navbar-expand-lg navbar-dark bg-dark shadow-sm sticky-top">
      <div class="container">
        <a class="navbar-brand fw-bold text-uppercase" href="#">
          <span class="text-primary">RE</span>PRO
        </a>

        <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link active" href="#beranda">Beranda</a></li>
          <li class="nav-item"><a class="nav-link" href="#layanan">Layanan</a></li>
          <li class="nav-item"><a class="nav-link" href="#teknologi">Teknologi</a></li>
          <li class="nav-item"><a class="nav-link" href="#kontak">Kontak</a></li>
        </ul>
      </div>
      </div>
   </nav>
      <section id="beranda"><Beranda/></section>
      <section id="layanan"><Layanan/></section>
      <section id="teknologi"><Teknologi/></section>
      <section id="kontak"><Kontak/></section>
</template>

<style scoped>
.navbar-brand { font-size: 1.5rem; }
.nav-link { font-weight: 500; transition: 0.3s; }
.nav-link:hover { color: #0d6efd !important; }
html {
  scroll-behavior: smooth;
}
</style>