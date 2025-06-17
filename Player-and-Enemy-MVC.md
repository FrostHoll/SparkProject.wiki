# MVC игрока и врагов

*Автор: Динар @DoG3312*

## Описание

Данная система классов представляет собой структуру классов паттерна Model-View-Controller, которая предназначена для управления поведением врагов и игрока.

## Как работает?

Работа с MVC обеспечивается через абстрактные классы [Model](https://github.com/FrostHoll/SparkProject/blob/main/Assets/Scripts/MVC/Model.cs), [View](https://github.com/FrostHoll/SparkProject/blob/main/Assets/Scripts/MVC/View.cs), [Controller](https://github.com/FrostHoll/SparkProject/blob/main/Assets/Scripts/MVC/Controller.cs).

Model - состояние сущностей (здоровье, статы)

View - отображение состояния (анимации, элементы интерфейса и тп)

Controller - отвечает за взаимодействия (коллизия, добавление оружия, предметов и тп)

На их основе выделены классы MVC для игрока и врага.

У Controller есть ссылка на View и Model, все взаимодействия обеспечиваются через Controller. Model и View скрыты в Controller.

View подписывается на событие изменения здоровья у Model.

## Как использовать?

Накинуть необходимую реализацию классов на объект, а конкретно реализации Controller и View.

### Controller

У компонента Controller'a выставить:
- ссылку на Transform - точку крепления оружия
- ссылку на базовые статы - `BaseStats`

**API:**

`ApplyHealing(float amount)` - лечение на `amount` здоровья

`TakeDamage(float damage)` - нанести `damage` урон

`AddWeapor(GameObject newWeapon)` - добавить оружие из префаба newWeapon, на котором висит компонент BaseWeapon

`RemoveWeapon()` - убрать и уничтожить оружие

### PlayerController

У компонента PlayerController'a выставить:
- то же что и у Controller
- на настройки управления InputActions
- компонент `PlayerMovement`

**API:**

То же, что и у `Controller`

### EnemyController

У компонента EnemyController'a выставить:
- то же что и у Controller
- компоненты: реализацию BaseEnemy, EnemyMovement

`EnemyBlink()` - телепортация врага вокруг игрока

`EnemyStartAttack()` - враг начнет атаковать (анимация)

`EnemyStopAttack()` - враг прекратит атаковать (анимация)

`AgrUbdate(Transform player, bool isAngry)` - обновление состояния агрессивности врага, `player` - ссылка на игрока, `isAngry` - нужно ли агрессировать

`TransitionToState(EnemyState newState)` - отвечает за смену состояния на newState

### View

work in progress...

## Проблемы и решения

| Проблема  | Решение |
| ----- | ------ | 
| Ошибка `NullReferenceException` | Проверить наличие необходимых компонентов | 
| ... | ... | 
| ... | ... | 

## Ссылки
PR: [#11](https://github.com/FrostHoll/SparkProject/pull/11)

Исходный код: [`Scripts/MVC/`](https://github.com/FrostHoll/SparkProject/tree/main/Assets/Scripts/MVC)