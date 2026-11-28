# SmartLife-Scientific-Calculator
A modern scientific calculator using HTML, CSS and JavaScript
#include<iostream>
#include<cmath>
using namespace std;
int main()
{
    int choice;
    double num1, num2, result, angle, totalMarks, obtainedMarks, percentage;
    long long factorial;

    cout << "==============================" << endl;
    cout << " CALCULATOR" << endl;
    cout << "==============================" << endl;
    cout << "1. Addition" << endl;
    cout << "2. Subtraction" << endl;
    cout << "3. Multiplication" << endl;
    cout << "4. Division" << endl;
    cout<< "5. Square Root" << endl;
    cout<< "6. Power" << endl;
    cout<< "7. Factorial" << endl;
    cout<< "8. sin " << endl;
    cout<< "9. cos" << endl;
    cout<< "10. tan" << endl;
    cout<< "11. sine" << endl;
    cout<< "12. cose" << endl;
    cout<< "13. tangent" << endl;
    cout<< "14. Log" << endl;
    cout<< "15. Percentage" << endl;
    cout<< "16. Exit" << endl;

    cout << "Enter your choice (1-16): ";
    
    cin >> choice;

    switch(choice)
    {
        case 1:
            cout << "Addition selected." << endl;
            // Call the function for Addition
            break;
        case 2:
            cout << "Subtraction selected." << endl;
            // Call the function for Subtraction
            break;
        case 3:
            cout << "Multiplication selected." << endl;
            // Call the function for Multiplication
            break;
        case 4:
            cout << "Division selected." << endl;
            // Call the function for Division
            break;
        case 5:
            cout << "Square Root selected." << endl;
            // Call the function for Square Root
            break;
        case 6:
            cout << "Power selected." << endl;
            // Call the function for Power
            break;
        case 7:
            cout << "Factorial selected." << endl;
            // Call the function for Factorial
            break;
        case 8:
            cout << "Sine selected." << endl;
            // Call the function for Sine
            break;
        case 9:
            cout << "Cosine selected." << endl;
            // Call the function for Cosine
            break;
        case 10:
            cout << "Tangent selected." << endl;
            // Call the function for Tangent
            break;
        case 11:
            cout << "Sine (in degrees) selected." << endl;
            // Call the function for Sine (in degrees)
            break;
        case 12:
            cout << "Cosine (in degrees) selected." << endl;
            // Call the function for Cosine (in degrees)
            break;
        case 13:
            cout << "Tangent (in degrees) selected." << endl;
            // Call the function for Tangent (in degrees)
            break;
        case 14:
            cout << "Logarithm selected." << endl;
            // Call the function for Logarithm
            break;
        case 15:
            cout << "Percentage selected." << endl;
            // Call the function for Percentage
            break;
        case 16:
            cout << "Exiting the calculator." << endl;
            break;
        default:
            cout << "Invalid choice. Please select a valid option." << endl;
            break;
    }

    switch(choice)
    {
        case 1:
        cout << "Enter two numbers: ";
        cin>>num1>>num2;
        cout<<"The sum is: "<<num1+num2<<endl;
        break;
    case 2:
        cout << "Enter two numbers: ";
        cin>>num1>>num2;
        cout<<"The difference is: "<<num1-num2<<endl;
        break;
        case 3:
        cout << "Enter two numbers: ";
        cin>>num1>>num2;
        cout<<"The product is: "<<num1*num2<<endl;
        break;
    case 4:
        cout << "Enter two numbers: ";
        cin>>num1>>num2;
        if(num2 == 0)
        {
            cout << "Error: Division by zero is not allowed." << endl;
        }
        else
        {
            cout<<"The quotient is: "<<num1/num2<<endl;
        }
        break;

    case 5:
        cout << "Enter a number: ";
        cin>>num1;
        if(num1 < 0)
        {
            cout << "Error: Square root of a negative number is not defined." << endl;
        }
        else
        {
            cout<<"The square root is: "<<sqrt(num1)<<endl;
        }
        break;

        case 6:
        cout << "Enter a base and exponent: ";
        cin>>num1>>num2;
        cout<<"The Power is : "<<pow(num1,num2)<<endl;
        break;

        case 7:
        cout << "Enter a number: ";
        cin>>num1;
        factorial = 1;
        for(long long i=1; i<=num1; ++i)
        {
            factorial *= i;
        }
        cout << "The factorial of " << num1 << " is: " << factorial << endl;
        break;

        case 8:
        cout << "Enter an angle in degrees: ";
        cin >> angle;
        cout << "The sine of " << angle << " degrees is: " << sin(angle * 3.141592653589793 / 180) << endl;
        break;

        case 9:
        cout << "Enter an angle in degrees: ";
        cin >> angle;
        cout << "The cosine of " << angle << " degrees is: " << cos(angle * 3.141592653589793 / 180)<< endl;
        break;

        case 10:
        cout << "Enter an angle in degrees: ";
        cin >> angle;
        cout << "The tangent of " << angle << " degrees is: " << tan(angle * 3.141592653589793 / 180) << endl;
        break;

        case 11:
        cout << "Enter an angle in degrees: ";
        cin >> angle;
        cout << "The sine of " << angle << " degrees is: " << sin(angle * 3.141592653589793 / 180) << endl;
        break;

        case 12:
        cout << "Enter an angle in degrees: ";
        cin >> angle;
        cout << "The cosine of " << angle << " degrees is: " << cos(angle * 3.141592653589793 / 180) << endl;
        break;

        case 13:
        cout << "Enter an angle in degrees: ";
        cin >> angle;
        cout << "The tangent of " << angle << " degrees is: " << tan(angle * 3.141592653589793 / 180) << endl;
        break;

        case 14:
        cout << "Enter a number: ";
        cin >> num1;
        if(num1 <= 0)
        {
            cout << "Error: Logarithm of a non-positive number is not defined." << endl;
        }
        else
        {
            cout << "The logarithm of " << num1 << " is: " << log(num1) << endl;
        }
        break;

        case 15:
        cout << "Enter the total marks and obtained marks: ";
        cin >> totalMarks >> obtainedMarks;
        percentage = (obtainedMarks / totalMarks) * 100;
        cout << "The percentage is: " << percentage << "%" << endl;
        break;

        case 16:
            cout << "Exiting the calculator." << endl;
            break;

        default:
            cout << "Invalid choice. Please select a valid option." << endl;
            break;

    }

}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SmartLife Scientific Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="background-orb orb-one"></div>
    <div class="background-orb orb-two"></div>

    <header>
        <div class="logo">
            <span class="logo-icon">✦</span>
            <div>
                <h2>SmartLife</h2>
                <p>SCIENTIFIC CALCULATOR</p>
            </div>
        </div>

        <button id="themeToggle" class="theme-btn" aria-label="Toggle theme">
            ☀️
        </button>
    </header>

    <main>
        <section class="calculator">

            <div class="calculator-top">
                <div>
                    <span class="status-dot"></span>
                    <span class="online-text">SYSTEM ONLINE</span>
                </div>
                <span class="version">V 1.0</span>
            </div>

            <div class="display">
                <div class="display-label">CALCULATION</div>
                <div id="history" class="history"></div>
                <input
                    type="text"
                    id="screen"
                    value="0"
                    readonly
                    aria-label="Calculator display"
                >
                <div class="display-bottom">
                    <span id="modeText">DEG MODE</span>
                    <span>SMART CALCULATOR</span>
                </div>
            </div>

            <div class="mode-row">
                <button id="angleToggle" class="mode-btn active">DEG</button>
                <span class="mode-description">ANGLE MODE</span>
                <span class="powered">POWERED BY SMARTLIFE</span>
            </div>

            <div class="buttons">

                <button class="btn function" data-action="clear">AC</button>
                <button class="btn function" data-action="delete">DEL</button>
                <button class="btn function" data-value="(">(</button>
                <button class="btn function" data-value=")">)</button>
                <button class="btn operator" data-value="/">÷</button>

                <button class="btn scientific" data-action="sin">sin</button>
                <button class="btn scientific" data-action="cos">cos</button>
                <button class="btn scientific" data-action="tan">tan</button>
                <button class="btn scientific" data-action="sqrt">√</button>
                <button class="btn operator" data-value="^">xʸ</button>

                <button class="btn scientific" data-action="log">log</button>
                <button class="btn scientific" data-action="ln">ln</button>
                <button class="btn scientific" data-action="factorial">n!</button>
                <button class="btn scientific" data-value="3.141592653589793">π</button>
                <button class="btn operator" data-value="*">×</button>

                <button class="btn number" data-value="7">7</button>
                <button class="btn number" data-value="8">8</button>
                <button class="btn number" data-value="9">9</button>
                <button class="btn function" data-action="percent">%</button>
                <button class="btn operator" data-value="-">−</button>

                <button class="btn number" data-value="4">4</button>
                <button class="btn number" data-value="5">5</button>
                <button class="btn number" data-value="6">6</button>
                <button class="btn scientific" data-action="square">x²</button>
                <button class="btn operator" data-value="+">+</button>

                <button class="btn number" data-value="1">1</button>
                <button class="btn number" data-value="2">2</button>
                <button class="btn number" data-value="3">3</button>
                <button class="btn scientific" data-value="2.718281828459045">e</button>
                <button class="btn operator" data-action="sign">+/−</button>

                <button class="btn number zero" data-value="0">0</button>
                <button class="btn number" data-value=".">.</button>
                <button class="btn equals" data-action="calculate">=</button>

            </div>

            <div class="calculator-footer">
                <span>✦ PRECISION CALCULATIONS</span>
                <span>SMARTLIFE © 2026</span>
            </div>

        </section>
    </main>

    <footer>
        Designed by Mahir Bin Aqeel
    </footer>

    <script src="script.js"></script>
