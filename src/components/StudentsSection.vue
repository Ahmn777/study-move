<template>
<section class="students">
  <h2>Фотографии студентов</h2>

  <div class="grid">
    <img
      v-for="(img, index) in studentPhotos"
      :key="index"
      :src="img"
    />
  </div>
</section>
</template>

<script>
export default {
  data() {
    return {
      studentPhotos: [
        "https://images.unsplash.com/photo-1522202176988-66273c2fd55f",
        "https://images.unsplash.com/photo-1513258496099-48168024aec0",
        "https://images.unsplash.com/photo-1503676260728-1c00da094a0b",
        "https://images.unsplash.com/photo-1523580846011-d3a5bc25702b",
        "https://images.unsplash.com/photo-1497633762265-9d179a990aa6",
        "https://images.unsplash.com/photo-1511629091441-ee46146481b6"
      ]
    }
  }
}
</script>

<style>
.students{
  padding:60px;
  background:#1c4fd7
}

.grid{
  display:flex;
  flex-wrap:wrap;
}

.students img{
  width:200px;
  height:140px;
  margin:10px;
  object-fit:cover;
  border-radius:8px
}
</style>
