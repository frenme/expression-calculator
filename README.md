Evaluates arithmetic such as 2 + 3 * (4 - 1). Plus, minus, multiply, divide and brackets, with the usual order of operations.

    mvn -q package
    java -jar target/calculator-1.0.jar "2 + 3 * (4 - 1)"

Without an argument it reads one line from the keyboard. A bad expression prints error: and no number.
