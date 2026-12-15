# JOBSHEET 11 – 2-DIMENSIONAL ARRAYS

## 1: PERCOBAAN 1 – DECLARATION, INITIALIZATION, AND DISPLAYING A 2-DIMENSIONAL ARRAY

**File:** `Cinema05.java`

```java
public class Cinema05 {
    public static void main(String[] args) {
        String[][] audience = new String[4][2];

        audience[0][0] = "Amin";
        audience[0][1] = "Bena";
        audience[1][0] = "Candra";
        audience[1][1] = "Dela";
        audience[2][0] = "Eka";
        audience[2][1] = "Farhan";
        audience[3][0] = "Gisel";
        audience[3][1] = "Hana";

        System.out.printf("%s \t %s\n", audience[0][0], audience[0][1]);
        System.out.printf("%s \t %s\n", audience[1][0], audience[1][1]);
        System.out.printf("%s \t %s\n", audience[2][0], audience[2][1]);
        System.out.printf("%s \t %s\n", audience[3][0], audience[3][1]);
    }
}
```

Output:<img width="221" height="131" alt="Screenshot 2026-12-14 213004" src="https://github.com/user-attachments/assets/43fc880b-17ad-4ff4-a625-c0705a906e1e" />

### Experiment 1 Questions

1. **Must the elements of an array be filled in order, starting from index 0?**

Explanation: no. When `new String[4][2]` is executed, all 8 elements are created at once, and each element can be reached directly through its row and column index. So `audience[3][1]` can be filled before `audience[0][0]`. Elements that are not filled simply keep their default value (`null` for `String`).

2. **Comment out `audience[3][1] = "Hana";`. What is printed for row 4?**

Explanation: the output of row 4 becomes `Gisel 	 null`. An array of type `String` is filled with the default value `null` when it is created, and `printf` with `%s` prints a `null` reference as the text "null". Because `audience[3][1]` was never assigned, it still holds that default value.

3. **Why is it important to fill every element before the array is displayed?**

Explanation: elements that are not filled contain `null`, so the output is incomplete and misleading. It can also cause a `NullPointerException` if the program calls a method on an empty element, for example `audience[3][1].length()`. Filling all elements first makes sure the data is complete and safe to process.

4. **Explain the purpose of `audience.length` and `audience[0].length`.**

   Code added after Step 4:

   ```java
   System.out.println(audience.length);
   System.out.println(audience[0].length);
   System.out.println(audience[1].length);
   System.out.println(audience[2].length);
   System.out.println(audience[3].length);
   ```

   Output: <img width="245" height="146" alt="Screenshot 2026-12-14 213155" src="https://github.com/user-attachments/assets/f61c655d-eb30-4290-ab08-acfcf83bcc7b" />

Explanation: `audience.length` is the number of **rows** (the length of the outer array), which is 4. `audience[0].length` is the number of **columns** in row 0 (the length of the inner array), which is 2. In a 2-dimensional array, each row is itself an array, so every row has its own `length`.

5. **Do `audience[0].length` to `audience[3].length` have the same value? Why?**

Explanation: yes, all of them are 2. The array was created with `new String[4][2]`, which creates 4 rows and gives every row exactly 2 columns.

6. **Display the length of every row using a `for` loop.**

   ```java
   System.out.println(audience.length);

   for (int i = 0; i < audience.length; i++) {
       System.out.println("Length of row " + (i + 1) + ": " + audience[i].length);
   }
   ```

   Output: <img width="175" height="92" alt="Screenshot 2026-12-14 213542" src="https://github.com/user-attachments/assets/b1ece917-dac7-48ea-bbe5-2bffbee79d0a" />

Explanation: the loop runs from `i = 0` to `audience.length - 1`, so it visits every row once and prints the length of that row.

8. **Display the length of every row using a `foreach` loop.**

   ```java
   System.out.println(audience.length);

   for (String[] rowAudience : audience) {
       System.out.println("Row length: " + rowAudience.length);
   }
   ```

   Output: <img width="167" height="92" alt="Screenshot 2026-12-14 214001" src="https://github.com/user-attachments/assets/b567f73e-2c1f-44ce-9012-3ba34d3abe7e" />


