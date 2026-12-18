<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-linq">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# js-linq

[![CI](https://github.com/hexlet-components/js-linq/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-linq/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/js-linq/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-linq/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-linq), образовательного проекта.

## Зачем это нужно

Запросы к массиву объектов в стиле LINQ: выборка, группировка, сортировка цепочкой вызовов.

Нужна курсам, где показывают декларативную работу с данными: что именно получить, а не как это обойти циклом.

## Install

```sh
npm install @hexlet/linq
```

## Usage example

```javascript
import HexletLinq from '@hexlet/linq';

const cars = [
  { brand: 'bmw', model: 'm5', year: 2014 },
  { brand: 'bmw', model: 'm4', year: 2013 },
  { brand: 'kia', model: 'sorento', year: 2014 },
  { brand: 'kia', model: 'rio', year: 2010 },
  { brand: 'kia', model: 'sportage', year: 2012 },
];
const coll = HexletLinq.from(cars);

const result = coll.orderBy(car => car.year, 'desc')
  .where(car => car.brand === 'kia')
  .select(car => car.model);

result.toArray();
// ['sorento', 'sportage', 'rio']
```

For more information, see the [Full Documentation](https://github.com/hexlet-components/js-linq/tree/master/docs)

--
