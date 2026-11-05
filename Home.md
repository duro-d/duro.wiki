# Duro

Duro — распределённая платформа долговечных объектов для highload-приложений. Разработчик загружает JavaScript-код, создаёт объекты и вызывает методы по постоянному ID. Платформа распределяет работу между нодами, сохраняет состояние и восстанавливает обслуживание после отказов.

Главная задача проекта — масштабировать обработку множества объектов при неравномерной нагрузке. В MVP сравниваем алгоритмы размещения, переносим объекты между исполнителями и проверяем восстановление под нагрузкой. Ветвление объектов исключено из целевой модели.

Документы описывают проектируемый MVP на восемь недель для команды из трёх человек. Наличие реализации и достигнутые показатели производительности они не подтверждают.

## С чего начать

- [Vision](https://github.com/duro-d/duro/wiki/Vision) — продукт, сценарии и направление исследования.
- [Технические решения MVP](https://github.com/duro-d/duro/wiki/Technical-Decisions) — Rust, V8, JavaScript, Storage API, БД и границы реализации.
- [Архитектура MVP](https://github.com/duro-d/duro/wiki/Architecture-MVP) — три модуля, вызов, фиксация и восстановление.
- [Требования](https://github.com/duro-d/duro/wiki/Requirements) — обязательный объём и приёмка.
- [Highload и размещение](https://github.com/duro-d/duro/wiki/Concepts-Highload) — нагрузка, масштабирование и алгоритмы.
- [Пример: аукцион](https://github.com/duro-d/duro/wiki/Concepts-Auction) — код объекта и работа клиента.
- [Концепции](https://github.com/duro-d/duro/wiki/Concepts), [сценарии](https://github.com/duro-d/duro/wiki/Use-Cases) и [литература](https://github.com/duro-d/duro/wiki/Literature).

[Cloudflare Durable Objects](https://github.com/duro-d/duro/wiki/Durable-Objects) — справочный раздел об исходной объектной модели. API Cloudflare не является контрактом Duro.
