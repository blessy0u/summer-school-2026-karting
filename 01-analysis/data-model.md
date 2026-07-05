# Схема данных (контракт API, R-015)

Схема — контракт, отдаваемый существующим бэкендом. Клиент эти сущности
только читает (Route, Instructor, Slot) либо создаёт производные от них
(Booking, Rating). Ничего из перечисленного клиент не редактирует напрямую.
Ниже — поля именно в том виде, в каком они используются в моке
(`02-development/app/index.html`, объект `DB`), чтобы документ не расходился
с кодом.

## Route (Трасса)
```js
{
  id: string,
  name: string,               // "Короткая", "Длинная"
  difficulty: 'beginner' | 'experienced',
  maxRiders: number,          // ограничение по сложности (напр. 8 для beginner)
}
```

## Instructor (Маршал)
```js
{
  id: string,
  name: string,
  rating: number,             // средняя оценка клиентов
  count: number,              // количество оценок
}
```

## Slot (Заезд)
```js
{
  id: string,
  startAt: string,             // ISO datetime
  routeId: string,
  instructorId: string,
  totalKarts: number,          // из парка в 14 картов, назначено на слот
  freeSeats: number,            // источник истины — бэкенд
  freeRentalGear: number,       // свободный прокатный фонд (шлем+подшлемник)
  price: number,                // цена места, RUB
  rentalPrice: number,          // цена проката комплекта, RUB
  status: 'scheduled' | 'club_cancelled',
  cancellationReason?: string,  // заполнено, если status = club_cancelled
}
```

## Booking (Бронь)
```js
{
  id: string,
  slotId: string,
  seats: BookingSeat[],          // 1..3 элемента
  totalPrice: number,
  status: 'active' | 'cancelled_by_client' | 'club_cancelled' | 'completed',
  createdAt: string,
  startAt: string,                // дублирует slot.startAt для сортировки/порога отмены
  cancelledAt?: string,
  cancellationReason?: string,    // заполнено при club_cancelled
  routeName?: string,
  instructorName?: string,
  ratingGiven?: number,           // 1..5, только после completed
  idempotencyKey?: string,        // ключ операции создания брони
}

// BookingSeat
{ ownGear: boolean }             // true = своя экипировка, false = прокат
```

## User (Клиент)

В MVP-проде — существующая сущность бэкенда (см. R-015: клиент авторизован
через уже существующую инфраструктуру). В моке отдельная сущность не
заводится: все брони принадлежат одному демо-пользователю, т.к. в скоуп
клиента (R-028) вход в личный кабинет несколькими пользователями не входит.

## Связи

- `Slot.routeId` → `Route.id` (many-to-one)
- `Slot.instructorId` → `Instructor.id` (many-to-one)
- `Booking.slotId` → `Slot.id` (many-to-one)

## Инварианты (проверяются на бэкенде, клиент на них полагается — R-004)

1. `sum(active_bookings.seats.length) <= totalKarts` для слота.
2. `freeSeats = totalKarts − sum(active_bookings.seats.length)`.
3. `freeRentalGear` уменьшается **только** на брони, где `ownGear = false`
   (см. Bug #2 — в первой версии ошибочно вычиталось за все места).
4. `seats.length` в брони — от 1 до 3.
5. Нельзя создать новую бронь на слот со `status = club_cancelled` (R-008).
6. Отмена брони клиентом меняет только `status` этой брони; `freeSeats`
   слота пересчитывается на бэкенде, клиент не хранит собственный дублирующий
   счётчик.
7. Отмена клиентом разрешена только при `(startAt − now) >= 60 минут`
   (см. Bug #3 — в первой версии проверка была строгим `>`, без учёта
   границы).
