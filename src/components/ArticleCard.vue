<script setup>
const props = defineProps({
  article: Object,
})
</script>
<template>
  <main>
    <img :src="article.image" alt="" />
    <p class="subcategory">
      <span>{{ article.category.toUpperCase() }} </span>{{ article.subCategory.toUpperCase() }}
    </p>
    <p class="title">{{ article.title }}</p>
    <p class="date">{{ article.date }}</p>
  </main>
</template>
<style scoped>
main {
  height: 480px;
  margin-top: 20px;
  width: calc((100% - 90px) / 4);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

main img {
  width: 100%;
  height: 80%;
  object-fit: cover;
}

span {
  color: #8c57fe;
  margin-right: 10px;
  font-weight: bold;
  font-size: 12px;
}

.subcategory {
  font-size: 12px;
}

.title {
  font-weight: bold;
  font-size: 12px;
  font-family: Merriweather;
}

.date {
  font-size: 10px;
  color: lightgrey;
}
</style>
