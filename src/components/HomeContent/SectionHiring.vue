<template>
  <section class="section-hiring">
    <div class="container">
      <div class="hiring">
        <img src="@/assets/about/hiring.png" alt="hiring">
        <div class="hiring-text">
          <h3>Blending creativity and functionality in every design</h3>
          <a href="#" class="hiring-link link">Hire us now</a>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts"></script>

<style lang="scss" scoped>
.section-hiring {
  position: relative;
  z-index: 1;
  margin-top: -120px;

  .hiring {
    width: 100%;
    height: 270px;
    background-color: #1e2424;
    display: flex;
    justify-content: space-between;
    border-radius: 30px 30px 0px 30px;

    img {
      object-fit: cover;
      border-radius: 30px 0px 0px 30px;
      min-width: 0;
      height: auto;
    }

    .hiring-text {
      margin-right: 100px;
      max-width: 500px;
      margin-top: 45px;

      h3 {
        color: #fff;
        margin-bottom: 30px;
      }
    }
  }
}
</style>
