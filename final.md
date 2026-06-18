НАШ ВЕБСАЙТ:
1. Вебсайт на вільну тему
2. Кількість сторінок - від 3 і більше
3. Умова прийняття роботи - працюючий сайт на Github Pages
4. 1 css файл - який підключено на усі сторінки (спільні стилі, змінні з кольорами і т.п.)
5. Використання табличної верстки (<table>, <td>, <tr>)
6. Використання списків (<ul>, <ol>)
7. Використання flexbox
8. Використання grid
9. 1 html форма для зворотнього зв’язку (з валідацією)
10. Анімації для елементів сторінки
11. Hover ефекти де потрібно
12. Використання position: fixed або position: absolute
13. Різні css селектори (id, classes, та інше)
    /* 1. Прямий нащадок */
        #dashboard>section {
            background-color: yellow;
        }

        #dash2>section {
            background-color: blueviolet;
        }

        /* 2. Селектори атрибутів */
        .status[data-type="active"] {
            background-color: green;
        }

        .status[data-type="alert"] {
            background-color: red;
        }

        /* 3. Сусідній елемент (тільки перший p після h2) */
        .title+p {
            color: white;
            background-color: blue;
        }

        /* 4. Всі сусідні елементи .box після p */
        article p~.box {
            background-color: aqua;
        }

        /* 5. Глибока вкладеність (без псевдокласів) */
        .sidebar div ul li {
            background-color: darkorange;
        }

        #dash2 .sidebar div ul li {
            background-color: olive;
        }
14. Наявність явних переходів між сторінками