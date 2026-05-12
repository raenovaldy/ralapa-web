<script setup>

</script>

<template>
    <div class="container">
        <img src="../assets/rae-model.png" class="article-image">
        <article class="article-content">
            <h2>Bikin Bisnis Makin Kece & Cuan dengan Website Profesional dari RALAPA!</h2>
            <p>
                Punya usaha tapi belum punya website? Tenang, RALAPA siap jadi sahabat digital UMKM! Kami bantu ubah bisnis Anda jadi lebih profesional, dipercaya pelanggan, dan siap bersaing di dunia digital.
            </p>
            <h4>Kenapa harus di RALAPA?</h4>
            <ul>
                <li><strong>Desain Cakep & Modern:</strong>Website anti-jadul yang bikin brand Anda terlihat berkelas.</li>
                <li><strong>Ramah di Kantong:</strong>Harga khusus UMKM, kualitas tetap juara dunia!</li>
                <li><strong>Sat-Set-Wat-Wet:</strong>Proses pengerjaan cepat tanpa ribet.</li>
                <li><strong>Tampil Oke di HP:</strong>Dijamin ringan dan lancar dibuka dari perangkat apa pun.</li>
            </ul>
            <p><b>Gak perlu pusing soal teknis!</b> Anda tinggal fokus kembangkan bisnis, biar kami yang urus "rumah digital" Anda sampai rapi dan siap dikunjungi pelanggan.</p>
        </article>
    </div>
</template>

<style scoped>
.container {
    padding: 20px;
    display: flex; /* Aligns children side-by-side */
    align-items: flex-start; /* Keeps items at the top */
    gap: 20px; /* Adds space between image and text */
}

.article-image {
  width: 180px; /* Set a fixed width or percentage */
  height: auto;
  shape-image-threshold: 50%;
}

.article-content {
  flex: 1; /* Allows the article to take up remaining space */
  justify-content: right;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.article-content p {
  font-size: 1.0em;
  line-height: 1.2;
  justify-content: space-around;
}

.article-content li {
  font-size: 1.0em;
}
</style>