Explanation: each element of `audience` is a `String[]` (one row), so the loop variable must be of type `String[]`. In each iteration `rowAudience` holds one entire row.

9. **Display the names in row 3 using a `for` loop.**

   ```java
   System.out.println("Audience in row 3: ");

   for (int i = 0; i < audience[2].length; i++) {
       System.out.println(audience[2][i]);
   }
   ```

   Output: <img width="307" height="176" alt="Screenshot 2026-12-14 214800" src="https://github.com/user-attachments/assets/a23f32fa-42bb-4ce4-aad3-7dd4b12ebaac" />


Explanation: row 3 has index 2. The loop goes through every column of that row (`i = 0` and `i = 1`) and prints `audience[2][i]`.

10. **Modify Question 8 to use a `foreach` loop.**

   ```java
   System.out.println("Audience in row 3: ");

   for (String name : audience[2]) {
       System.out.println(name);
   }
   ```

   Output: <img width="224" height="146" alt="Screenshot 2026-12-14 215157" src="https://github.com/user-attachments/assets/18fcdf13-aaae-48e5-b91a-3947b30646c9" />


Explanation: `audience[2]` is a one-dimensional `String[]`, so the loop variable is a `String`. The result is the same    as Question 8, but without an index variable.

11. **Display the audience of every row using `String.join()`.**

    ```java
    for (int i = 0; i < audience.length; i++) {
        System.out.println("Audience in row " + (i + 1) + ": " + String.join(", ", audience[i]));
    }
    ```

    Output: <img width="279" height="117" alt="Screenshot 2026-12-14 215401" src="https://github.com/user-attachments/assets/a007405e-b1df-450e-8bb1-47a5ca039409" />

Explanation: the `for` loop selects one row at a time, and `String.join()` combines all names in that row into a single text separated by a comma and a space.

12. **What are the advantages and disadvantages of `foreach` compared to `for`?**

Explanation: the advantages of `foreach` are that the code is shorter and easier to read, and there is no index variable, so mistakes such as `i <= length` (off by one) cannot happen. Its disadvantages are that it does not provide the index of the element, it cannot be used to change the elements of a primitive array, it cannot loop only over part of the array or in reverse order, and it cannot easily process two arrays at the same time. `for` is more flexible but requires more careful handling of the index.

13. **What is the maximum row index of `audience`? Where does this value come from?**

Explanation: the maximum row index is **3**. It comes from `audience.length - 1`, where `audience.length` is 4 (the first dimension in `new String[4][2]`). Indexes start at 0, so the valid row indexes are 0, 1, 2, and 3.

14. **What is the maximum column index? Is it the same for every row?**

Explanation: the maximum column index is **1**, which comes from `audience[i].length - 1` with a row length of 2. In this program it is the same for every row, because all rows were created with 2 columns. In a jagged array, however, each row can have a different maximum column index.

15. **What does `String.join()` do? Explain its parameters.**

Explanation: `String.join()` combines several strings into one string, with a separator placed between them. It receives two parameters: the first is the **delimiter** (the separator text, for example `", "`), and the second is the **elements** to be joined, which can be a `String[]` array (like `audience[i]`) or a list of strings. For `String.join(", ", audience[0])` the result is `Amin, Bena`.

### Discussion Questions

1. **What happens with `audience[1] = null;` followed by `audience[1].length`? Compare it with `audience[1][0] = null;`.**

Explanation: `audience[1] = null;` removes the whole row, so `audience[1]` no longer refers to any array. Calling `audience[1].length` then throws a `NullPointerException`, because there is no array whose length can be read. In contrast, `audience[1][0] = null;` only sets one element to `null`. The row still exists, so `audience[1].length` is still 2. In short, a **null row** means the array itself is missing, while a **null element** means the array exists but that one slot is empty.

2. **Can `audience.length` change after the array has been created? What if a row must be added?**

Explanation: no. The size of an array in Java is fixed when it is created. To add a row, a new, larger array must be created and the old data copied into it (for example with `Arrays.copyOf()`). This is a limitation of arrays: the size must be known in advance, and resizing is expensive. When the amount of data changes often, a dynamic structure such as `ArrayList` is more suitable.

---

## 2: PERCOBAAN 2 – SCANNER AND LOOPS FOR INPUT AND OUTPUT OF A 2-DIMENSIONAL ARRAY

