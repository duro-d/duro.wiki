# Duro

Duro – распределённая платформа долговечных объектов для highload-приложений. Разработчик загружает JavaScript-код, создаёт объекты и вызывает методы по постоянному ID. Платформа распределяет работу между нодами, сохраняет состояние и восстанавливает обслуживание после отказов.

Главная задача проекта – масштабировать обработку множества объектов при неравномерной нагрузке. В MVP сравниваем алгоритмы размещения, переносим объекты между исполнителями и проверяем восстановление под нагрузкой.

## С чего начать

- [Модель объекта](https://github.com/duro-d/duro/wiki/Concepts-Object) – определение объекта, его состояние, методы и ограничения MVP.
- [Vision](https://github.com/duro-d/duro/wiki/Vision) – продукт, сценарии и направление исследования.
- [Технические решения MVP](https://github.com/duro-d/duro/wiki/Technical-Decisions) – Rust, V8, JavaScript, Storage API, БД и границы реализации.
- [Архитектура MVP](https://github.com/duro-d/duro/wiki/Architecture-MVP) – три модуля, вызов, фиксация и восстановление.
- [План разработки и RFC](https://github.com/duro-d/duro/wiki/Development-Plan) – эпики модулей, требования к RFC, контракты и зависимости.
- [Требования](https://github.com/duro-d/duro/wiki/Requirements) – обязательный объём и приёмка.
- [Концепции](https://github.com/duro-d/duro/wiki/Concepts)
- [Пользовательские сценарии](https://github.com/duro-d/duro/wiki/Use-Cases)
- [Литература](https://github.com/duro-d/duro/wiki/Literature)
- [Cloudflare Durable Objects](https://github.com/duro-d/duro/wiki/Durable-Objects) – справочный раздел об исходной объектной модели.
