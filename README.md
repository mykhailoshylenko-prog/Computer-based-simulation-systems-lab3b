## Комп'ютерні системи імітаційного моделювання
## СПм-25-1, **Шиленко Михайло Павлович**
### Лабораторна робота №**3**. Використання засобів обчислювального інтелекту для оптимізації імітаційних моделей *(додатковий варіант за Планом «Б»)*

<br>

### Варіант 8, модель у середовищі NetLogo:
[Segregation Simple Extension 1](http://www.netlogoweb.org/launch#http://www.netlogoweb.org/assets/modelslib/IABM%20Textbook/chapter%203/Segregation%20Extensions/Segregation%20Simple%20Extension%201.nlogo)

<br>

#### Вербальний опис моделі:
Модель **Segregation Simple Extension 1** реалізує класичну агентну модель просторової сегрегації Томаса Шеллінга для кількох етнічних груп (від 2 до 5 кольорів). На кожному кроці кожен агент перевіряє частку сусідів свого кольору серед 8 сусідніх клітинок (`neighbors`). Якщо ця частка менша за поріг `%-similar-wanted`, агент стає «нещасливим» (`happy? = false`) і переселяється на випадкову вільну клітинку. Симуляція зупиняється, коли всі агенти стають задоволеними (`all? turtles [happy?]`).

#### Керуючі параметри:
- **number** — загальна кількість агентів на полі (`500 – 2500`).
- **%-similar-wanted** — мінімальна бажана частка сусідів свого кольору (`0% – 100%`).
- **number-of-ethnicities** — кількість різних груп (кольорів) агентів (`2 – 5`).

#### Показники роботи моделі:
- **percent-similar** — середній відсоток сусідів свого кольору серед усіх агентів (ступінь просторової сегрегації, %).
- **percent-unhappy** — відсоток незадоволених агентів (%).

<br>

### Налаштування середовища BehaviorSearch:

**Обрана модель:**
```
models/IABM Textbook/chapter 3/Segregation Extensions/Segregation Simple Extension 1.nlogo (NetLogo 6.4.0)
```

**Параметри моделі (вкладка Model):**  
Задано повний тривимірний простір пошуку з `20 × 16 × 4 = 1280` комбінацій:
```
["number" [500 100 2400]]
["%-similar-wanted" [10 5 85]]
["number-of-ethnicities" [2 1 5]]
```
- **Setup:** `setup`
- **Step:** `go`
- **Stop if:** `all? turtles [happy?]`
- **Step limit:** `100` (обмежує час симуляції при завищених порогах `%-similar-wanted`, коли модель не встигає зійтися)
- **Measure:** `percent-similar`
- **Measure if:** `true`

**Налаштування цільової функції (вкладка Search Objective):**
- **Goal:** `Maximize Fitness` (максимізація підсумкової сегрегації `percent-similar`)
- **Collected measure:** `AT_FINAL_STEP` (фіксуємо ступінь сегрегації в момент завершення або на 100-му такті)
- **Replicates:** `3` (`MEAN`), **Best-checking replications:** `5`

**Налаштування алгоритмів пошуку (вкладка Search Algorithm):**  
За однакового бюджету `Evaluation limit = 180`, `Use fitness caching = true` та кодування **`GrayBinaryChromosome`** порівняно:
1. **StandardGA** (`segregation_GA.bsearch`): `population-size = 15`, `crossover-rate = 0.7`, `mutation-rate = 0.05`, `population-model = generational`, `tournament-size = 3`.
2. **RandomSearch** (`segregation_RS.bsearch`): рівномірний випадковий пошук.

Файли протоколів BehaviorSearch: [segregation_GA.bsearch](segregation_GA.bsearch) та [segregation_RS.bsearch](segregation_RS.bsearch).

<br>

### Результати використання BehaviorSearch:

| Алгоритм | Найкращі параметри (`number`, `%-similar-wanted`, `ethnicities`) | Оцінка при пошуку (`MEAN`, 3 прогони), % | Перевірочна оцінка (`Recheck`, 5 прогонів), % | Ітерація знаходження кращого перевіреного |
| :---: | :---: | :---: | :---: | :---: |
| **StandardGA** | `500`, `70%`, `2` | **99.93%** | **100.00%** | `117` |
| **RandomSearch** | `800`, `70%`, `2` | `99.86%` | `99.85%` | `120` |

![Графік збіжності BehaviorSearch (Segregation): StandardGA vs RandomSearch](screenshots/bsearch_convergence_GA_vs_RS.png)

**Особливість оптимізації цієї моделі:** при надмірно високому `%-similar-wanted` (наприклад `80% – 85%`) або великій щільності й кількості груп (`3 – 5`) модель не встигає стабілізуватися за 100 тактів, і `percent-similar` падає до `35% – 60%`. Генетичний алгоритм `StandardGA` швидко знайшов оптимум (`number = 500`, `%-similar-wanted = 70%`, `number-of-ethnicities = 2`), який на всіх 5 незалежних перевірочних прогонах забезпечив ідеальні **`100.00%`** подібності, тоді як `RandomSearch` зупинився на `99.85%` (`number = 800`).

<br>

### Перевірка знайдених параметрів у середовищі NetLogo:

- **Параметри `StandardGA` (`number = 500`, `%-similar-wanted = 70%`, `ethnicities = 2`):** повна стабілізація (`percent-unhappy = 0%`) досягнута вже за **`29` тактів** із результатом **`percent-similar = 100.00%`** (повне розділення двох груп на чисті кластери).
- **Параметри `RandomSearch` (`number = 800`, `%-similar-wanted = 70%`, `ethnicities = 2`):** стабілізація тривала майже вдвічі довше — **`55` тактів**, підсумкова подібність **`99.93%`**.

![Перевірка параметрів StandardGA у NetLogo (500 агентів, 70%, 2 групи — 100% за 29 тактів)](screenshots/netlogo_verify_GA.png)

![Перевірка параметрів RandomSearch у NetLogo (800 агентів, 70%, 2 групи — 99.93% за 55 тактів)](screenshots/netlogo_verify_RS.png)

### Висновки:
1. У середовищі BehaviorSearch (NetLogo 6.4.0) виконано оптимізацію параметрів моделі `Segregation Simple Extension 1` (простір із 1280 комбінацій) за критерієм максимізації `percent-similar` при обмеженні `100 ticks`.
2. Генетичний алгоритм **`StandardGA`** досягнув абсолютного максимуму **`100.00%`** на всіх 5 перевірочних прогонах (`number = 500`, `%-similar-wanted = 70%`, `number-of-ethnicities = 2`), перевершивши **`RandomSearch`** (`99.85%` при `number = 800`).
3. Контрольний запуск у NetLogo підтвердив перевагу рішення ГА не лише за точністю (`100.00%` проти `99.93%`), а й за швидкодією: система досягає повної рівноваги майже вдвічі швидше (`29` тактів проти `55`).
