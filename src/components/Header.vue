<script setup></script>
<template>
  <main>
    <p>FUTURA</p>
    <nav>
      <a href="">SCIENCES ⋎</a>
      <a href="">SANTE ⋎</a>
      <a href="">TECH ⋎</a>
      <a href="">MAISON ⋎</a>
      <a href="">PLANETE ⋎</a>
    </nav>
    <button>JE M'ABONNE</button>
  </main>
</template>
<style scoped>
main {
  display: flex;
  justify-content: space-evenly;
  align-items: center;
  background: linear-gradient(to right, #be80ff, #6325ff);
  color: white;
  height: 50px;
  padding: 0px 50px;
}

p {
  font-weight: 800;
  font-size: 22px;
}

nav {
  display: flex;
  gap: 30px;
}

a {
  color: white;
}

button {
  padding: 10px 15px;
  border: none;
  background-color: #ffaf16;
  color: white;
}
</style>
