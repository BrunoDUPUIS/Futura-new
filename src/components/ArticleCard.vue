<script setup>
const props = defineProps({ article: Object })
const categoriesColors = {
  sciences: ['#be80ff', '#6325ff'],
  sante: ['#ff6b9f', '#ff4e52'],
  planete: ['#9fcb5c', '#069849'],
  maison: ['#fa9761', '#ff5957'],
  tech: ['#49adfa', '#2a3df7'],
}
</script>
<template>
  <div class="card">
    <div><img :src="article.image" alt="" /></div>
    <div class="infoCard">
      <div>
        <span>{{ article.category.toUpperCase() }}</span> {{ article.subCategory.toUpperCase() }}
      </div>
      <div>{{ article.title }}</div>
      <div>
        <span class="date">{{ article.date }}</span>
      </div>
    </div>
  </div>
</template>
<style scoped>
.card {
  width: calc((100% - 90px) / 4);
  height: 480px;
  /* border: solid 2px orange; */
}
img {
  width: 100%;
  height: 300px;
  object-fit: cover;
  /* border: solid 1px red; */
}
span {
  color: violet;
}
.infoCard {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-top: 10px;
}
.date {
  color: rgb(220, 216, 216, 0.9);
}
</style>
