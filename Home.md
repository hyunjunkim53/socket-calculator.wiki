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
1. Overview
This document describes the MYP/1.0 protocol, a custom text-based protocol designed for a socket-based client/server calculator program.
The overall structure follows the request–response style of HTTP, and all messages are transmitted using ASCII text as required by the assignment.

2. MYP Request Method
(1) Transmission
The client reads one line of user input (ASCII text).
Leading and trailing whitespace is removed.
The message is sent to the server with a trailing newline character ("\n").

Example:
ADD 10 20\n

(2) Request Format
A valid request must consist of exactly three tokens separated by spaces: operator num1 num2

operator : arithmetic operation (ADD, SUB, MUL, DIV)
num1, num2 : operands (integer or floating-point numbers)

Rules:
Multiple spaces are treated as a single delimiter.
Operator is case-insensitive (ADD, add, Add are all valid).
num1 and num2 are parsed using Double.parseDouble(), supporting both integer and floating-point values.
If the user enters "bye" or "BYE", the token count rule is ignored and a connection-close request is sent to the server.

3. MYP Response Method
Responses are generated using the server's ok() or err() functions.

General response format:
MYP/1.0 <status code> <status message>
<Field>: <Value>

Responses end with a blank line.
The client stops reading when it detects this blank line.

(1) Success Response
Status: 200 OK
Returned when the request is valid and processed successfully.

Example:
MYP/1.0 200 OK
Result: 30

If the client sends "bye":
MYP/1.0 200 OK
Result: BYE

(2) Error Responses
[400 Bad Request]
Occurs when the request format is invalid.

Cases:
Token count is not 3
Error: INVALID_ARGUMENT_COUNT
Message: format: OPERATION A B (e.g. ADD 10 20)

num1 or num2 is not a number
Error: NUMBER_FORMAT
Message: A and B must be numbers

[422 UNPROCESSABLE_ENTITY]
Occurs when division by zero is attempted.

Error: DIV_BY_ZERO
Message: divided by zero

[501 NOT_IMPLEMENTED]
Occurs when the operator is not supported.

Error: UNKNOWN_OPERATION
Message: supported ADD, SUB, MUL, DIV



