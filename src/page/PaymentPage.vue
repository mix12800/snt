<template>
  <div id="payment" class="payment-section">
    <h2><i class="bi bi-credit-card"></i> Оплата членских взносов</h2>
    <p style="margin-top: 16px"><strong>Реквизиты для оплаты:</strong></p>
    <p>
      ТСН «Эгергосад 1»<br />
      ИНН 1234567890 | КПП 123456001<br />
      р/с 40702810123456789012 в ПАО Сбербанк<br />
      к/с 30101810400000000225 | БИК 044525225
    </p>
    <p style="margin-top: 16px">
      <strong>Назначение платежа:</strong> «Членские взносы за _____ месяц,
      участок №__»
    </p>
    <!-- <div class="auth-warning" style="margin-top: 20px; background: #e8f0fe">
          <i class="bi bi-person-circle"></i>
          <a href="cabinet.html" style="color: #1f6e2f; font-weight: 600"
            >Перейти в личный кабинет</a
          >
          для просмотра истории платежей
        </div> -->
  </div>
</template>
<script>
export default {
  name: "PaymentPage",
};
</script>
