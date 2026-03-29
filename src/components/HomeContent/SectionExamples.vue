<template>
  <section class="section-views">
    <div class="examples">
      <div class="examples-image">
        <img src="@/assets/examples/example1.png" alt="example 1">
        <img src="@/assets/examples/example2.png" alt="example 2">
        <img src="@/assets/examples/example3.png" alt="example 3">
        <img src="@/assets/examples/example4.png" alt="example 4">
      </div>
    </div>
  </section>
</template>

<script lang="ts"></script>

<style lang="scss" scoped>
.section-views {
  position: relative;

  .examples {
    &-image {
      max-width: 100%;
      display: flex;

      img {
        flex: 1 1 0;
        min-width: 0;
        width: 100%;
        height: auto;
        object-fit: cover;
      }
    }
  }
}
</style>
