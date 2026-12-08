# Мои программы на Java

Здесь собраны окончательные версии программ, полный исходный код которых
удалось восстановить из доступной истории.

## 1. «24 часа Ле-Мана»

**Статус:** финальная версия после исправлений и добавления
инкапсуляции, отдельного метода проверки скорости и константы
длительности гонки.

**Что делает программа:** - запрашивает названия и скорости трёх
автомобилей; - не принимает пустые названия; - проверяет, что скорость
--- целое число от 0 до 250 включительно; - находит автомобиль с
наибольшей скоростью; - рассчитывает его расстояние за 24 часа.

### Main.java

``` java
import java.util.Scanner;

public class Main {
    private static final int RACE_DURATION_HOURS = 24;

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        Car[] cars = new Car[3];

        for (int i = 0; i < cars.length; i++) {
            String name = "";
            int speed;
            int counter = i + 1;

            while (name.isBlank()) {
                System.out.println("Введите название автомобиля номер " + counter);
                name = scanner.nextLine();
            }

            speed = getSpeed(scanner, counter);
            cars[i] = new Car(name, speed);
        }

        Race race = new Race();
        Car winner = race.findWinner(cars);

        int distance = winner.getSpeed() * RACE_DURATION_HOURS;

        System.out.println("Победитель: " + winner.getName());
        System.out.println("Он проехал " + distance + " километров");
    }

    private static int getSpeed(Scanner scanner, int counter) {
        int speed;
        while (true) {
            System.out.println("Введите скорость автомобиля номер " + counter);
            String input = scanner.nextLine();

            try {
                speed = Integer.parseInt(input);
                if (speed >= 0 && speed <= 250) {
                    return speed;
                } else {
                    System.out.println("Скорость должна быть от 0 до 250!");
                }

            } catch (NumberFormatException e) {
                System.out.println("Необходимо ввести целое число!");
            }
        }
    }
}

class Car {
    private String name;
    private int speed;

    Car(String name, int speed) {
        this.name = name;
        this.speed = speed;
    }

    String getName() {
        return name;
    }

    int getSpeed() {
        return speed;
    }
}

class Race {
    Car findWinner(Car[] cars) {
        Car winner = cars[0];
        for (int i = 1; i < cars.length; i++) {
            if (cars[i].getSpeed() > winner.getSpeed()) {
                winner = cars[i];
            }
        }
        return winner;
    }
}
```

### Что полезно перечитывать в этом решении

-   `private static final` --- объявление константы на уровне класса.
-   `Scanner` и `nextLine()` --- чтение пользовательского ввода.
-   `Integer.parseInt()` и `try-catch` --- преобразование строки в число
    и обработка некорректного ввода.
-   `while` --- повторный запрос, пока ввод не станет корректным.
-   `getSpeed()` --- отдельный метод с параметрами и возвращаемым
    значением.
-   `private`-поля и геттеры --- инкапсуляция.
-   Массив объектов `Car[]`.
-   `findWinner()` --- поиск максимального значения и возврат ссылки на
    объект.

------------------------------------------------------------------------

## Архив предыдущих упражнений

В истории сохранилось упоминание о более ранней версии упражнения с
двумя автомобилями (`Car[2]`), вводом через `Scanner` и выводом полей, а
также о варианте класса `Car` с переопределённым `toString()`. Однако
полный исходный текст этих версий сейчас недоступен, поэтому они здесь
не восстановлены по догадкам.

По мере появления новых завершённых программ добавляй их в этот файл
отдельными разделами. Для каждого решения полезно сохранять условие
задачи, дату, окончательный код и список тем, которые в нём
использованы.
