import math
from tabulate import tabulate

while True:
    act = input("\nКоманда (+, -, *, /, //, %, round, abs, pow, sqrt, exit): ").strip()
    if act == "exit":
        break
    if act not in {"+", "-", "*", "/", "//", "%", "round", "abs", "pow", "sqrt"}:
        print("Неизвестная команда!"); continue
    try:
        op1 = float(input("op1: "))
        op2 = float(input("op2: ")) if act not in {"abs", "sqrt"} else None
        if act == "+": res = op1 + op2
        elif act == "-": res = op1 - op2
        elif act == "*": res = op1 * op2
        elif act == "/": res = op1 / op2
        elif act == "//": res = op1 // op2
        elif act == "%": res = op1 % op2
        elif act == "round": res = round(op1, int(op2))
        elif act == "abs": res = abs(op1)
        elif act == "pow": res = math.pow(op1, op2)
        elif act == "sqrt": res = math.sqrt(op1)
        print(tabulate([[op1, act, op2 if op2 is not None else "-", res]], headers=["op1", "act", "op2", "Ответ"], tablefmt="grid"))
    except (ValueError, ZeroDivisionError) as e:
        print("Ошибка:", e)
