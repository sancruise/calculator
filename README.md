# Ex.No:06 JavaScript Calculator
## Date:26/11/26
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
index.html
```
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="calculator">
    <h2>Calculator</h2>

    <input type="text" id="display" readonly>

    <div class="buttons">
        <button onclick="clearDisplay()">C</button>
        <button onclick="deleteLast()">DEL</button>
        <button onclick="append('/')">÷</button>
        <button onclick="append('*')">×</button>

        <button onclick="append('7')">7</button>
        <button onclick="append('8')">8</button>
        <button onclick="append('9')">9</button>
        <button onclick="append('-')">−</button>

        <button onclick="append('4')">4</button>
        <button onclick="append('5')">5</button>
        <button onclick="append('6')">6</button>
        <button onclick="append('+')">+</button>

        <button onclick="append('1')">1</button>
        <button onclick="append('2')">2</button>
        <button onclick="append('3')">3</button>
        <button onclick="calculate()">=</button>

        <button onclick="append('0')">0</button>
        <button onclick="append('.')">.</button>
    </div>
</div>

<script src="script.js"></script>
</body>
</html>
```




## OUTPUT
<img width="1866" height="902" alt="Screenshot 2026-12-10 095833" src="https://github.com/user-attachments/assets/83ff848c-12e8-4056-a613-5baab4c8dbe1" />
<img width="1778" height="946" alt="Screenshot 2026-12-10 095849" src="https://github.com/user-attachments/assets/e877e644-0177-4a89-863b-33edeec3ecfa" />
<img width="1652" height="912" alt="Screenshot 2026-12-10 095933" src="https://github.com/user-attachments/assets/c17ca5c8-d54a-474d-b8c9-53fb7eeafc8e" />
<img width="1702" height="846" alt="Screenshot 2026-12-10 095945" src="https://github.com/user-attachments/assets/3d6b6ce9-6a5f-4db1-99ea-7a459edda2be" />
<img width="1620" height="852" alt="Screenshot 2026-12-10 100019" src="https://github.com/user-attachments/assets/801adc91-1bb7-458b-8955-f6fd666b77f8" />
<img width="1747" height="852" alt="Screenshot 2026-12-10 100034" src="https://github.com/user-attachments/assets/67135cc5-7a32-49df-9b1a-01f2a78587fe" />
<img width="1570" height="868" alt="Screenshot 2026-12-10 100056" src="https://github.com/user-attachments/assets/e9d50381-925f-4d05-8457-77264e669212" />
<img width="1702" height="877" alt="Screenshot 2026-12-10 100109" src="https://github.com/user-attachments/assets/3900a570-e135-4f62-8786-d0f554b714a8" />



## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


