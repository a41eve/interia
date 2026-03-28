<template>
  <header>
    <div class="header-background">
      <img src="@/assets/header/BG.png" alt="background header" />
      <div class="header-title">
        <div class="main-title">
          <h2>We design your room aesthetic</h2>
        </div>
        <div class="main-subtitle">
          <h3>Lectus quam id leo in vitae turpis nisi porta lorem mollis.</h3>
        </div>
      </div>
    </div>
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
            <button class="btn-get-started">GET STARTED</button>
          </nav>
        </div>
      </div>
    </div>
  </header>
</template>

<script lang="ts">
export default {
  name: 'HeaderMain',
}
</script>

<style lang="scss" scoped>
.header-background {
  position: absolute;
  inset: 0;
  z-index: -1;

  img {
    width: 100%;
    height: 70%;
    object-fit: cover;
    display: block;
  }

  .header-title {
    position: absolute;
    top: 195px;
    right: 300px;
    color: #fff;

    h2,
    h3 {
      font-weight: 400;
    }

    h2 {
      font-size: 35px;
      margin: 5px 0;
    }

    h3 {
      font-size: 16px;
      margin: 10px 0;
    }
  }
}

header {
  position: relative;
  min-height: 100vh;
  margin: 0;
  padding: 0;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 32px;

  .header-logo {
    font-family: 'Inter', sans-serif;
    letter-spacing: 0.43em;

    a {
      text-decoration: none;
      color: #fff;
      font-size: 10px;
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
          }
        }
      }

      .btn-get-started {
        cursor: pointer;
        background-color: transparent;
        border: 1px solid #8e8e8e;
        border-radius: 15px;
        padding: 7px 20px 7px 20px;
        font-weight: 600;
        font-size: 12px;
        color: #dedede;
        letter-spacing: 0.43em;
      }
    }
  }
}

.container {
  position: relative;
  z-index: 1;
  max-width: 1140px;
  margin: 0 auto;
  padding: 0;
}
</style>
