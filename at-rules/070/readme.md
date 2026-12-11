Завершаем демо feature query. `@s:!fils_H12u` преобразуется в `@supports (not (field-sizing: content))`: высоту textarea задаём только браузерам без поддержки `field-sizing: content`. В браузерах с поддержкой остаётся `Fils`, позволяющий полю подстраиваться под содержимое.

В финальном состоянии вместе работают viewport media queries, container queries, условия для hover и проверка поддержки CSS-свойства.