### Basic version (Steps 1–3)

**File:** `CinemaWithScanner05.java`

```java
import java.util.Scanner;

public class CinemaWithScanner05 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int row, col;
        String name, choice;
        String[][] audience = new String[4][2];

        while (true) {
            System.out.print("Enter name: ");
            name = sc.nextLine();
            System.out.print("Enter row: ");
            row = sc.nextInt();
            System.out.print("Enter column: ");
            col = sc.nextInt();
            sc.nextLine();

            audience[row - 1][col - 1] = name;

            System.out.print("Add another audience member? (y/n): ");
            choice = sc.nextLine();

            if (choice.equalsIgnoreCase("n")) {
                break;
            }
        }
    }
}
```

Output (sample input session): <img width="278" height="266" alt="Screenshot 2026-12-14 215736" src="https://github.com/user-attachments/assets/18dd34e5-2ea8-4bd9-83cd-b6e041280ced" />


### Experiment 2 Questions

1. **Must the elements of an array be filled from Scanner in order, starting from index 0?**

Explanation: no. The user chooses the row and column, so the data can be stored in any seat in any order. The program writes directly to `audience[row - 1][col - 1]`. The `- 1` is needed because the user counts seats from 1, while array indexes start at 0.

2. **Modify the program to show a menu (1. Enter audience data, 2. Show the audience list, 3. Exit).**
3. **Handle a row or column number that does not exist.**
4. **Warn the user if the seat is already taken, then ask for the row and column again.**
5. **In menu 2, display `***` instead of `null` for an empty seat.**

   Questions 2 to 5 are combined in one program.

   **File:** `CinemaMenu05.java`

   ```java
   import java.util.InputMismatchException;
   import java.util.Scanner;

   public class CinemaMenu05 {
       public static void main(String[] args) {
           Scanner sc = new Scanner(System.in);
           String[][] audience = new String[4][2];
           int menu;

           do {
               System.out.println("\n===== CINEMA MENU =====");
               System.out.println("1. Enter audience data");
               System.out.println("2. Show the audience list");
               System.out.println("3. Exit");
               System.out.print("Choose menu: ");

               try {
                   menu = Integer.parseInt(sc.nextLine().trim());
               } catch (NumberFormatException e) {
                   menu = 0;
               }

               switch (menu) {
                   case 1:
                       System.out.print("Enter name: ");
                       String name = sc.nextLine();

                       boolean saved = false;
                       while (!saved) {
                           try {
                               System.out.print("Enter row: ");
                               int row = sc.nextInt();
                               System.out.print("Enter column: ");
                               int col = sc.nextInt();
                               sc.nextLine();

                               if (row < 1 || row > audience.length) {
                                   System.out.println("Row must be between 1 and " + audience.length + ".");
                               } else if (col < 1 || col > audience[row - 1].length) {
                                   System.out.println("Column must be between 1 and " + audience[row - 1].length + ".");
                               } else if (audience[row - 1][col - 1] != null) {
                                   System.out.println("Seat (" + row + "," + col + ") is already taken by "
                                           + audience[row - 1][col - 1] + ". Please choose another seat.");
                               } else {
                                   audience[row - 1][col - 1] = name;
                                   System.out.println("Audience member saved.");
                                   saved = true;
                               }
                           } catch (InputMismatchException e) {
                               System.out.println("Please enter numbers only.");
                               sc.nextLine();
                           }
                       }
                       break;

                   case 2:
                       System.out.println("\n===== AUDIENCE LIST =====");
                       for (int i = 0; i < audience.length; i++) {
                           System.out.print("Row " + (i + 1) + ": ");
                           for (int j = 0; j < audience[i].length; j++) {
                               String seat = (audience[i][j] == null) ? "***" : audience[i][j];
                               System.out.print(seat + "\t");
                           }
                           System.out.println();
                       }
                       break;

                   case 3:
                       System.out.println("Thank you!");
                       break;

                   default:
                       System.out.println("Invalid menu. Please choose 1, 2, or 3.");
               }
           } while (menu != 3);
       }
   }
   ```

   Output (using the sample data Agus, Indah, Sonya, Fuady, then trying a seat that is taken and a row that does not exist): <img width="416" height="270" alt="Screenshot 2026-12-14 220342" src="https://github.com/user-attachments/assets/57079ea5-41c7-4665-a011-5ccfb4b817c4" />


