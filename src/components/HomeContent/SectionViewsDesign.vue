<template>
  <section class="section-views">
    <div class="container">
      <div class="views-design">
        <div class="views-design__item">
          <div class="title">
            <h3>01. Interior design</h3>
          </div>
          <div class="description">
            <h4>Posuere urna nec tincidunt praesent egestas maecenas pharetra convallis posuere ipsum nunc aliquet
              bibendum enim consectetur adipiscing.</h4>
            <a href="#" class="learn-views-link link link-more">Learn more</a>
          </div>
        </div>
        <div class="views-design__item">
          <div class="title">
            <h3>02. Furniture design</h3>
          </div>
          <div class="description">
            <h4>Posuere urna nec tincidunt praesent egestas maecenas pharetra convallis posuere ipsum nunc aliquet
              bibendum enim consectetur adipiscing.</h4>
            <a href="#" class="learn-views-link link link-more">Learn more</a>
          </div>
        </div>
        <div class="views-design__item">
          <div class="title">
            <h3>03. Landscape design</h3>
          </div>
          <div class="description">
            <h4>Posuere urna nec tincidunt praesent egestas maecenas pharetra convallis posuere ipsum nunc aliquet
              bibendum enim consectetur adipiscing.</h4>
            <a href="#" class="learn-views-link link link-more">Learn more</a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts"></script>

<style lang="scss" scoped>
.section-views {
  background-color: #1a1e1e;
  position: relative;
  z-index: 0;
  padding: 70px 0 70px 0;

  .views-design {
    display: flex;
    flex-direction: column;
    gap: 30px;

    &__item {
      color: #fff;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-bottom: 40px;

      &:not(:last-child) {
        border-bottom: 1px solid #2e2e2e;
      }

      .description {
        max-width: 500px;

        h4 {
          color: #6D7D7D;
          padding-bottom: 10px;
        }
      }
    }
  }
}
</style>
