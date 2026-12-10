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
<img width="1866" height="902" alt="Screenshot 2026-12-10 095833" src="https://github.com/user-attachments/assets/b257fad9-9b1a-4ce3-aa0b-319351591aa5" />
<img width="1778" height="946" alt="Screenshot 2026-12-10 095849" src="https://github.com/user-attachments/assets/0d1cf9ab-87ae-4a83-b464-bf87d33239f1" />
<img width="1652" height="912" alt="Screenshot 2026-12-10 095933" src="https://github.com/user-attachments/assets/b16093f0-e454-4d1d-a9b3-23626d3ce70d" />
<img width="1702" height="846" alt="Screenshot 2026-12-10 095945" src="https://github.com/user-attachments/assets/a3f9e31d-639a-4d0e-b76d-f0ded9fe97e2" />
<img width="1620" height="852" alt="Screenshot 2026-12-10 100019" src="https://github.com/user-attachments/assets/f41f1146-53ad-4fca-9110-42b0ecb29f72" />
<img width="1747" height="852" alt="Screenshot 2026-12-10 100034" src="https://github.com/user-attachments/assets/cb3c5c8f-5063-4d43-9409-40db50b5b9cc" />
<img width="1570" height="868" alt="Screenshot 2026-12-10 100056" src="https://github.com/user-attachments/assets/28f3e6d4-8db9-41cc-8767-643be3d6b74e" />
<img width="1702" height="877" alt="Screenshot 2026-12-10 100109" src="https://github.com/user-attachments/assets/28fc7ded-b86b-4bcf-b1bf-091a4f186e3d" />



## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


