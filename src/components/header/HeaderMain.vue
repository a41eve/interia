<template>
  <header>
    <div class="container">
      <div class="header">
        <div class="header-logo">
          <a href="#">
            <h1>INTERIA</h1>
          </a>
        </div>
        <div class="navigation">
          <nav class="nav-menu">
            <ul class="nav-list">
              <li class="nav-link">
                <a href="#">home</a>
              </li>
              <li class="nav-link">
                <a href="#">pages</a>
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
            </ul>
            <a href="#" class="get-started-link link">GET STARTED</a>
          </nav>
        </div>
      </div>
    </div>
  </header>
  <div class="header-background">
    <img src="@/assets/header/BG.png" alt="background header" />
    <div class="header-title">
      <div class="main-title">
        <h3>We design your room aesthetic</h3>
      </div>
      <div class="main-subtitle">
        <h4>Lectus quam id leo in vitae turpis nisi porta lorem mollis.</h4>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
export default {
  name: 'HeaderMain',
}
</script>

<style lang="scss" scoped>
.header-background {

  img {
    position: absolute;
    top: 0;
    z-index: -1;
    width: 100%;
    height: 700px;
    object-fit: cover;
    object-position: center 80%;
    display: block;
  }

  .header-title {
    position: absolute;
    top: 250px;
    right: 450px;
    color: #fff;
  }
}

header {
  position: relative;
  margin: 0;
  padding: 0;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 32px;

  .header-logo {
    letter-spacing: 0.43em;

    a {
      text-decoration: none;
      color: #fff;
      font-size: 9px;

      h1 {
        font-weight: 400;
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
</style>
