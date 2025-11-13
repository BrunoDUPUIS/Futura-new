<script setup>
import Header from './components/Header.vue'
import FrontPage from './components/FrontPage.vue'
import ArticleCard from './components/ArticleCard.vue'
import Footer from './components/Footer.vue'
import data from './assets/data.json'
</script>

<template>
  <header><Header /></header>
  <main class="container">
    <FrontPage :data="data" :key="data.id" />
    <div class="cardList">
      <ArticleCard
        v-for="article in data.articlesList"
        :article="article"
        :key="article.id"
        :class="card"
      />
    </div>
  </main>
  <footer><Footer /></footer>
</template>

<style scoped>
.cardList {
  margin-top: 40px;
  display: flex;
  flex-wrap: wrap;
  gap: 30px;
}
</style>