Explanation: the program shows the menu repeatedly in a `do-while` loop until the user chooses 3. In menu 1, the input is checked in this order: (a) the row must be between 1 and `audience.length`, (b) the column must be between 1 and `audience[row - 1].length`, and (c) the seat must be empty (`audience[row - 1][col - 1] == null`). The checks use `length`, not fixed numbers, and the range is checked before the seat is read, so the program never accesses an index outside the array. If a check fails, a message is displayed and the loop asks for the row and column again, without asking for the name again. In menu 2, the ternary expression `(audience[i][j] == null) ? "***" : audience[i][j]` replaces `null` with `***`.

### Discussion Questions

1. **If the user types letters at the row prompt, `nextInt()` throws an `InputMismatchException`. How should the program handle it?**

Explanation: the program should catch the exception with `try-catch`, show a clear message (for example "Please enter numbers only."), and ask for the input again. It is also important to call `sc.nextLine()` inside the `catch` block to remove the invalid text from the buffer. Without it, `nextInt()` would read the same invalid text again and the loop would never end. `CinemaMenu05.java` above does this.

2. **If the number of rows and columns is decided at run time, which part of the code must change? Why can a 2-dimensional array not change its size after it is created?**

Explanation: the array creation must change, from `new String[4][2]` to `new String[numRows][numCols]`, with the two values read from `Scanner` first. All loops and range checks must use `length` (not 4 or 2), as already done above. An array cannot change its size because Java allocates a fixed block of memory when the array is created. To get a different size, a new array must be created and the data copied.

---

## 3: PERCOBAAN 3 – 2-DIMENSIONAL ARRAY WITH ROWS OF DIFFERENT LENGTHS

**File:** `Numbers05.java`

```java
import java.util.Arrays;

public class Numbers05 {
    public static void main(String[] args) {
        int[][] myNumbers = new int[3][];
        myNumbers[0] = new int[5];
        myNumbers[1] = new int[3];
        myNumbers[2] = new int[1];

        for (int i = 0; i < myNumbers.length; i++) {
            System.out.println(Arrays.toString(myNumbers[i]));
        }
    }
}
```

Output: <img width="244" height="182" alt="Screenshot 2026-12-14 220606" src="https://github.com/user-attachments/assets/d2097145-1416-4c8a-9deb-1c4f9a4af186" />


### Experiment 3 Questions

1. **What does `Arrays.toString()` do?**

Explanation: `Arrays.toString()` converts the contents of a one-dimensional array into a readable text in the format `[element1, element2, ...]`, so the whole array can be printed in one line without writing a manual loop. It belongs to the `java.util.Arrays` class, so `import java.util.Arrays;` is needed.

2. **Change the call to `Arrays.toString(myNumbers)`. What is displayed?**

   Output (the hexadecimal part will differ on each computer): <img width="277" height="83" alt="Screenshot 2026-12-14 220816" src="https://github.com/user-attachments/assets/faafe954-0114-434c-8c8c-7c5fa63d7bae" />


Explanation: `myNumbers` is an array whose elements are themselves arrays (references). `Arrays.toString()` only converts one level, so it calls `toString()` on each row, and a row of type `int[]` has no readable `toString()`. It prints the type and memory identity instead: `[I` means "array of int", and the number after `@` is a hash code.

3. **Run `Arrays.deepToString(myNumbers)`. Why is it needed for a 2-dimensional array?**

   Output: <img width="241" height="58" alt="Screenshot 2026-12-14 220954" src="https://github.com/user-attachments/assets/e18633a1-2398-4fc8-a14f-c518d1ebd167" />

   Explanation: `deepToString()` goes into the nested arrays (recursively) and prints the contents of every row, so the whole 2-dimensional array is shown in one line. It is needed because `toString()` only handles one level of an array, as seen in Question 2.

4. **What is the default value of an array element of type `int`?**

Explanation: the default value is `0`. This is why every element printed in Code 16 is 0 even though no value was assigned.

