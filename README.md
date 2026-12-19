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
import math, random
from tabulate import tabulate

ans, history = 0.0, []
binary = {"+", "-", "*", "/", "//", "%", "round", "pow"}
unary = {"abs", "sqrt", "fact", "cos", "sin", "log", "bin", "hex", "reverse"}
zero = {"dice", "coin", "avg"}

while True:
    act = input("\nКоманда (+ - * / // % round pow abs sqrt fact cos sin log bin hex reverse dice coin avg memory clear exit): ").strip()
    if act == "exit":
        break
    if act == "memory":
        print(f"Память (ans): {ans} | История: {history}"); continue
    if act == "clear":
        ans, history = 0.0, []; print("Память очищена!"); continue
    if act not in (binary | unary | zero):
        print("Неизвестная команда!"); continue
    try:
        raw1 = input("op1 (или ans): ").strip() if act not in zero else "0"
        op1 = ans if raw1 == "ans" else float(raw1)
        raw2 = input("op2 (или ans): ").strip() if act in binary else "0"
        op2 = ans if raw2 == "ans" else float(raw2)

        if act == "+": res = op1 + op2
        elif act == "-": res = op1 - op2
        elif act == "*": res = op1 * op2
        elif act == "/": res = op1 / op2
        elif act == "//": res = op1 // op2
        elif act == "%": res = op1 % op2
        elif act == "round": res = round(op1, int(op2))
        elif act == "pow": res = math.pow(op1, op2)
        elif act == "abs": res = abs(op1)
        elif act == "sqrt": res = math.sqrt(op1)
        elif act == "fact": res = math.factorial(int(op1))
        elif act == "cos": res = math.cos(op1)
        elif act == "sin": res = math.sin(op1)
        elif act == "log": res = math.log(op1)
        elif act == "bin": res = bin(int(op1))
        elif act == "hex": res = hex(int(op1))
        elif act == "reverse": res = str(int(op1))[::-1]
        elif act == "dice": res = random.randint(1, 6)
        elif act == "coin": res = random.choice(["Орёл", "Решка"])
        elif act == "avg": res = sum(history) / len(history)

        if isinstance(res, (int, float)):
            ans = res
            history.append(res)
        print(tabulate([[op1 if act not in zero else "-", act, op2 if act in binary else "-", res]], headers=["op1", "act", "op2", "Ответ"], tablefmt="grid"))
    except (ValueError, ZeroDivisionError) as e:
        print("Ошибка:", e)
