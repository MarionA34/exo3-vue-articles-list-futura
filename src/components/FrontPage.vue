<script setup>
const props = defineProps({
  articles: Object,
})
</script>
<template>
  <main class="relative">
    <img :src="articles.frontPage.image" alt="Lac Titan" />
    <div class="title">
      <p class="highlight">
        <span>{{ articles.frontPage.category.toUpperCase() }}</span>
        {{ articles.frontPage.subCategory.toUpperCase() }}
      </p>
      <br />
      <h1 class="highlight">{{ articles.frontPage.title }}</h1>

      <p class="teaser">{{ articles.frontPage.teaser }}</p>
    </div>
  </main>
</template>
<style scoped>
main {
  padding: 50px 50px;
  color: white;
}
img {
  height: 550px;
  width: 100%;
  object-fit: cover;
}

.relative {
  position: relative;
}

.title {
  position: absolute;
  top: 100px;
  left: 100px;
  width: 550px;
}

span {
  background: linear-gradient(to right, #be80ff, #6325ff);
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-right: 10px;
}

p:first-child {
  font-size: 12px;
  line-height: 2;
}

h1 {
  font-size: 25px;
  font-family: Merriweather;
  font-weight: bold;
  line-height: 1.5;
}

.highlight {
  display: inline;
  background-color: black;
  padding: 5px;
}

.teaser {
  margin-top: 40px;
  background-color: black;
  font-size: 12px;
  line-height: 1.5;
  padding: 20px;
  opacity: 0.7;
  width: 580px;
}
</style>
