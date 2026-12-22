<template>
  <div class="content__dough">
    <div class="sheet">
      <h2 class="title title--small sheet__title">Выберите тесто</h2>
      <div class="sheet__content dough">
        <label
          v-for="item in options"
          :key="item.id"
          class="dough__input"
          :class="`dough__input--${item.image.replace('dough-', '').replace('.svg', '')}`"
        >
          <input
            v-model="selected"
            type="radio"
            name="dough"
            :value="item.id"
            class="visually-hidden"
          />
          <b>{{ item.name }}</b><span>{{ item.description }}</span>
        </label>
      </div>
    </div>
  </div>
</template>
<script setup>
import { computed } from "vue";
const props = defineProps({
  options: { type: Array, required: true },
  modelValue: { type: Number, required: true },
});
const emit = defineEmits(["update:modelValue"]);
const selected = computed({
  get: () => props.modelValue,
  set: (value) => emit("update:modelValue", value),
});
</script>