</body>
</html>

const screen = document.getElementById("screen");
const history = document.getElementById("history");
const themeToggle = document.getElementById("themeToggle");
const angleToggle = document.getElementById("angleToggle");
const modeText = document.getElementById("modeText");

let degreeMode = true;
let freshResult = false;

// Theme switching
const savedTheme = localStorage.getItem("smartlife-theme");

if (savedTheme === "light") {
    document.body.classList.add("light");
}

updateThemeIcon();

themeToggle.addEventListener("click", () => {
    document.body.classList.toggle("light");

    const theme = document.body.classList.contains("light")
        ? "light"
        : "dark";

    localStorage.setItem("smartlife-theme", theme);
    updateThemeIcon();
});

function updateThemeIcon() {
    themeToggle.textContent =
        document.body.classList.contains("light") ? "🌙" : "☀️";
}

// Degree / Radian switching
angleToggle.addEventListener("click", () => {
    degreeMode = !degreeMode;

    angleToggle.textContent = degreeMode ? "DEG" : "RAD";
    angleToggle.classList.toggle("active", degreeMode);

    modeText.textContent = degreeMode ? "DEG MODE" : "RAD MODE";
});

// Display helper
function getNumber() {
    return Number(screen.value);
}

function formatNumber(number) {
    if (!Number.isFinite(number)) {
        throw new Error("Invalid calculation");
    }

    if (Math.abs(number) < 1e-12) {
        number = 0;
    }

    return Number(number.toPrecision(12)).toString();
}

