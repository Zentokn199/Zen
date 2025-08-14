# tradingview_telegram_bot.py
import requests
from flask import Flask, request
from datetime import datetime

app = Flask(__name__)

# بيانات البوت
TELEGRAM_TOKEN = "8418350008:AAGC58_WplNj0kGxDMs0quGXuKhuK1tnOho"
CHAT_ID = "644623274"

@app.route('/webhook', methods=['POST'])
def webhook():
    data = request.json

    # قراءة البيانات القادمة من TradingView
    signal = data.get("signal", "")
    pair = data.get("pair", "")
    price = data.get("price", "")
    timeframe = data.get("timeframe", "")
    time_str = datetime.now().strftime("%d-%m-%Y %H:%M")

    # اختيار الرمز حسب الإشارة
    if "كول" in signal:
        icon = "🚀"
    elif "بوت" in signal:
        icon = "📉"
    else:
        icon = "ℹ️"

    # تنسيق الرسالة
    message = f"""{icon} {signal}
الزوج: {pair}
السعر: {price}
الفريم: {timeframe}
الوقت: {time_str}"""

    # إرسال الرسالة إلى تيليجرام
    url = f"https://api.telegram.org/bot{TELEGRAM_TOKEN}/sendMessage"
    requests.post(url, json={"chat_id": CHAT_ID, "text": message})

    return "ok"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
