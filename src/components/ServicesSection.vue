<template>
  <section class="help">
    <h2>We can help you</h2>

    <div class="items">
      <div class="item" v-for="card in helpCards" :key="card.id">
        <img :src="card.image" />
        <h3>{{ card.title }}</h3>
        <p>{{ card.text }}</p>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "WeCanHelp",

  data() {
    return {
      helpCards: [
        {
          id: 1,
          title: "Подбор университета",
          text: "Поможем выбрать лучший вариант обучения",
          image: "https://images.unsplash.com/photo-1523240795612-9a054b0db644?w=600"
        },
        {
          id: 2,
          title: "Документы",
          text: "Соберем и проверим все документы",
          image: "https://images.unsplash.com/photo-1450101499163-c8848c66ca85?w=600"
        },
        {
          id: 3,
          title: "Виза",
          text: "Помощь в получении студенческой визы",
          image: "https://images.unsplash.com/photo-1521791136064-7986c2920216?w=600"
        },
        {
          id: 4,
          title: "Жилье",
          text: "Подберем общежитие или квартиру",
          image: "https://images.unsplash.com/photo-1505691938895-1758d7feb511?w=600"
        }
      ]
    };
  }
};
</script>

<style scoped>
.help {
  padding: 70px;
  background: white;
}

.items {
  display: flex;
  gap: 25px;
  flex-wrap: wrap;
}

.item {
  width: 240px;
  background: #f4f6fb;
  padding: 16px;
  border-radius: 14px;
  text-align: center;
  transition: 0.2s;
}

.item:hover {
  transform: translateY(-5px);
}

.item img {
  width: 100%;
  height: 140px;
  object-fit: cover;
  border-radius: 10px;
  margin-bottom: 10px;
}
</style>