// Add values to display
function appendValue(value) {
    if (freshResult) {
        if ("0123456789.".includes(value)) {
            screen.value = "0";
        }
        freshResult = false;
    }

    if (screen.value === "0" && "0123456789".includes(value)) {
        screen.value = value;
    } else {
        screen.value += value;
    }
}

// Clear
function clearScreen() {
    screen.value = "0";
    history.textContent = "";
    freshResult = false;
}

// Delete
function deleteLast() {
    if (freshResult) {
        clearScreen();
        return;
    }

    screen.value = screen.value.slice(0, -1) || "0";
}

// Calculate expression
function calculate() {
    try {
        let expression = screen.value;

        // Only allow mathematical characters
        if (!/^[0-9+\-*/().\s^]+$/.test(expression)) {
            throw new Error("Invalid expression");
        }

        // Convert power symbol
        expression = expression.replace(/\^/g, "**");

        const result = Function('"use strict"; return (' +
            expression + ')')();

        history.textContent = screen.value + " =";

        screen.value = formatNumber(result);
        freshResult = true;

    } catch (error) {
        screen.value = "Error";
        freshResult = true;
    }
}

// Factorial
function factorial(number) {
    if (!Number.isInteger(number) || number < 0 || number > 170) {
        throw new Error("Invalid factorial");
    }

    let result = 1;

    for (let i = 1; i <= number; i++) {
        result *= i;
    }

    return result;
}

// Scientific calculations
function scientific(action) {
    try {
        const number = getNumber();
        let result;

        switch (action) {

            case "sin":
                result = Math.sin(
                    degreeMode ? number * Math.PI / 180 : number
                );
                break;

            case "cos":
                result = Math.cos(
                    degreeMode ? number * Math.PI / 180 : number
                );
                break;

            case "tan":
                const angle = degreeMode
                    ? number * Math.PI / 180
                    : number;

                if (Math.abs(Math.cos(angle)) < 1e-12) {
                    throw new Error("Undefined tangent");
                }

                result = Math.tan(angle);
                break;

            case "sqrt":
                if (number < 0) throw new Error("Invalid square root");
                result = Math.sqrt(number);
                break;

            case "square":
                result = number * number;
                break;

            case "log":
                if (number <= 0) throw new Error("Invalid logarithm");
                result = Math.log10(number);
                break;

            case "ln":
                if (number <= 0) throw new Error("Invalid logarithm");
                result = Math.log(number);
                break;

            case "factorial":
                result = factorial(number);
                break;

            case "percent":
                result = number / 100;
                break;

            case "sign":
                result = -number;
                break;

            default:
                return;
        }

        history.textContent = action.toUpperCase() +
            "(" + screen.value + ")";

        screen.value = formatNumber(result);
        freshResult = true;

    } catch (error) {
        screen.value = "Error";
        freshResult = true;
    }
}

