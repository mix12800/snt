<template>
  <div class="welcome-section">
    <h2><i class="bi bi-flower1"></i> Добро пожаловать в ТСН «Эгергосад 1»</h2>
    <p style="font-size: 1.1rem; margin-top: 8px">
      Уважаемые собственники и соседи! Наш сайт — центр информирования о жизни
      товарищества. Здесь вы найдете актуальные новости, протоколы собраний,
      документы для скачивания и информацию по оплате.
    </p>
  </div>

  <div class="contacts-grid">
    <div class="contact-info">
      <h3><i class="bi bi-telephone-fill"></i> Контакты</h3>
      <div class="address-card">
        <p>
          <i class="bi bi-geo-alt-fill"></i>
          <strong>Адрес:</strong> Челябинская область, г. Челябинск, тер. снт
          Энергосад 1, ул. 1-я, д. 1а
        </p>
        <p>
          <i class="bi bi-envelope-fill"></i>
          <strong>E-mail:</strong> info@egersad1.ru
        </p>
      </div>
    </div>
    <div class="map-place">
      <h3><i class="bi bi-map-fill"></i> Где находится</h3>
      <div class="static-map">
        <div class="map-fallback">
          <iframe
            src="https://yandex.ru/map-widget/v1/?um=constructor%3Ac56fddbd7f31a7c811e62e0441daddda55aea5fb2144475827e66893d875a7c3&amp;source=constructor"
            width="100%"
            height="100%"
            frameborder="0"
          ></iframe>
        </div>
      </div>
      <p style="margin-top: 12px; font-size: 0.85rem; color: #3b5c3e">
        <i class="bi bi-pin-map-fill"></i> * Ориентир: остановка «Сад
        Энергосад-1»
      </p>
    </div>
  </div>
</template>
<script>
export default {
  name: "IndexPage",
};
</script>
