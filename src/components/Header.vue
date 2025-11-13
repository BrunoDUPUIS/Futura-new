<script setup></script>
<template>
  <section>
    <div><h1>FUTURA</h1></div>
    <div class="menu">
      <div>
        <label for="sciences">SCIENCES</label>
        <select name="sciences" id="sciences"></select>
      </div>
      <div>
        <label for="sciences">SANTE</label>
        <select name="sciences" id="sciences"></select>
      </div>
      <div>
        <label for="sciences">TECH</label>
        <select name="sciences" id="sciences"></select>
      </div>
      <div>
        <label for="sciences">MAISON</label>
        <select name="sciences" id="sciences"></select>
      </div>
      <div>
        <label for="sciences">PLANETE</label>
        <select name="sciences" id="sciences"></select>
      </div>
    </div>
    <div><button>JE M'ABONNE</button></div>
  </section>
</template>
<style scoped>
section {
  /* border: solid 3px green; */
  display: flex;
  justify-content: space-between;
  padding: 20px;
  margin-bottom: 20px;
  background: linear-gradient(to right, #cba2f6, #6325ff);
  color: white;
  align-items: center;
  height: 60px;
}
h1 {
  font-size: 25px;
  font-family: 'Roboto', sans-serif;

  font-weight: bold;
}
label {
  font-size: 16px;
}
button {
  background-color: #feaf15;
  color: white;
  padding: 10px;
  border-radius: 5px;
}
select {
  /* border: solid 1px red; */
  background-color: transparent;
  color: white;
  border: none;
}
.menu {
  display: flex;
  gap: 20px;
}
</style>
