# python-game[main.py](https://github.com/user-attachments/files/25561527/main.py)
import random

def game():
target = random.randint(1, 100)
attempts = 0
print("--- 歡迎來到猜數字遊戲！ ---")
print("我已經想好了一個 1 到 100 之間的數字。")

while True:
try:
guess = int(input("請輸入你猜的數字: "))
attempts += 1

if guess < target:
print("太小了！再試一次。")
elif guess > target:
print("太大了！再試一次。")
else:
print(f"恭喜你！你花了 {attempts} 次猜中了數字 {target}！")
break
except ValueError:
print("請輸入有效的數字喔！")

if __name__ == "__main__":
game()
