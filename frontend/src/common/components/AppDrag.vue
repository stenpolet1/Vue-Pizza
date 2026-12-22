<template>
  <div
    draggable="true"
    @dragstart="onDragStart"
  >
    <slot />
  </div>
</template>

<script setup>
const props = defineProps({
  transferData: {
    type: Object,
    required: true,
  },
});

const onDragStart = (event) => {
  event.dataTransfer.effectAllowed = "move";
  event.dataTransfer.dropEffect = "move";
  event.dataTransfer.setData(
    "application/json",
    JSON.stringify(props.transferData)
  );
};
</script>
