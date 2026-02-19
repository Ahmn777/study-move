<template>
  <header class="header">
    <div class="logo">Study Move</div>

    <nav>
      <a href="#">Главная</a>
      <a href="#">Университеты</a>
      <a href="#">Контакты</a>
    </nav>

    <button>Оставить заявку</button>
  </header>
</template>

<style scoped>
.header {
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:20px 40px;
  background:white;
  box-shadow:0 2px 10px rgba(0,0,0,0.05);
}

.logo {
  font-size:24px;
  font-weight:700;
  color:#2f6bff;
}

nav a {
  margin:0 15px;
  text-decoration:none;
  color:#333;
}

button {
  background:#2f6bff;
  color:white;
  border:none;
  padding:10px 18px;
  border-radius:8px;
}
</style>
