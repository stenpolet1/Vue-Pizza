<template>
  <div class="content__ingredients">
    <div class="sheet">
      <h2 class="title title--small sheet__title">Выберите ингредиенты</h2>
      <div class="sheet__content ingredients">
        <SauceSelector
          :options="sauces"
          :model-value="sauceId"
          @update:model-value="$emit('update:sauceId', $event)"
        />
        <div class="ingredients__filling">
          <p>Начинка:</p>
          <ul class="ingredients__list">
            <li
              v-for="item in ingredients"
              :key="item.id"
              class="ingredients__item"
            >
              <AppDrag :transfer-data="item">
                <span
                  class="filling"
                  :class="`filling--${item.image.replace('filling/', '').replace('.svg', '')}`"
                  >{{ item.name }}</span
                >
              </AppDrag>
              <div class="counter counter--orange ingredients__counter">
                <button
                  type="button"
                  class="counter__button counter__button--minus"
                  :disabled="!counts[item.id]"
                  :aria-label="`Уменьшить: ${item.name}`"
                  @click="$emit('change', item.id, -1)"
                ></button>
                <input
                  type="text"
                  class="counter__input"
                  :value="counts[item.id] || 0"
                  readonly
                  :aria-label="item.name"
                />
                <button
                  type="button"
                  class="counter__button counter__button--plus"
                  :disabled="(counts[item.id] || 0) >= 3"
                  :aria-label="`Увеличить: ${item.name}`"
                  @click="$emit('change', item.id, 1)"
                ></button>
              </div>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup>
import AppDrag from "@/common/components/AppDrag.vue";
import SauceSelector from "./SauceSelector.vue";
defineProps({
  ingredients: { type: Array, required: true },
  sauces: { type: Array, required: true },
  sauceId: { type: Number, required: true },
  counts: { type: Object, required: true },
});
defineEmits(["update:sauceId", "change"]);
</script>
