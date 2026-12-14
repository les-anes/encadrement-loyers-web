<template>
  <div class="section-title">
    <h3>
      <slot />
    </h3>
  </div>
</template>
<script setup>
</script>

<style lang="scss" scoped>
@use "@/assets/scss/variables.scss" as *;

.section-title {
  max-width: 248px;
  width: 100%;
  flex-shrink: 0;
}

.section-title h3 {
  margin-top: 0;
  font-weight: 700;
  font-size: 2.375rem;
  color: #f7f7f5;
  letter-spacing: -0.31px;
  line-height: 1.15;
  overflow-wrap: break-word;
}

@media screen and (max-width: $mobileSize) {
  .section-title {
    max-width: 100%;
  }

  .section-title h3 {
    margin: 0;
    margin-bottom: 12px;
    font-size: 2rem;
    line-height: 1.15;
  }
}

@media screen and (max-width: 360px) {
  .section-title h3 {
    font-size: 1.75rem;
  }
}
</style>
