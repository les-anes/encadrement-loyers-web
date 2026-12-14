<template>
  <div class="right-part">
    <slot />
  </div>
</template>
<script setup></script>

<style lang="scss" scoped>
@use "@/assets/scss/variables.scss" as *;
.right-part {
  margin-left: 56px;
  max-width: 552px;
  width: 100%;
  font-size: 1.375rem;
  line-height: 1.55;
}

.right-part p {
  margin: 0 0 1rem;
}

.right-part p:last-child {
  margin-bottom: 0;
}

@media screen and (max-width: $mobileSize) {
  .right-part {
    margin-left: 0;
    font-size: 1.125rem;
    line-height: 1.6;
  }
}
</style>