<template>
  <div class="content__diameter">
    <div class="sheet">
      <h2 class="title title--small sheet__title">Выберите размер</h2>
      <div class="sheet__content diameter">
        <label
          v-for="(item, index) in options"
          :key="item.id"
          class="diameter__input"
          :class="`diameter__input--${sizeClasses[index]}`"
        >
          <input
            type="radio"
            name="diameter"
            :value="item.id"
            :checked="modelValue === item.id"
            class="visually-hidden"
            @change="$emit('update:modelValue', item.id)"
          />
          <span>{{ item.name }}</span>
        </label>
      </div>
    </div>
  </div>
</template>
<script setup>
defineProps({
  options: { type: Array, required: true },
  modelValue: { type: Number, required: true },
});
defineEmits(["update:modelValue"]);
const sizeClasses = ["small", "normal", "big"];
</script>
