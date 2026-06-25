<script setup>
import { defineProps } from "vue";

defineProps({
  bg: {
    type: String,
    default: "bg-blue-50",
  },
});
</script>

<template>
  <div
    :class="`${bg} rounded-lg shadow-md p-6 hover:shadow-xl hover:-translate-y-1
    active:scale-105 active:shadow-xl`"
  >
    <slot></slot>
  </div>
</template>
