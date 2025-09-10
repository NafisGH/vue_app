<script setup>
import Button from "./Button.vue";
import IconLocation from "../IconComponents/IconLocation.vue";

const emit = defineEmits({
  selectCity(payload) {
    console.log("Отправляем из CitySelect", payload);
    return payload;
  },
});

function select() {
  emit("selectCity", "London");
}
// const emit = defineEmits(["select-city"]);

// function select() {
//   emit("select-city", "London");
// }
</script>

<template>
  <Button @click="select()">
    <IconLocation />
    Изменить город
  </Button>
  <input />
  <Button>Сохранить</Button>
</template>

<style scoped>
.container {
  display: flex;
  align-items: center;
}
.button_city-select {
  border: none;
  border-radius: 10px;
  background: var(--gradient);
  padding: 14px 90px;
  font-family: var(--font);
  font-size: 20px;
  font-weight: 600;
  color: var(--primary);
  cursor: pointer;
}
.button_city-select:hover {
  background: var(--gradient-inverted);
}
</style>
