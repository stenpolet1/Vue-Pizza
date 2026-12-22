<template>
  <div
    @dragover.prevent
    @drop.prevent="onDrop"
  >
    <slot />
  </div>
</template>

<script setup>
const emit = defineEmits(["drop"]);

const onDrop = (event) => {
  const data = event.dataTransfer.getData("application/json");

  if (data) {
    emit("drop", JSON.parse(data));
  }
};
</script>
