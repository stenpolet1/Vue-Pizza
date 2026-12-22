<template>
  <div class="ingredients__sauce">
    <p>Основной соус:</p>
    <label
      v-for="item in options"
      :key="item.id"
      class="radio ingredients__input"
    >
      <input
        type="radio"
        name="sauce"
        :value="item.id"
        :checked="modelValue === item.id"
        @change="$emit('update:modelValue', item.id)"
      />
      <span>{{ item.name }}</span>
    </label>
  </div>
</template>
<script setup>
defineProps({
  options: { type: Array, required: true },
  modelValue: { type: Number, required: true },
});
defineEmits(["update:modelValue"]);
</script>
