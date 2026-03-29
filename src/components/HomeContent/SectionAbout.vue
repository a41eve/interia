<template>
  <section class="section-about">
    <div class="container">
      <div class="about-title">
        <h2>About</h2>
        <h3>We are the best interior design studio in london</h3>
        <h4>Posuere urna nec tincidunt praesent. Egestas maecenas pharetra convallis posuere. Ipsum nunc aliquet
          bibendum enim. Sem integer vitae justo eget magna fermentum iaculis eu non.</h4>
      </div>
      <div class="about-statistic">
        <div class="statistic-images">
          <img src="@/assets/about/about1.png" alt="about 1">
          <img src="@/assets/about/about2.png" alt="about 2">
        </div>
        <div class="statistic-numbers">
          <div class="learn-about">
            <img src="@/assets/about/about3.png" alt="about 3">
            <a href="#" class="learn-link link">Learn about</a>
          </div>
          <div class="numbers-about">
            <div class="numbers-item">
              <h5>2K+</h5>
              <span>Project <span class="break">done</span></span>
            </div>
            <div class="numbers-item">
              <h5>20+</h5>
              <span>Pro <span class="break">teams</span></span>
            </div>
            <div class="numbers-item">
              <h5>300+</h5>
              <span>Global <span class="break">clients</span></span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts"></script>

<style lang="scss" scoped>
.section-about {
  margin-top: 630px;
  background-color: #1a1e1e;
  padding: 50px 0 200px 0;

  .about-title {
    color: #fff;

    h4 {
      margin-top: 10px;
      max-width: 470px;
    }
  }

  .about-statistic {
    display: flex;
    align-items: flex-start;
    margin-top: 50px;

    .statistic-images {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 23px;

      img {
        width: 240px;
        height: 430px;
        min-width: 0;
        object-fit: cover;
      }
    }

    .statistic-numbers {
      flex: 1;
      display: flex;
      justify-content: flex-start;
      flex-direction: column;
      margin-left: 20px;

      .learn-about {
        width: 100%;
        display: flex;
        justify-content: space-between;
        align-items: flex-end;
      }

      .numbers-about {
        display: flex;
        justify-content: space-between;
        padding: 0 40px;
        align-items: flex-end;

        .numbers-item {
          margin-top: 60px;
          color: #fff;
          word-break: break-all;

          h5 {
            color: #6D7D7D;
          }

          span {
            margin-top: 6px;
            display: block;
            font-size: 10px;
            text-transform: uppercase;
            letter-spacing: 4px;

            .break {
              display: block;
              margin-top: 6px;
            }
          }
        }
      }
    }
  }

  .about-hiring {
    width: 100%;
    height: 270px;
    background-color: #212828;
    display: flex;
    justify-content: space-between;
    border-radius: 30px 30px 0px 30px;

    img {
      object-fit: cover;
      border-radius: 30px 0px 0px 30px;
    }

    .hiring-text {
      margin-right: 100px;
      max-width: 500px;
      margin-top: 70px;

      h3 {
        color: #fff;
        margin-bottom: 30px;
      }

      .hire-link {
        cursor: pointer;
        background-color: transparent;
        border: 1px solid #8e8e8e;
        border-radius: 15px;
        padding: 7px 20px 7px 20px;
        font-weight: 600;
        font-size: 12px;
        letter-spacing: 0.43em;
        text-transform: uppercase;
        text-decoration: none;
        color: #fff;
      }
    }
  }
}
</style>
