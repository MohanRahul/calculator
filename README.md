# Ex.No:06 JavaScript Calculator
## Date: 4.12.2026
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
### HTML:

<!DOCTYPE html>


<html>


  
<head>
  
    <title>Simple Calculator</title>
    
    <link rel="stylesheet" href="style.css">
    
</head>

  
<body>



<div class="calculator">
  
    <input type="text" id="display" readonly>

    <div class="buttons">

        <button onclick="clearDisplay()">C</button>

        <button onclick="appendValue('/')">/</button>

        <button onclick="appendValue('*')">*</button>

        <button onclick="appendValue('-')">-</button>

        <button onclick="appendValue('7')">7</button>

        <button onclick="appendValue('8')">8</button>

        <button onclick="appendValue('9')">9</button>

        <button onclick="appendValue('+')">+</button>

        <button onclick="appendValue('4')">4</button>

        <button onclick="appendValue('5')">5</button>

        <button onclick="appendValue('6')">6</button>

        <button onclick="calculate()">=</button>

        <button onclick="appendValue('1')">1</button>

        <button onclick="appendValue('2')">2</button>

        <button onclick="appendValue('3')">3</button>

        <button onclick="appendValue('0')">0</button>

    </div>

</div>

<script src="script.js"></script>

</body>
</html>

### CSS:
body{
    font-family:Arial, sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    background-color:#f0f0f0;
}

.calculator{
    background-color:#333;
    padding:20px;
    border-radius:10px;
    width:250px;
}

#display{
    width:100%;
    height:50px;
    font-size:24px;
    text-align:right;
    margin-bottom:10px;
}

.buttons{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:5px;
}

button{
    padding:15px;
    font-size:18px;
    cursor:pointer;
}

### JS :
function appendValue(value)
{
    document.getElementById("display").value += value;
}

function clearDisplay()
{
    document.getElementById("display").value = "";
}

function calculate()
{
    let expression =
    document.getElementById("display").value;

    let result = eval(expression);

    document.getElementById("display").value =
    result;
}


## OUTPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a61c38b5-fce4-4ad8-aaa3-c637d3442678" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


