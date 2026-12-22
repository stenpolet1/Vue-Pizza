<template>
  <main class="content">
    <form @submit.prevent="finish">
      <div class="content__wrapper">
        <h1 class="title title--big">Конструктор пиццы</h1>
        <DoughSelector v-model="doughId" :options="dough" />
        <SizeSelector v-model="sizeId" :options="sizes" />
        <IngredientsSelector :ingredients="ingredients" :sauces="sauces" v-model:sauce-id="sauceId"
          :counts="counts" @change="changeCount" />
        <div class="content__pizza">
          <label class="input">
            <span class="visually-hidden">Название пиццы</span>
            <input v-model.trim="name" type="text" name="pizza_name" placeholder="Введите название пиццы" />
          </label>
          <div class="content__constructor">
            <PizzaPreview :foundation-size="sizeId === 1 ? 'small' : 'big'" :sauce="sauceClass"
              :ingredients="ingredients" :counts="counts" @add="changeCount($event, 1)" />
          </div>
          <div class="content__result">
            <p>Итого: {{ total }} ₽</p>
            <button type="submit" class="button" :disabled="!canFinish">Готовьте!</button>
          </div>
          <p v-if="finished" role="status">Пицца «{{ finished }}» готова к заказу.</p>
        </div>
      </div>
    </form>
  </main>
</template>
<script setup>
import { computed, reactive, ref } from "vue";
import dough from "@/mocks/dough.json";
import ingredients from "@/mocks/ingredients.json";
import sauces from "@/mocks/sauces.json";
import sizes from "@/mocks/sizes.json";
import sauceNames from "@/common/data/sauces";
import DoughSelector from "@/modules/constructor/DoughSelector.vue";
import SizeSelector from "@/modules/constructor/SizeSelector.vue";
import IngredientsSelector from "@/modules/constructor/IngredientsSelector.vue";
import PizzaPreview from "@/modules/constructor/PizzaPreview.vue";

const doughId = ref(1);
const sizeId = ref(2);
const sauceId = ref(1);
const name = ref("");
const finished = ref("");
const counts = reactive({});
const sauceClass = computed(() => sauceNames[sauceId.value]);
const total = computed(() => {
  const base = dough.find((item) => item.id === doughId.value).price;
  const sauce = sauces.find((item) => item.id === sauceId.value).price;
  const filling = ingredients.reduce((sum, item) => sum + item.price * (counts[item.id] || 0), 0);
  return (base + sauce + filling) * sizes.find((item) => item.id === sizeId.value).multiplier;
});
const canFinish = computed(() => Boolean(name.value.trim()) && ingredients.some((item) => counts[item.id] > 0));
function changeCount(id, delta) {
  if (!ingredients.some((item) => item.id === id)) return;
  counts[id] = Math.max(0, Math.min(3, (counts[id] || 0) + delta));
  finished.value = "";
}
function finish() {
  if (canFinish.value) finished.value = name.value;
}
</script>
<style lang="scss">
@use "@/modules/constructor/constructor";
</style>
