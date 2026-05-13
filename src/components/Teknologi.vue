<script setup>
import 'bootstrap/dist/css/bootstrap.min.css'
import 'bootstrap'

import { ref } from 'vue'

const services = ref([
    {
        id: 1,
        title: 'Oracle',
        image: 'src/assets/tech-logo/oracle.png'
    },
    {
        id: 2,
        title: 'PostgreSQL',
        image: 'src/assets/tech-logo/postgre.png'
    },
    {
        id: 3,
        title: 'MySQL',
        image: 'src/assets/tech-logo/mysql.png'
    },
    {
        id: 4,
        title: 'Java',
        image: 'src/assets/tech-logo/java.png'
    },
    {
        id: 5,
        title: 'Nodejs',
        image: 'src/assets/tech-logo/nodejs.png'
    },
    {
        id: 6,
        title: 'Spring Boot',
        image: 'src/assets/tech-logo/springboot.png'
    },
    {
        id: 7,
        title: 'Express',
        image: 'src/assets/tech-logo/expressjs.png'
    },
    {
        id: 8,
        title: 'Vue',
        image: 'src/assets/tech-logo/vuejs.png'
    },
    {
        id: 9,
        title: 'Bootstrap',
        image: 'src/assets/tech-logo/bootstrap.png'
    }
])
</script>

<template>
    <div class="container py-5">
        <h2 class="text-center mb-5">Teknologi</h2>
        <div class="row row-cols-1 row-cols-md-3 g-4">
            <div class="col" v-for="service in services" :key="service.id">
                <img :src="service.image" class="card-img-top" :alt="service.title">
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