5. **Display the length of each row.**

   ```java
   for (int i = 0; i < myNumbers.length; i++) {
       System.out.println("Length of row " + (i + 1) + ": " + myNumbers[i].length);
   }
   ```

   Output: <img width="245" height="52" alt="Screenshot 2026-12-14 221219" src="https://github.com/user-attachments/assets/2d60b428-7c89-446d-8f95-f596deb8c1af" />


Explanation: each row was created separately with its own size (`new int[5]`, `new int[3]`, `new int[1]`), so each row reports a different length. This is a jagged array.

6. **Can the length of an array be changed after it has been instantiated?**

Explanation: no. The length is fixed when the array is created with `new`. What can be done is to create a new array with a different length and make the variable refer to it (and copy the old values if needed). The original array itself never changes size.

7. **Run `myNumbers[0] = new int[7];`, then print `myNumbers.length` and `myNumbers[0].length`. Which value changes?**

   ```java
   myNumbers[0] = new int[7];
   System.out.println(myNumbers.length);
   System.out.println(myNumbers[0].length);
   ```

   Output: <img width="206" height="100" alt="Screenshot 2026-12-14 221418" src="https://github.com/user-attachments/assets/221f9b34-34c2-407f-a2cb-3aca22e1fd87" />


Explanation: `myNumbers.length` stays 3, because the number of rows has not changed. `myNumbers[0].length` becomes 7, because row 0 now refers to a brand new array of length 7 (the old array of length 5 is discarded). The old row was not enlarged; it was replaced.

### Discussion Questions

1. **Why does `int[][] copy = myNumbers; copy[0][0] = 99;` also change `myNumbers[0][0]`? What is the difference from copying values with a loop?**

Explanation: the assignment `copy = myNumbers` does not copy any data. It only copies the **reference**, so `copy` and `myNumbers` point to the same array in memory. Changing it through `copy` is therefore visible through `myNumbers` too, and `System.out.println(myNumbers[0][0]);` prints `99`. When values are copied one by one with a loop into a newly created array, the two arrays are independent, and a change in one does not affect the other.

2. **How should a 2-dimensional array be copied correctly? Is `clone()` enough?**

   ```java
   int[][] copy = new int[myNumbers.length][];
   for (int i = 0; i < myNumbers.length; i++) {
       copy[i] = Arrays.copyOf(myNumbers[i], myNumbers[i].length);
   }

   copy[0][0] = 99;
   System.out.println(myNumbers[0][0]); // 0 (not changed)
   ```

Explanation: this is a **deep copy**: a new outer array is created, and every row is copied into a new row. `clone()` alone is not enough, because it only makes a **shallow copy**. It copies the outer array, but the rows inside are still shared. Test: `int[][] c = myNumbers.clone(); c[0][0] = 99;` also changes `myNumbers[0][0]`, because `c[0]` and `myNumbers[0]` are the same row array.

---

## 4: PERCOBAAN 4 – SIAKAD CASE STUDY

**File:** `SIAKAD05.java`

```java
import java.util.Scanner;

public class SIAKAD05 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[][] scores = new int[4][3];

        // Average score of each student
        for (int i = 0; i < scores.length; i++) {
            System.out.println("Enter scores for student no. " + (i + 1));
            double totalPerStudent = 0;

            for (int j = 0; j < scores[i].length; j++) {
                System.out.print("Score for course " + (j + 1) + ": ");
                scores[i][j] = sc.nextInt();
                totalPerStudent += scores[i][j];
            }

            System.out.println("Average score: " + totalPerStudent / scores[i].length);
        }

        // Average score of each course
        System.out.println("\n========================================");
        System.out.println("Average score of each course:");

        for (int j = 0; j < scores[0].length; j++) {
            double totalPerCourse = 0;

            for (int i = 0; i < scores.length; i++) {
                totalPerCourse += scores[i][j];
            }

            System.out.println("Course " + (j + 1) + ": " + totalPerCourse / scores.length);
        }
    }
}
```

Output (sample data: 80, 90, 70 / 75, 85, 65 / 90, 95, 100 / 60, 70, 80): <img width="313" height="158" alt="Screenshot 2026-12-14 221920" src="https://github.com/user-attachments/assets/68da00ee-ad44-48c5-9c6b-66ed0957ae92" />



Checkpoint (manual check for course 1): (80 + 75 + 90 + 60) / 4 = 305 / 4 = 76.25, which matches the program output.

