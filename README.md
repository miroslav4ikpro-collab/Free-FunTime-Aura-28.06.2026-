# Free FunTime Aura - Minecraft Combat Rotation System

## О проекте
Free FunTime Aura - это система для расчета оптимальных точек попадания по целям в Minecraft-клиенте. Проект реализует механику поиска наиболее выгодных позиций для атак в PvP.

## Основная функциональность TargetPointEvaluator

1. Поиск оптимальной точки атаки (findClosestTargetPoint)
- Анализирует хитбокс (bounding box) цели.
- Вычисляет центр масс целевой сущности.
- Возвращает оптимальную точку в границах досягаемости.

2. Сканирование валидных точек (scanValidPoints)
- Создает 3D-сетку точек вокруг цели.
- Проверяет видимость каждой точки от игрока.
- Применяет взвешенный алгоритм выбора:
  * 58% веса - расстояние от смещения цели.
  * 42% веса - расстояние от центра цели.

Сетка точек включает:
- По X: -padding, -0.5*padding, 0, 0.5*padding, +padding
- По Y: 32%, 42%, 52%, 62%, 72% высоты хитбокса
- По Z: -padding, -0.5*padding, 0, 0.5*padding, +padding

3. Проверка видимости (isVisible)
- Проверяет дистанцию до цели.
- Выполняет raycast (лучевой тест) для проверки препятствий.
- Проверяет пересечение луча с хитбоксом цели.
- Учитывает блоки и другие объекты на траектории.

4. Ограничение вектора (limitVector)
- Нормализует координаты в пределах допустимого диапазона.
- Используется для безопасных расчетов позиций и предотвращения срабатывания античитов.

## Технические детали

Кэширование:
- lastLookPos - последняя позиция взгляда.
- lookVelocity - вектор скорости взгляда.
- cachedTargetEntityId - ID закэшированной целевой сущности.

Интеграция с Minecraft:
- API: Minecraft Client API для работы с сущностями и миром.
- Raycast: Система лучевых тестов для проверки препятствий.
- Bounding Box: Механика hitbox для определения границ сущности.

## Пример использования

// Получить оптимальную точку атаки на сущность на расстоянии 8 блоков
Entity target = /* целевая сущность */;
Vec3d optimalPoint = TargetPointEvaluator.findClosestTargetPoint(target, 8.0);

// Использовать эту точку для атаки
if (optimalPoint != null) {
    AttackUtils.hitEntityAt(target, optimalPoint);
}
# Free FunTime Aura - Minecraft Combat Rotation System

## Über das Projekt
Free FunTime Aura ist ein System zur Berechnung der optimalen Trefferpunkte für Ziele im Minecraft-Client. Das Projekt implementiert die Mechanik, die besten Positionen für Angriffe im PvP zu finden.

## Grundlegende TargetPointEvaluator-Funktionalität

1. Suche nach dem optimalen Angriffspunkt (findClosestTargetPoint)
- Analysiert die Hitbox (bounding Box) des Ziels.
- Berechnet den Massenzentrum der Zielentität.
- Gibt den optimalen Punkt innerhalb der Reichweite zurück.

2. Scannen von gültigen Punkten (scanValidPoints)
- Erstellt ein 3D-Raster von Punkten um das Ziel herum.
- Überprüft die Sichtbarkeit jedes Punktes vom Spieler.
- Wendet einen gewichteten Auswahlalgorithmus an:
  * 58% des Gewichts ist die Entfernung vom Zielversatz.
  * 42% des Gewichts - Entfernung vom Mittelpunkt des Ziels.

Das Punktraster umfasst:
- Durch X: -padding, -0.5*padding, 0, 0.5*padding, +padding
- Nach Y: 32%, 42%, 52%, 62%, 72% hitbox-Höhen
- Durch Z: -padding, -0.5*padding, 0, 0.5*padding, +padding

3. Sichtbarkeitsprüfung (IsVisible)
- Überprüft die Entfernung zum Ziel.
- Führt einen Raycast (Strahlentest) durch, um Hindernisse zu überprüfen.
- Überprüft den Schnittpunkt des Strahls mit der Hitbox des Ziels.
- Berücksichtigt Blöcke und andere Objekte auf dem Pfad.

4. Einschränkung des Vektors (limitVector)
- Normalisiert die Koordinaten innerhalb des zulässigen Bereichs.
- Wird verwendet, um Positionen sicher zu berechnen und das Auslösen von Antichits zu verhindern.

## Technische Details

Caching:
- lastLookPos ist die letzte Position des Looks.
- lookVelocity - Vektor der Geschwindigkeit des Looks.
- cachedTargetEntityId - ID der zwischengespeicherten Zielentität.

Integration mit Minecraft:
- API: Minecraft Client API für die Arbeit mit Entitäten und der Welt.
- Raycast: Ein Strahlentestsystem zum Testen von Hindernissen.
- Bounding Box: Die Mechanik der Hitbox zum Definieren von Entitätsgrenzen.

## Anwendungsbeispiel

// Erhalte den optimalen Angriffspunkt für eine Entität in einer Entfernung von 8 Blöcken
Entity target = /* Zielentität */;
Vec3d optimalPoint = TargetPointEvaluator.findClosestTargetPoint(target, 8.0);

// Diesen Punkt zum Angriff verwenden
if (optimalPoint != null) {
    AttackUtils.hitEntityAt(target, optimalPoint);
}
