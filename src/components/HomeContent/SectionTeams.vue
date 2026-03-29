<template>
  <section class="section-teams">
    <div class="container">
      <div class="teams">
        <div class="teams-description">
          <div class="description-title">
            <h2>Teams</h2>
            <h3>Projects are handled by professional certified teams</h3>
            <h4>Posuere urna nec tincidunt praesent egestas maecenas pharetra convallis posuere ipsum nunc aliquet
              bibendum enim consectetur adipiscing.</h4>
          </div>
          <div class="description-reviews">
            <div class="reviews-avatars">
              <div class="avatars-item">
                <img src="@/assets/reviews/avatar1.png" alt="avatar 1">
              </div>
              <div class="avatars-item">
                <img src="@/assets/reviews/avatar2.png" alt="avatar 2">
              </div>
              <div class="avatars-item">
                <img src="@/assets/reviews/avatar3.png" alt="avatar 3">
              </div>
              <div class="avatars-item">
                <img src="@/assets/reviews/avatar4.png" alt="avatar 4">
              </div>
            </div>
            <div class="reviews-rating">
              <img src="@/assets/reviews/stars.png" alt="stars">
              <span>(4.5 reviews)</span>
            </div>
          </div>
        </div>
        <div class="teams-images">
          <div class="images-item">
            <img src="@/assets/teams/teams1.png" alt="teams 1">
          </div>
          <div class="images-item">
            <img src="@/assets/teams/teams2.png" alt="teams 2">
          </div>
          <div class="images-item learn">
            <a href="#" class="learn-teams-link link">Learn teams</a>
          </div>
          <div class="images-item">
            <img src="@/assets/teams/teams3.png" alt="teams 3">
          </div>
        </div>
      </div>
      <div class="partners">
        <div class="partners-item">
          <img src="@/assets/partners/partn1.png" alt="partners 1">
        </div>
        <div class="partners-item">
          <img src="@/assets/partners/partn2.png" alt="partners 2">
        </div>
        <div class="partners-item">
          <img src="@/assets/partners/partn3.png" alt="partners 3">
        </div>
        <div class="partners-item">
          <img src="@/assets/partners/partn4.png" alt="partners 4">
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts"></script>

<style lang="scss" scoped>
.section-teams {
  background-color: #131616;
  position: relative;
  z-index: 0;
  padding: 230px 0 70px 0;
  margin-top: -150px;

  .teams {
    width: 100%;
    display: flex;
    justify-content: space-between;

    .teams-description {
      max-width: 400px;
      display: flex;
      flex-direction: column;
      color: #fff;

      h4 {
        margin-top: 20px;
      }

      .description-reviews {
        margin-top: 80px;

        .reviews-avatars {
          display: flex;

          .avatars-item {
            margin-left: -13px;
          }
        }

        .reviews-rating {
          margin-top: 10px;
          display: flex;
          align-items: center;
          gap: 10px;
          margin-left: -10px;
        }
      }
    }

    .teams-images {
      display: flex;
      justify-content: flex-end;
      gap: 20px;
      flex-wrap: wrap;

      .images-item {
        img {
          width: 274px;
          min-width: 0;
        }
      }

      .learn {
        margin-top: 115px;
      }
    }
  }

  .partners {
    margin-top: 60px;
    display: flex;
    justify-content: space-between;

    .partners-item {
      img {
        min-width: 0;
        height: auto;
      }
    }
  }
}
</style>