// Button clicks
document.querySelectorAll(".btn").forEach(button => {

    button.addEventListener("click", () => {

        const value = button.dataset.value;
        const action = button.dataset.action;

        if (value !== undefined) {
            appendValue(value);
        }

        if (action === "clear") {
            clearScreen();
        }

        else if (action === "delete") {
            deleteLast();
        }

        else if (action === "calculate") {
            calculate();
        }

        else if (action) {
            scientific(action);
        }

    });

});

// Keyboard support
document.addEventListener("keydown", event => {

    const key = event.key;

    if (/^[0-9.]$/.test(key)) {
        appendValue(key);
    }

    else if (["+", "-", "*", "/", "(", ")", "^"].includes(key)) {
        appendValue(key);
    }

    else if (key === "Enter" || key === "=") {
        event.preventDefault();
        calculate();
    }

    else if (key === "Backspace") {
        deleteLast();
    }

    else if (key === "Escape") {
        clearScreen();
    }

    else if (key === "%") {
        scientific("percent");
    }

});

@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

:root {
    --bg: #080d1b;
    --panel: rgba(19, 29, 52, 0.88);
    --screen: #080f20;
    --text: #f5f7ff;
    --muted: #8492ad;
    --button: #192640;
    --button-hover: #293b5e;
    --accent: #5d8cff;
    --cyan: #25d9e8;
    --border: rgba(255,255,255,0.09);
    --shadow: rgba(0,0,0,0.55);
}

body.light {
    --bg: #e9eff9;
    --panel: rgba(255,255,255,0.88);
    --screen: #f0f4fc;
    --text: #19243a;
    --muted: #73819b;
    --button: #e2eaf8;
    --button-hover: #d0dcf1;
    --accent: #356de5;
    --cyan: #009eae;
    --border: rgba(30,50,90,0.12);
    --shadow: rgba(60,80,120,0.2);
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Inter', sans-serif;
}

body {
    min-height: 100vh;
    background: var(--bg);
    color: var(--text);
    transition: background 0.4s, color 0.4s;
    overflow-x: hidden;
    perspective: 1200px;
}

/* Animated background */

.background-orb {
    position: fixed;
    width: 350px;
    height: 350px;
    border-radius: 50%;
    filter: blur(100px);
    opacity: 0.25;
    z-index: -1;
    animation: float 7s ease-in-out infinite alternate;
}

.orb-one {
    background: #2866ff;
    top: 10%;
    left: 5%;
}

.orb-two {
    background: #00c6d7;
    bottom: 5%;
    right: 5%;
    animation-delay: 2s;
}

@keyframes float {
    from { transform: translateY(-25px) scale(0.9); }
    to { transform: translateY(35px) scale(1.15); }
}

/* Header */

header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 25px 7%;
}

.logo {
    display: flex;
    align-items: center;
    gap: 12px;
}

.logo-icon {
    font-size: 35px;
    color: var(--cyan);
    text-shadow: 0 0 20px var(--cyan);
}

.logo h2 {
    font-size: 21px;
    letter-spacing: 1px;
}

.logo p {
    font-size: 9px;
    letter-spacing: 2px;
    color: var(--muted);
    margin-top: 4px;
}

.theme-btn {
    width: 48px;
    height: 48px;
    border-radius: 15px;
    border: 1px solid var(--border);
    background: var(--panel);
    color: var(--text);
    font-size: 20px;
    cursor: pointer;
    transition: 0.3s;
    box-shadow: 0 5px 15px var(--shadow);
}

.theme-btn:hover {
    transform: rotate(20deg) translateY(-4px);
}

/* Main */

main {
    min-height: 80vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

/* 3D Calculator */

.calculator {
    width: min(100%, 490px);
    padding: 27px;
    border-radius: 28px;
    background: var(--panel);
    border: 1px solid var(--border);
    backdrop-filter: blur(25px);
    box-shadow:
        0 35px 70px var(--shadow),
        inset 0 1px 1px rgba(255,255,255,0.12),
        0 0 35px rgba(65,120,255,0.08);
    transform: rotateX(2deg);
    transition: transform 0.4s, box-shadow 0.4s;
    animation: appear 0.8s ease;
}

.calculator:hover {
    transform: rotateX(0deg) translateY(-5px);
    box-shadow: 0 40px 85px var(--shadow);
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(35px) rotateX(10deg);
    }
    to {
        opacity: 1;
        transform: translateY(0) rotateX(2deg);
    }
}

