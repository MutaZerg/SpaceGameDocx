# Сущности и компоненты

Базовый класс `Entity` наследуют все игровые объекты: корабль игрока,
враги, снаряды, статические объекты.

```kotlin
abstract class Entity {
    var position: Vec2 = Vec2.Zero()
    var velocity: Vec2 = Vec2.Zero()
    abstract fun update(dt: Float)
    abstract fun render(renderer: GLES30)
}
```

## Ключевые компоненты

1. **Transform** — позиция и поворот.
2. **Collider** — hitbox.
3. **Renderer** — визуальное представление.

| Компонент | Назначение | Обязателен |
|---|---|---|
| Transform | Позиция, поворот | Да |
| Collider | Обнаружение столкновений | Для физических |
| Renderer | Визуализация | Для видимых |


[К Controls](/Dox/game/controls.md)