<template>
  <section class="section-author">
    <div class="container">
      <div class="author">
        <span>© Copyright by AltDesain-Studio – All right reserved.</span>
        <div class="author-links">
          <a href="#">
            <h2>Terms</h2>
          </a>
          <a href="#">
            <h2>Privacy</h2>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts"></script>

<style lang="scss" scoped>
.section-author {
  position: relative;
  background-color: #1a1e1e;
  padding: 40px 0 40px 0;

  .author {
    display: flex;
    justify-content: space-between;
    align-items: center;

    span {
      color: #fff;
    }

    .author-links {
      display: flex;
      gap: 80px;

      a {
        text-decoration: none;
        color: #fff;
      }
    }
  }
}
</style>
