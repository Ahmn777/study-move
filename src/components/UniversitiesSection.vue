<template>
<section class="universities">
  <h2>Сейчас поступают</h2>

  <div class="cards">
    <div class="card" v-for="item in universities" :key="item.title">
      <img :src="item.image" />
      <h3>{{ item.title }}</h3>
      <p>{{ item.country }}</p>
      <button>Поступить</button>
    </div>
  </div>
</section>
</template>

<script>
export default {
  data() {
    return {
      universities: [
        {
          title: "Венский университет",
          country: "Австрия",
          image: "https://images.unsplash.com/photo-1562774053-701939374585?q=80&w=800"
        },
        {
          title: "University campus",
          country: "Англия",
          image: "https://images.unsplash.com/photo-1541339907198-e08756dedf3f?q=80&w=800"
        },
        {
          title: "Harvard style",
          country: "США",
          image: "https://images.unsplash.com/photo-1523050854058-8df90110c9f1?q=80&w=800"
        },
        {
          title: "European university",
          country: "Германия",
          image: "https://images.unsplash.com/photo-1498243691581-b145c3f54a5a?q=80&w=800"
        }
      ]
    }
  }
}
</script>

<style>
.universities{
  padding:60px;
  background:#f5f5f5;
}

.cards{
  display:flex;
  gap:20px;
}

.card{
  background:white;
  padding:16px;
  border-radius:12px;
  width:260px;
}

.card img{
  width:100%;
  height:160px;
  object-fit:cover;
  border-radius:8px;
}
</style>
