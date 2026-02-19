<template>
  <footer class="footer">
    <div class="overlay">
      <h2>Study Move</h2>
      <p>Помогаем поступить в зарубежные университеты</p>

      <div class="links">
        <a href="#">Университеты</a>
        <a href="#">Страны</a>
        <a href="#">Контакты</a>
      </div>

      <span class="copy">© 2026 StudyMove</span>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background-image: url("https://images.unsplash.com/photo-1523580846011-d3a5bc25702b?w=1600");
  background-size: cover;
  background-position: center;
  padding: 80px 20px;
  color: white;
  margin-top: 80px;
}

.overlay {
  background: rgba(0,0,0,0.55);
  padding: 40px;
  border-radius: 14px;
  text-align: center;
}

.links {
  margin: 20px 0;
}

.links a {
  margin: 0 15px;
  color: white;
  text-decoration: none;
  font-weight: 500;
}

.copy {
  opacity: 0.7;
  font-size: 14px;
}
</style>
