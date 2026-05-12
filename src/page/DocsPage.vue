<template>
  <div id="docs" class="docs-section">
    <h2><i class="bi bi-folder2-open"></i> Документы ТСН</h2>
    <table class="docs-table">
      <thead>
        <tr>
          <th>Заголовок</th>
          <th>Описание</th>
          <th>Скачать</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><strong>Устав ТСН Эгергосад 1</strong></td>
          <td>Актуальная редакция устава с изменениями 2025 года</td>
          <td>
            <button class="download-btn" data-doc="ustav">Скачать</button>
          </td>
        </tr>
        <tr>
          <td><strong>Правила внутреннего распорядка</strong></td>
          <td>Правила проживания и пользования общим имуществом</td>
          <td>
            <button class="download-btn" data-doc="rules">Скачать</button>
          </td>
        </tr>
        <tr>
          <td><strong>План товарищества</strong></td>
          <td>Схема участков и инфраструктуры</td>
          <td>
            <button class="download-btn" data-doc="plan">Скачать</button>
          </td>
        </tr>
        <tr>
          <td><strong>Реквизиты для оплаты</strong></td>
          <td>Банковские реквизиты ТСН</td>
          <td>
            <button class="download-btn" data-doc="requisites">Скачать</button>
          </td>
        </tr>
      </tbody>
    </table>
    <!-- <div class="auth-warning">
          <i class="bi bi-lock-fill"></i>
          Для скачивания документов необходимо
          <a href="#" id="authLink" style="color: #b45f06; font-weight: 600"
            >авторизоваться</a
          >
        </div> -->
  </div>
</template>
<script>
export default {
  name: "DocsPage",
};
</script>
