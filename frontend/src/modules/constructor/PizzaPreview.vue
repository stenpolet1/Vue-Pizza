<template>
  <AppDrop @drop="onDrop">
    <div class="pizza" :class="`pizza--foundation--${foundationSize}-${sauce}`">
      <div class="pizza__wrapper">
        <template v-for="item in ingredients" :key="item.id">
          <div
            v-if="counts[item.id]"
            class="pizza__filling"
            :class="[
              `pizza__filling--${item.image.replace('filling/', '').replace('.svg', '')}`,
              {
                'pizza__filling--second': counts[item.id] === 2,
                'pizza__filling--third': counts[item.id] === 3,
              },
            ]"
          ></div>
        </template>
      </div>
    </div>
  </AppDrop>
</template>
<script setup>
import AppDrop from "@/common/components/AppDrop.vue";
defineProps({
  foundationSize: { type: String, required: true },
  sauce: { type: String, required: true },
  ingredients: { type: Array, required: true },
  counts: { type: Object, required: true },
});
const emit = defineEmits(["add"]);
const onDrop = (item) => {
  if (item && Number.isInteger(item.id)) emit("add", item.id);
};
</script>
