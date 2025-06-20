## Полоска здоровья у игрока и врагов
*Автор: Динар @DoG3312*
## Описание
Этот класс отвечает за указание текущего количества здоровья у врагов и игрока. Также он показывает как сильно меняется здоровье при лечении и уроне.
## Как работает?
За работу полоски здоровья отвечает класс [HealthBar](https://github.com/FrostHoll/SparkProject/blob/main/Assets/Scripts/HealthBar.cs).

У HealthBar есть 3 ссылки на Image. Красная, зелёная и жёлтая полоски.

![Снимхп](https://github.com/user-attachments/assets/6a20dfbf-6891-481a-a0d4-00739737190a)

В каждой из этих полосок Image настроен следующим образом:

![Снимо123к](https://github.com/user-attachments/assets/125221b3-d1fb-464b-96c1-c9bcafdea671)

Благодаря таким настройкам Image становится заполняемым. Его заполненность регулируется параметром fillAmount, что позволяет отображать текущее количество HP игрока в процентном соотношении.

## Как использовать?

Создать три Image и настроить как указано выше. 

Также создаем GameObject в канвасе и устанавливаем полоски в таком порядке (BeakGraund и Frame это фон и рамка здоровья):

![Снимок123](https://github.com/user-attachments/assets/f7ec0100-7f1b-4592-871e-bcb6a97fcc7a)

Чем ниже стоит картинка в порядке тем раньше она отображается то есть например красная полоска закрывает собой зеленое и жёлтую полоску.

Перед тем как объяснять дальше вам нужно понять что делает `Mathf.Lerp(float a, float b, float t)` который используется в HealthBar.

Mathf.Lerp - это функция, которая выполняет линейную интерполяцию между двумя значениями. Проще говоря, она позволяет плавно перейти от одного числа к другому.

a - откуда начинаем переход.

b - куда переходим.

t - скорость интерполяции где 1 мгновенно а 0 значения не меняются.

За счёт этой функции полоска здоровья движется плавно. Но зачем тогда зелёная и желтая полоски если чтобы отобразить текущее HP хватает одной красной полоски?

Все просто. Для прикольного эффекта:

![Видео без названия — сделано в Clipchamp](https://github.com/user-attachments/assets/e6d12baf-eedb-4287-a4e7-6434ff333813)

Класс HealthBar нужно накинуть на игрока или врага. Сам HealthBar ничего не делает, его методы используют другие классы. В нашем случае [View](https://github.com/FrostHoll/SparkProject/blob/main/Assets/Scripts/MVC/View.cs).

Не забудь накинуть 3 Image куда нужно. Как на картинке. LerpSpeeds можно не трогать. Значения там уже установлены. 

![Сни324мок](https://github.com/user-attachments/assets/bf1330b7-a8ea-488b-bbe0-06026f075e43)

API:

`HealthBarRenderer(float hp, float maxHP)` - постепенно меняет `fillAmount` красной и жёлтой полоски к текущему проценту HP. (Использовать в `Ubdate`)

`UpdateHealthBar(float hp, float maxHP)` - мгновенно меняет `fillAmount` зелёной полоски к текущему проценту HP. (использовать при изменении HP)

`hp` - Текущее HP.

`maxHP` - Максимальное HP.

## Проблемы и решения

| Проблема  | Решение |
| ----- | ------ | 
| Может быть сложно понять сам код | Ну тут я не помощник | 

## Ссылки

PR: [#2](https://github.com/FrostHoll/SparkProject/pull/2), [#4](https://github.com/FrostHoll/SparkProject/pull/4), [#6](https://github.com/FrostHoll/SparkProject/pull/6), [#9](https://github.com/FrostHoll/SparkProject/pull/9), [#11](https://github.com/FrostHoll/SparkProject/pull/11), [#15](https://github.com/FrostHoll/SparkProject/pull/15).

Исходный код: [`Scripts/HealthBar.cs`](https://github.com/FrostHoll/SparkProject/blob/main/Assets/Scripts/HealthBar.cs)
