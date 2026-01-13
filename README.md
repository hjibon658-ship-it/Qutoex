# Qutoex
Signal
# এটি একটি ডেমো লজিক, যা RSI ইন্ডিকেটর ব্যবহার করে সিগন্যাল তৈরি করে
import time
import random # আসল কাজে এখানে রিয়েল মার্কেট ডেটা আসবে

def get_market_rsi():
    # বাস্তবে এখানে Quotex বা MT4 থেকে লাইভ ডেটা আসবে
    # আমরা উদাহরণের জন্য একটি র‍্যান্ডম RSI ভ্যালু নিচ্ছি
    return random.randint(20, 80)

def generate_signal():
    rsi = get_market_rsi()
    print(f"বর্তমান মার্কেট RSI: {rsi}")

    # সিগন্যাল লজিক
    if rsi >= 70:
        return "🔴 SIGNAL: DOWN (Sell) - মার্কেট এখন Overbought"
    elif rsi <= 30:
        return "🟢 SIGNAL: UP (Buy) - মার্কেট এখন Oversold"
    else:
        return "⚪ SIGNAL: অপেক্ষা করুন (No Signal)"

# একটি লুপ চালিয়ে সিগন্যাল চেক করা
print("Falcon AI সিগন্যাল বট শুরু হচ্ছে...")
for i in range(5):
    signal = generate_signal()
    print(signal)
    print("-" * 30)
    time.sleep(2) # ২ সেকেন্ড পর পর চেক করবে
