Написать REST-сервис для магазина БУ автомобилей.

1. API должен содержать CRUD для каждой сущности бизнес-модели:
- марка
-- наименование
-- страна

- модель
-- наименование
-- год начала производства
-- год окончания производства

- позиция в магазине
-- марка
-- модель
-- год выпуска
-- пробег
-- цена

2. API должен содержать метод поиска по позициям в магазине.

3. Технологии: Play Framework, MyBatis, в качестве БД H2 с эмуляцией PostgreSQL, DDL в отдельных скриптах эволюций (evolutions scripts), каждый слой сервиса должен работать в отдельном настраиваемом forkjoin пуле.



<!-- https://mvnrepository.com/artifact/com.typesafe.play/play -->
<dependency>
    <groupId>com.typesafe.play</groupId>
    <artifactId>play_2.13</artifactId>
    <version>2.8.1</version>
</dependency>
