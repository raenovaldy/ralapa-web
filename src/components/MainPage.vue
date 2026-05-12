<script setup>
import Beranda from './Beranda.vue';
import Layanan from './Layanan.vue';
import Kontak from './Kontak.vue';

</script>

<template>
    <header class="navbar">
        <div class="logo">RALAPA</div>
        <nav>
            <ul class="nav-links">
                <li><a href="#beranda">Beranda</a></li>
                <li><a href="#layanan">Layanan</a></li>
                <li><a href="#kontak">Kontak</a></li>
            </ul>
        </nav>
    </header>
    <Beranda />
    <Layanan />
    <Kontak />
</template>

<style scoped>
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: #01135f;
    color: white;
    padding: 10px 20px;
}
.nav-links {
  display: flex;
  list-style: none;
}
.nav-links li {
  margin-left: 10px;
}

.nav-links a {
  text-decoration: none;
  color: white;
  transition: color 0.3s;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.nav-links a:hover {
  color: #4f4f9b; /* Highlight on hover */
}

.logo {
  font-size: 1.8em;
  font-weight: bold;
  font-family:'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
</style>