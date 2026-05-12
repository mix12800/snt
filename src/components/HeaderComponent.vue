<template>
  <header class="header">
    <div class="header-top">
      <a href="#" class="logo-area">
        <img src="@/img/Group 1.svg" style="width: 50px" alt="" />
        <div class="org-name">
          <h1>ТСН Эгергосад 1</h1>
          <p>Садоводческое некоммерческое товарищество</p>
        </div>
      </a>
      <div class="email-block">
        <i class="bi bi-envelope-fill"></i>
        <span>info@egersad1.ru</span>
      </div>
    </div>

    <div class="nav-row">
      <div class="nav-container">
        <button class="burger-btn" id="burgerBtn">
          <i class="bi bi-list"></i>
        </button>
        <div class="nav-menu" id="navMenu">
          <a
            href="#"
            @click.prevent="changePage('index')"
            :class="{ active: page == 'index' }"
            >Главная</a
          >
          <a
            href="#news"
            @click.prevent="changePage('news')"
            :class="{ active: page == 'news' }"
            >Новости</a
          >
          <a
            href="#docs"
            @click.prevent="changePage('docs')"
            :class="{ active: page == 'docs' }"
            >Документы</a
          >
          <a
            href="#protocols"
            @click.prevent="changePage('protocols')"
            :class="{ active: page == 'protocols' }"
            >Протоколы</a
          >
          <a
            href="#payment"
            @click.prevent="changePage('payment')"
            :class="{ active: page == 'payment' }"
            >Оплата</a
          >
          <a
            href="#safety"
            @click.prevent="changePage('safety')"
            :class="{ active: page == 'safety' }"
            >Пожарная безопасность</a
          >
          <!-- <a href="#cabinet"><i class="bi bi-person-circle"></i> Личный кабинет</a> -->
        </div>
        <!-- <button class="login-btn-header" id="loginBtn">
          <i class="bi bi-box-arrow-in-right"></i> Вход
        </button> -->
      </div>
    </div>
  </header>
</template>
<script>
export default {
  name: "HeaderComponent",
  props: ["changePage", "page"],
};
</script>
