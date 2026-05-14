    <script setup>

    import { ref } from 'vue'
    defineProps(['title'])

    const cardCount = ref(1);

    function increaseCount() {
      cardCount.value = cardCount.value + 1
    }

    window.addEventListener('card-increase-pressed', increaseCount)
</script>

<template>
  <div class="card-container">
  <div v-for="cardNum in cardCount" class="card" :key="cardNum">
    <h2>{{ title }}</h2>
    <h3>This UI is coming from remote app 🚀</h3>
    <p>This IS Cart {{ cardNum }} coming from remote App</p>
  </div>
  </div>
</template>


<style>
.card-container{
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
.card {
  font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
  margin: 10px;
  padding: 20px;
  background: #807979;
  border-radius: 10px;
  width: 250px;
}
h3{
  color: darkred;
  font-family: serif;
  font-size: 300;
}
p {
  color: #000;
  background-color: aliceblue;
  border-radius: 10px;

}


button {
  border-radius: 20px;
  background-color: #000;
  color: whitesmoke;
  margin-top: 10px;
}

button:hover {
  cursor: pointer;
  transform: scale(1.1);
  transition: all 1s ease;
}
</style>