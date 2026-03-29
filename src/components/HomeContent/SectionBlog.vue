<template>
  <section class="section-blog">
    <div class="container">
      <div class="blog">
        <div class="blog-title">
          <h2>Blog</h2>
          <h3>The latest article</h3>
        </div>
        <div class="blog-cards">
          <div class="card-item">
            <img src="@/assets/blog/blog1.png" alt="blog 1">
            <h4>Posuere urna nec tincidunt praesent egestas maecenas.</h4>
            <a href="#" class="learn-blog-link link link-more">Learn more</a>
          </div>
          <div class="card-item">
            <img src="@/assets/blog/blog2.png" alt="blog 2">
            <h4>Posuere urna nec tincidunt praesent egestas maecenas.</h4>
            <a href="#" class="learn-blog-link link link-more">Learn more</a>
          </div>
          <div class="card-item">
            <img src="@/assets/blog/blog3.png" alt="blog 3">
            <h4>Posuere urna nec tincidunt praesent egestas maecenas.</h4>
            <a href="#" class="learn-blog-link link link-more">Learn more</a>
          </div>
        </div>
      </div>
      <div class="subscribe">
        <h3>Newsletter</h3>
        <input type="email" placeholder="Enter your email">
        <button href="submit" class="subscribe-link link link-more">Learn more</button>
      </div>
    </div>
  </section>
</template>

<script lang="ts"></script>

<style lang="scss" scoped>
.section-blog {
  position: relative;
  background-color: #1a1e1e;
  padding: 90px 0 90px 0;

  .blog {
    color: #fff;
    text-align: center;
    padding-bottom: 70px;

    &:not(:last-child) {
      border-bottom: 1px solid #2e2e2e;
    }

    .blog-cards {
      margin-top: 35px;
      display: flex;
      justify-content: space-between;
      gap: 20px;

      .card-item {
        text-align: left;

        h4 {
          margin-top: 30px;
          margin-inline: 15px;
          color: #6D7D7D;
        }

        .link {
          margin: 15px;
        }
      }
    }
  }

  .subscribe {
    margin-top: 60px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    color: #fff;

    input {
      margin-left: 190px;
      background-color: transparent;
      outline: none;
      border: 0;
      height: 40px;
      padding: 0 25px;
      border-bottom: 1px solid #6D7D7D;
      color: #fff;
      flex: 1;
      max-width: 500px;

      &::placeholder {
        font-size: 14px;
        color: #aaaaaa;
      }
    }

    button {
      margin-top: 10px;
      border: 1px solid #8e8e8e;
      border-radius: 15px;
      padding: 7px 20px 7px 20px;
    }
  }
}
</style>
