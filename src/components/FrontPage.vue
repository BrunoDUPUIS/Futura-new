<script setup>
const props = defineProps({ data: Object })
</script>
<template>
  <section id="frontPage">
    <img :src="data.frontPage.image" alt="" />

    <h2>
      <span>{{ data.frontPage.category }}</span> {{ data.frontPage.subCategory }}
    </h2>

    <h1>{{ data.frontPage.title }}</h1>
    <p>{{ data.frontPage.teaser }}</p>
  </section>
</template>
<style scoped>
#frontPage {
  height: 550px;
  /* border: solid 3px blue; */
  margin: 0 auto;
}
img {
  /* border: solid 2px yellow; */
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: bottom;

  position: relative;
}

h2 {
  position: absolute;
  top: 150px;
  left: 200px;
  background-color: black;
  color: white;
  padding: 5px;
  font-size: 25px;
}
h1 {
  position: absolute;
  top: 185px;
  left: 200px;
  background-color: black;
  color: white;
  padding: 5px;
  font-size: 40px;
  width: 810px;
  padding: 5px;
}
p {
  position: absolute;
  top: 300px;
  left: 200px;
  background-color: rgba(11, 11, 11, 0.5);
  color: white;
  padding: 15px;
  font-size: 16px;
  line-height: 25px;
  width: 810px;
}
span {
  color: blueviolet;
}
</style>
