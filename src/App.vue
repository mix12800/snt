<template>
  <HeaderComponent :changePage="changePage" :page="page" />

  <!-- КАРТИНКА -->
  <div class="hero-image">
    <div class="hero-text">
      <h2>Ваш комфортный уголок</h2>
      <p>Эгергосад 1 — забота и развитие</p>
    </div>
  </div>

  <main>
    <div class="container">
      <!-- ГЛАВНАЯ -->
      <IndexPage v-if="page == 'index'" />

      <!-- НОВОСТИ -->
      <NewsPage v-if="page == 'news'" />

      <!-- ДОКУМЕНТЫ -->
      <DocsPage v-if="page == 'docs'" />

      <!-- ПРОТОКОЛЫ -->
      <ProtocolsPage v-if="page == 'protocols'" />

      <!-- ОПЛАТА -->
      <PaymentPage v-if="page == 'payment'" />

      <!-- ПОЖАРНАЯ БЕЗОПАСНОСТЬ -->
      <SafetyPage v-if="page == 'safety'" />
    </div>
  </main>

  <!-- ПОДВАЛ -->
  <FooterComponent />
</template>

<script>
import FooterComponent from "./components/FooterComponent.vue";
import HeaderComponent from "./components/HeaderComponent.vue";
import DocsPage from "./page/DocsPage.vue";
import IndexPage from "./page/IndexPage.vue";
import NewsPage from "./page/NewsPage.vue";
import ProtocolsPage from "./page/ProtocolsPage.vue";
import SafetyPage from "./page/SafetyPage.vue";
import PaymentPage from "./page/PaymentPage.vue";

export default {
  name: "App",

  data() {
    return {
      page: localStorage.getItem("page") || "index",
    };
  },

  methods: {
    changePage(page) {
      this.page = page;
      localStorage.setItem("page", page);
    },
  },

  components: {
    HeaderComponent,
    NewsPage,
    IndexPage,
    DocsPage,
    ProtocolsPage,
    SafetyPage,
    FooterComponent,
    PaymentPage,
  },
};
</script>