.calculator-top {
    display: flex;
    justify-content: space-between;
    margin-bottom: 22px;
    font-size: 10px;
    letter-spacing: 1.5px;
    color: var(--muted);
}

.status-dot {
    display: inline-block;
    width: 7px;
    height: 7px;
    background: #26e69a;
    border-radius: 50%;
    margin-right: 7px;
    box-shadow: 0 0 12px #26e69a;
}

.version {
    color: var(--cyan);
}

/* Display */

.display {
    background: var(--screen);
    border: 1px solid var(--border);
    border-radius: 18px;
    padding: 22px 18px;
    min-height: 145px;
    box-shadow: inset 0 5px 20px rgba(0,0,0,0.15);
    margin-bottom: 17px;
}

.display-label {
    color: var(--muted);
    font-size: 9px;
    letter-spacing: 2px;
}

.history {
    text-align: right;
    color: var(--muted);
    font-size: 13px;
    min-height: 27px;
    margin-top: 13px;
    overflow: hidden;
}

#screen {
    width: 100%;
    border: none;
    outline: none;
    background: transparent;
    color: var(--text);
    text-align: right;
    font-size: clamp(25px, 6vw, 37px);
    font-weight: 700;
    letter-spacing: 1px;
}

.display-bottom {
    display: flex;
    justify-content: space-between;
    margin-top: 13px;
    font-size: 9px;
    color: var(--muted);
    letter-spacing: 1px;
}

#modeText {
    color: var(--cyan);
}

/* Mode */

.mode-row {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 17px;
}

.mode-btn {
    background: var(--button);
    border: 1px solid var(--border);
    color: var(--muted);
    padding: 7px 14px;
    border-radius: 8px;
    cursor: pointer;
    font-size: 10px;
    font-weight: 700;
}

.mode-btn.active {
    background: var(--accent);
    color: white;
}

.mode-description, .powered {
    color: var(--muted);
    font-size: 9px;
    letter-spacing: 1px;
}

.powered {
    margin-left: auto;
    font-size: 8px;
}

/* Buttons */

.buttons {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 11px;
}

.btn {
    min-height: 58px;
    border: 1px solid var(--border);
    border-radius: 13px;
    background: var(--button);
    color: var(--text);
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    box-shadow:
        0 5px 0 rgba(0,0,0,0.22),
        0 8px 14px rgba(0,0,0,0.12),
        inset 0 1px 0 rgba(255,255,255,0.08);
    transition: transform 0.15s, background 0.2s, box-shadow 0.15s;
    transform: translateY(0);
}

.btn:hover {
    background: var(--button-hover);
    transform: translateY(-4px);
    box-shadow: 0 9px 16px rgba(0,0,0,0.2);
}

.btn:active {
    transform: translateY(3px) scale(0.96);
    box-shadow: none;
}

.function {
    color: #ff9eae;
}

.scientific {
    color: var(--cyan);
    font-size: 13px;
}

.operator {
    background: rgba(69,111,211,0.22);
    color: #8db3ff;
    font-size: 20px;
}

.equals {
    grid-column: span 2;
    background: linear-gradient(135deg, #3677ff, #7054e9);
    color: white;
    font-size: 25px;
    border: none;
    box-shadow: 0 6px 0 #2548a1, 0 10px 20px rgba(55,100,255,0.3);
}

.equals:hover {
    background: linear-gradient(135deg, #528bff, #896cff);
}

.zero {
    grid-column: span 2;
}

/* Footer */

.calculator-footer {
    display: flex;
    justify-content: space-between;
    margin-top: 23px;
    color: var(--muted);
    font-size: 8px;
    letter-spacing: 1px;
}

footer {
    text-align: center;
    padding: 20px;
    color: var(--muted);
    font-size: 11px;
}

footer span {
    color: #ff6380;
}

/* Mobile responsive */

@media(max-width: 480px) {
    header {
        padding: 20px 5%;
    }

    main {
        padding: 12px;
    }

    .calculator {
        padding: 17px;
        border-radius: 22px;
    }

    .buttons {
        gap: 8px;
    }

    .btn {
        min-height: 52px;
        border-radius: 10px;
    }

    .powered {
        display: none;
    }
}
