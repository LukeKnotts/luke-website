<template>
  <span class="pcset-wrapper">
    <slot></slot>
  </span>
</template>

<style scoped>
.pcset-wrapper {
  display: inline;

  background-color: rgb(229, 229, 229);
}
.pcset-wrapper::before {
  content: "[";
  color: green;
}
.pcset-wrapper::after {
  content: "]";
  color: green;
}
</style>