### Experiment 4 Questions

1. **Modify the SIAKAD program so that the number of students and courses can be decided while the program runs.**

   **File:** `SIAKADDynamic05.java`

   ```java
   import java.util.Scanner;

   public class SIAKADDynamic05 {
       public static void main(String[] args) {
           Scanner sc = new Scanner(System.in);

           int numStudents;
           do {
               System.out.print("Enter number of students: ");
               numStudents = sc.nextInt();
           } while (numStudents < 1);

           int numCourses;
           do {
               System.out.print("Enter number of courses: ");
               numCourses = sc.nextInt();
           } while (numCourses < 1);

           int[][] scores = new int[numStudents][numCourses];

           for (int i = 0; i < scores.length; i++) {
               System.out.println("Enter scores for student no. " + (i + 1));
               double totalPerStudent = 0;

               for (int j = 0; j < scores[i].length; j++) {
                   System.out.print("Score for course " + (j + 1) + ": ");
                   scores[i][j] = sc.nextInt();
                   totalPerStudent += scores[i][j];
               }

               System.out.println("Average score: " + totalPerStudent / scores[i].length);
           }

           System.out.println("\n========================================");
           System.out.println("Average score of each course:");

           for (int j = 0; j < scores[0].length; j++) {
               double totalPerCourse = 0;

               for (int i = 0; i < scores.length; i++) {
                   totalPerCourse += scores[i][j];
               }

               System.out.println("Course " + (j + 1) + ": " + totalPerCourse / scores.length);
           }
       }
   }
   ```

   ! <img width="245" height="152" alt="Screenshot 2026-12-14 222244" src="https://github.com/user-attachments/assets/5275c913-ad29-4ef3-b58d-0fee7dd06212" />

Explanation: the program first reads `numStudents` and `numCourses` (and repeats the question if the value is less than 1, since an array with no rows would make `scores[0]` fail). The array is then created with `new int[numStudents][numCourses]`. Every loop uses `scores.length` (students) and `scores[i].length` (courses) instead of fixed numbers such as 4 or 3, so the calculations stay correct for any size.

### Discussion Questions

1. **What happens if `totalPerStudent` is declared outside the outer loop?**

   Explanation: the variable would not be reset to 0 for each student, so the totals of previous students would accumulate. For example, if student 1 has scores 80, 90, 70 (total 240, average 80.0) and student 2 has 75, 85, 65 (total 225), the total for student 2 would become 240 + 225 = 465, and the average would be 465 / 3 = 155.0 instead of 75.0. Declaring it inside the outer loop makes it start from 0 for every student.

2. **If scores that are not yet entered hold the default value 0, how does this affect the average? Should the program distinguish "not entered" from "a score of 0"?**

   Explanation: the zeros are counted in the total and in the divisor, so the average becomes lower than the real average of the scores that were actually entered. A score of 0 is a real value, while "not entered" means there is no data, and treating them the same gives wrong results. The program should distinguish them, for example by using `Integer[][]` (where `null` means not entered), by using a marker value such as -1, or by keeping a separate array of `boolean` flags. The average would then be calculated only from entered scores, dividing by the number of entered scores.

---

## 5: INDEPENDENT ASSIGNMENT – SURVEY

**File:** `Survey05.java`

