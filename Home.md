Welcome to the socket-calculator wiki!

# Socket Calculator Project

## Author
김현준 (202235032)

## Files
- CalculatorServer.java : server code
- CalculatorClient.java : client code

## How to run
1. javac *.java
2. java CalculatorServer
3. java CalculatorClient

## MYP/1.0 Protocol Specification

### Overview

This document describes the MYP/1.0 protocol, a custom text-based protocol designed for a socket-based client/server calculator program. The overall structure follows the request-response style of HTTP, and all messages are transmitted using ASCII text as required by the assignment.

---

## MYP Request Method (Client Request)

### 1. Transmission Format

* The client sends a single line of user input (ASCII text).
* Leading and trailing whitespace is removed via `.trim()`.
* The message is sent to the server using `println()`, which appends a trailing newline character (`\n`) to mark the end of the request.
* **Example:** `ADD 10 20\n`

### 2. Request Syntax

A valid request must consist of **exactly three tokens** separated by spaces: `operator num1 num2`

* **Rules:**
    * `operator`: Must be one of `ADD`, `SUB`, `MUL`, or `DIV`. The server uses `.toUpperCase()`, so operator commands are **case-insensitive** (e.g., `add` is valid).
    * `num1`, `num2`: Must be operands that `.Double.parseDouble()` can parse (supports both integer and floating-point values).
    * Multiple spaces between tokens are treated as a single delimiter by `StringTokenizer`. (e.g., `ADD  10   20` is valid).
    * **Exception:** If the user enters "bye" or "BYE", the token count rule is ignored and a connection-close request is sent to the server.

---

## MYP Response Method (Server Response)

Responses are generated using the server's `ok()` or `err()` functions.

### 1. Transmission Format

* All responses begin with a status line: `MYP/1.0 <StatusCode> <StatusMessage>`.
* Responses end with a **blank line** (`\n\n`). The client stops reading the response when it detects this blank line.

### 2. Success Response

* **`200 OK`**: Returned when the request is valid and processed successfully.
    * **Example:**
        ```
        MYP/1.0 200 OK
        Result: 30
        
        ```
* **On "bye" request:**
    * **Example:**
        ```
        MYP/1.0 200 OK
        Result: BYE
        
        ```

### 3. Error Responses

* **`400 Bad Request`**: Occurs when the request format is invalid.
    * **Token count is not 3:**
        `Error: INVALID_ARGUMENT_COUNT`
        `Message: format: OPERATION A B (e.g. ADD 10 20)`
    * `num1` **or** `num2` **is not a number:**
        `Error: NUMBER_FORMAT`
        `Message: A and B must be numbers`

* **`422 UNPROCESSABLE_ENTITY`**: Occurs when the request syntax is valid but the operation is logically impossible.
    * **Division by zero:**
        `Error: DIV_BY_ZERO`
        `Message: divided by zero`

* **`501 NOT_IMPLEMENTED`**: Occurs when the `operator` is not supported (e.g., `MIN`, `MOD`).
    * **Unknown operation:**
        `Error: UNKNOWN_OPERATION`
        `Message: supported ADD, SUB, MUL, DIV`



