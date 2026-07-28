# 🍔 Gourmet Rating Tracker

A Java console application designed to track and manage ratings for restaurant menu items using parallel `ArrayList` collections. Users can add dishes with ratings (1–10), view the full menu, discover the highest-rated item, and filter out low-rated items[cite: 5].

---

## ✨ Features

* **Add Menu Items:** Add food item names and assign integer ratings between 1 and 10[cite: 5].
* **Display Menu:** Print all recorded dishes alongside their current ratings[cite: 5].
* **Find Highest Rated:** Iterate through items to identify and highlight the top-rated dish[cite: 5].
* **Remove Low-Rated Items:** Automatically delete any menu item with a rating below 5, maintaining parallel synchronization across collections[cite: 5].
* **Interactive Console Interface:** Interactive menu system driven by user input using `java.util.Scanner`[cite: 5].

---

## 🛠️ Tech Stack & Tools

* **Language:** Java (JDK 17 or higher)[cite: 5]
* **Data Structures:** `java.util.ArrayList` (Parallel Lists for items & ratings)[cite: 5]
* **I/O Handling:** `java.util.Scanner`[cite: 5]

---

## 💻 Sample Program Run

```text
Menu:
1. Add Food Item
2. Display All Food Items
3. Check Food with Highest Rating
4. Remove Food Items with Rating Below 5
5. Exit
Enter your choice: 1
Enter food name: Pizza
Enter rating (1-10): 8
Added: Pizza with rating 8

Menu:
1. Add Food Item
2. Display All Food Items
3. Check Food with Highest Rating
4. Remove Food Items with Rating Below 5
5. Exit
Enter your choice: 2

Food Items and Ratings:
Pizza - Rating: 8

Menu:
1. Add Food Item
2. Display All Food Items
3. Check Food with Highest Rating
4. Remove Food Items with Rating Below 5
5. Exit
Enter your choice: 3
Food with highest rating: Pizza - Rating: 8