```java
import java.util.Scanner;

public class Survey05 {
    public static void main(String[] args) {
        final int NUM_RESPONDENTS = 10;
        final int NUM_QUESTIONS = 6;

        Scanner sc = new Scanner(System.in);
        int[][] survey = new int[NUM_RESPONDENTS][NUM_QUESTIONS];

        // Input survey results (answers must be 1 to 5)
        for (int i = 0; i < NUM_RESPONDENTS; i++) {
            System.out.println("Respondent " + (i + 1));
            for (int j = 0; j < NUM_QUESTIONS; j++) {
                int answer;
                do {
                    System.out.print("  Question " + (j + 1) + " (1-5): ");
                    answer = sc.nextInt();
                    if (answer < 1 || answer > 5) {
                        System.out.println("  Answer must be between 1 and 5.");
                    }
                } while (answer < 1 || answer > 5);
                survey[i][j] = answer;
            }
        }

        double overallTotal = 0;

        // Average score of each respondent (row)
        System.out.println("\n===== AVERAGE PER RESPONDENT =====");
        for (int i = 0; i < NUM_RESPONDENTS; i++) {
            double total = 0;
            for (int j = 0; j < NUM_QUESTIONS; j++) {
                total += survey[i][j];
            }
            overallTotal += total;
            System.out.printf("Respondent %2d: %.2f%n", (i + 1), total / NUM_QUESTIONS);
        }

        // Average score of each question (column)
        System.out.println("\n===== AVERAGE PER QUESTION =====");
        for (int j = 0; j < NUM_QUESTIONS; j++) {
            double total = 0;
            for (int i = 0; i < NUM_RESPONDENTS; i++) {
                total += survey[i][j];
            }
            System.out.printf("Question %d: %.2f%n", (j + 1), total / NUM_RESPONDENTS);
        }

        // Overall average
        System.out.println("\n===== OVERALL AVERAGE =====");
        System.out.printf("Overall average: %.2f%n", overallTotal / (NUM_RESPONDENTS * NUM_QUESTIONS));
    }
}
```

Sample input data (one respondent per line, 6 answers each):

```
5 4 4 5 3 3
3 3 4 2 3 3
5 5 5 5 5 5
4 4 4 4 4 4
2 4 3 3 3 3
5 3 4 4 4 4
1 2 2 2 2 3
5 4 5 4 5 4
3 4 3 4 3 4
5 5 4 5 4 4
```

Output: <img width="686" height="157" alt="Screenshot 2026-12-14 222710" src="https://github.com/user-attachments/assets/a69aab0d-5bcb-48c7-ab6e-b57e05a4cb43" />


Explanation: the survey results are stored in a 2-dimensional array where each **row** is a respondent and each **column** is a question. The numbers of respondents and questions are stored in the constants `NUM_RESPONDENTS` and `NUM_QUESTIONS`, so every loop uses the same bounds and they are easy to change. The average per respondent adds up one row and divides by the number of questions. The average per question adds up one column (the outer loop is over columns `j`, the inner loop over rows `i`) and divides by the number of respondents. The overall average is the sum of all answers divided by 10 × 6 = 60. Answers outside 1 to 5 are rejected and asked again.

---

## 6: REFLECTION

1. **Name two real-world situations that can be modeled with a 2-dimensional array, and explain what the rows and columns represent.**

   Explanation: (a) A student score table in SIAKAD: each row is a student and each column is a course. (b) A cinema or classroom seating chart: each row is a row of seats and each column is a seat position in that row. Other examples are a chess board, a spreadsheet, or a pixel image.

2. **What is the main difference between a square 2-dimensional array and a jagged array? Give one example use case for each.**

   Explanation: in a square (regular) 2-dimensional array, all rows have the same number of columns (for example `new int[4][3]`). In a jagged array, each row can have a different length (for example `new int[3][]` with rows of 5, 3, and 1). A square array is suitable for a score table or a seating chart where every row has the same number of items. A jagged array is suitable for data with a varying size per row, such as a list of the courses taken by each student, where every student takes a different number of courses.

3. **In which part of this jobsheet did you make index mistakes most often? How can you prevent them?**

   Explanation: I made index mistakes most often when converting the row and column numbers entered by the user into array indexes (the `- 1` in `audience[row - 1][col - 1]`), and when mixing up rows and columns in the nested loops of the course averages (Code 21). To prevent them, I use `length` (`scores.length` for rows and `scores[i].length` for columns) instead of fixed numbers, check the range before accessing an element, use clear variable names (`i` for rows and `j` for columns), and test the program with the smallest and largest valid input.

---

## 7: CONCLUSION

In this lab, I learned how to declare, create, fill, and display 2-dimensional arrays in Java using row and column indexes, and how `length` and `audience[i].length` give the number of rows and the number of columns of each row. I practiced nested loops with `for` and `foreach`, input validation with `Scanner`, jagged arrays, and the difference between copying a reference and copying the actual values.

I applied these concepts to a cinema seating program and a SIAKAD score program to calculate the average per row (student) and per column (course), and combined everything in a survey program with 10 respondents and 6 questions. Overall, 2-dimensional arrays are a practical way to store table-like data, and using `length` and constants in every loop keeps the program correct when the data size changes.
