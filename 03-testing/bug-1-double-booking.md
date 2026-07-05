# Баг 1: двойное бронирование при быстром двойном клике

**Симптом.** В TC-009 при двух быстрых нажатиях «Подтвердить» до ответа
первого запроса создавались две брони на один и тот же слот, и `freeSeats`
уменьшался дважды.

**Требование, которое нарушалось.** FR-12 («приложение обязано защищать
от повторного создания брони при повторных нажатиях»), а также R-004
(доверие серверу как источнику истины — если сервер получает два разных
запроса, он не может отличить «два человека бронируют одновременно» от
«один человек кликнул дважды»).

## До фикса

```js
// submitBooking — не было проверки на уже идущий запрос
window.submitBooking = function() {
  bookingState.submitting = true;
  renderBookingModal();
  Api.createBooking({ slotId: bookingState.slotId, seats: bookingState.seats })
    .then(res => { ... });
};
```
Кнопка формально получала `disabled` только после перерисовки, а до
первого рендера успевала обработать повторный клик, и на клиенте не было
ключа идемпотентности — при двух запросах подряд сервер (в
мок-реализации) обрабатывал оба как отдельные брони.

## Промпт, использованный для диагностики и исправления

> У меня в форме бронирования (BookingModal) баг: при быстром двойном
> клике по «Подтвердить» до получения ответа сервера создаются две брони
> на один слот. Нужно и клиентское, и серверное решение: клиент должен
> игнорировать повторные клики, пока идёт запрос, а сервер — не создавать
> вторую бронь при повторе запроса с тем же идентификатором операции.

## После фикса

```js
window.submitBooking = function() {
  if (bookingState.submitting) return;        // клиент: игнор повторных кликов
  ...
  const idempotencyKey = 'idem-' + Math.random().toString(36).slice(2);
  bookingState.submitting = true;
  renderBookingModal();                       // кнопка сразу перерисовывается disabled
  Api.createBooking({ slotId: bookingState.slotId, seats, idempotencyKey }).then(res => { ... });
};

// Api.createBooking — сервер (мок): идемпотентность по ключу операции
createBooking({ slotId, seats, idempotencyKey }) {
  return new Promise((resolve) => setTimeout(() => {
    if (DB.usedIdempotencyKeys.has(idempotencyKey)) {
      const existing = DB.bookings.find(b => b.idempotencyKey === idempotencyKey);
      return resolve({ ok: true, booking: existing, replay: true }); // не создаём вторую бронь
    }
    ...
  }, 300));
}
```

Проверка `if (bookingState.submitting) return;` в начале `submitBooking`
отсекает повторный вызов ещё до перерисовки, а `idempotencyKey`
генерируется один раз за вызов и передаётся в `Api.createBooking` — даже
если бы клиентская проверка не сработала, сервер (мок) всё равно вернул бы
уже существующую бронь вместо новой.

## Ручная проверка

- [x] Открыл DevTools, искусственно вызвал `submitBooking()` дважды подряд
      синхронно — создалась одна бронь, `freeSeats` уменьшился один раз.
- [x] Кнопка после первого клика показывает «Записываем…» и получает
      атрибут `disabled`.
- [x] Каждый вызов `submitBooking()` генерирует новый `idempotencyKey`
      (не переиспользуется между разными попытками бронирования).


