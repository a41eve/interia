<template>
  <footer>
    <div class="container">
      <div class="footer">
        <div class="footer-up">
          <div class="navigation">
            <nav class="nav-menu">
              <ul class="nav-list">
                <li class="nav-link">
                  <a href="#">home</a>
                </li>
                <li class="nav-link">
                  <a href="#">about</a>
                </li>
                <li class="nav-link">
                  <a href="#">services</a>
                </li>
                <li class="nav-link">
                  <a href="#">team</a>
                </li>
                <li class="nav-link">
                  <a href="#">blog</a>
                </li>
                <li class="nav-link">
                  <a href="#">contact</a>
                </li>
              </ul>
            </nav>
          </div>
          <div class="footer-logo">
            <a href="#">
              <span>INTERIA</span>
            </a>
          </div>
        </div>
        <div class="footer-social">
          <div class="social-images">
            <img src="@/assets/social/FaceBook.png" alt="FaceBook">
            <img src="@/assets/social/Twitter.png" alt="Twitter">
            <img src="@/assets/social/Linkedin.png" alt="Linkedin">
            <img src="@/assets/social/Instagram.png" alt="Instagram">
          </div>
          <div class="social-text">
            <span>Posuere urna nec tincidunt praesent
              egestas maecenas pharetra convallis posuere ipsum nunc.</span>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script lang="ts">
export default {
  name: 'HeaderMain',
}
</script>

<style lang="scss" scoped>
footer {
  position: relative;
  margin: 0;
  padding: 0;
  background-color: #131616;
}

.footer {
  .footer-up {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 100px 0 60px 0;
    border-bottom: 1px solid #2e2e2e;

    .footer-logo {
      letter-spacing: 0.43em;

      a {
        text-decoration: none;
        color: #fff;

        span {
          font-weight: 400;
          font-size: 14px;
        }
      }
    }

    .navigation {
      .nav-menu {
        display: flex;
        align-items: center;
        gap: 55px;

        .nav-list {
          display: flex;
          list-style-type: none;
          gap: 55px;

          .nav-link {
            a {
              font-size: 15px;
              text-decoration: none;
              color: #fff;
              transition: all 0.2s ease-in-out;

              &:hover {
                color: #a5a5a5;
              }
            }
          }
        }
      }
    }
  }

  .footer-social {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 70px 0;

    &::after {
      content: '';
      position: absolute;
      left: 30%;
      width: 1px;
      height: 60px;
      background-color: #2e2e2e;
    }

    .social-images {
      display: flex;
      gap: 20px;
    }

    .social-text {
      max-width: 400px;
      color: #fff;
      text-align: right;
    }
  }
}
</style>
