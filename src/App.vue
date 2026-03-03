<script setup>
import Header from './components/Header.vue'
import FrontPage from './components/FrontPage.vue'
import ArticleCard from './components/ArticleCard.vue'
import Footer from './components/Footer.vue'

import articles from './assets/data/articles.json'
</script>

<template>
  <Header />

  <div class="wrapper">
    <FrontPage :articles="articles" />
    <div class="cards">
      <ArticleCard v-for="article in articles.articlesList" :key="article.id" :article="article" />
    </div>

    <Footer />
  </div>
</template>

<style scoped>
.wrapper {
  max-width: 1300px;
  margin: 0 auto;
  background-color: #f3f6f6;
}

.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 30px;
  justify-content: space-between;
  margin: 0px 80px 50px 80px;
}
</style>
