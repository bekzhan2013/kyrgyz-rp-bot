import telebot
import sqlite3
import random
import time

TOKEN = "9274366254:AAFquZGMshWbqm2w1DFt4Qfv81UbnhfvJFM"
bot = telebot.TeleBot(TOKEN)

conn = sqlite3.connect('users.db', check_same_thread=False)
cur = conn.cursor()
cur.execute('CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, username TEXT, balance INTEGER DEFAULT 0, last_bonus INTEGER DEFAULT 0)')
conn.commit()

def get_user(user):
    cur.execute('SELECT * FROM users WHERE id=?', (user.id,))
    u = cur.fetchone()
    if not u:
        cur.execute('INSERT INTO users (id, username, balance) VALUES (?, ?, 1000)', (user.id, user.username or user.first_name))
        conn.commit()
        cur.execute('SELECT * FROM users WHERE id=?', (user.id,))
        u = cur.fetchone()
    return u

@bot.message_handler(commands=['start', 'balance'])
def balance(message):
    u = get_user(message.from_user)
    bot.reply_to(message, f"💰 {message.from_user.first_name}\nБаланс: {u[2]} сом")

@bot.message_handler(commands=['bonus'])
def bonus(message):
    u = get_user(message.from_user)
    now = int(time.time())
    if now - u[3] < 3600:
        bot.reply_to(message, "⏳ Бонус 1 саатта 1 жолу!")
        return
    amount = random.randint(100, 500)
    cur.execute('UPDATE users SET balance=balance+?, last_bonus=? WHERE id=?', (amount, now, u[0]))
    conn.commit()
    bot.reply_to(message, f"🎁 Бонус: +{amount} сом!")

@bot.message_handler(commands=['top'])
def top(message):
    cur.execute('SELECT username, balance FROM users ORDER BY balance DESC LIMIT 10')
    rows = cur.fetchall()
    text = "🏆 ТОП-10:\n"
    for i, r in enumerate(rows, 1):
        text += f"{i}. @{r[0]} - {r[1]} сом\n"
    bot.reply_to(message, text)

print("Бот иштеп жатат...")
bot.infinity_polling()
