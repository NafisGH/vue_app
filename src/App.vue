<script setup>
import Button from "./components/Button.vue";
import Stat from "./components/Stat.vue";
import IconLocation from "./IconComponents/IconLocation.vue";
import CitySelect from "./components/CitySelect.vue";
import { ref } from "vue";
("./iconComponents/IconLocation.vue");
// const data = {
//   lable: "Влажность",
//   stat: "90%",
// };
const dataWether = {
  lable: "Осадки",
  stat: "0%",
};

const dataWinter = {
  lable: "Ветер",
  stat: "3км/ч",
};

let savedCity = ref("Moscow");

let data = ref({
  lable: "Влажность",
  stat: "90%",
});

let arr = ref([1, 2]);

let map = ref(
  new Map([
    ["one", 1],
    ["two", 1],
  ])
);

function getCity(city) {
  console.log("В App получаем", city);
  savedCity.value = city;
  data.value.stat = "20%";
  arr.value.push(3);
  map.value.set("three", 3);
}
</script>

<template>
  <main class="main">
    <h2>{{ savedCity }}</h2>
    <h2>{{ arr.map((a) => a + 1) }}</h2>
    <h2>{{ map }}</h2>
    <!-- <Stat v-bind:lable="data.lable" v-bind:stat="data.stat"></Stat> -->
    <Stat v-bind="data"></Stat>
    <Stat v-bind="dataWether"></Stat>
    <Stat v-bind="dataWinter"></Stat>
    <!-- <Stat lable="Ветер" stat="3км/ч"></Stat> -->

    <CitySelect @select-city="getCity">
      <IconLocation />
      Изменить город
    </CitySelect>
  </main>
</template>

<style scoped>
.main {
  background: var(--color-bg-main);
  padding: 60px 65px;
  border-radius: 25px;
}
</style>
