import network
import time
from machine import Pin
import dht
import ujson
import urequests

# Konfigurasi WiFi
SSID = "Wokwi-GUEST"
PASSWORD = ""

THINGSPEAK_WRITE_API_KEY = "PASTE_YOUR_WRITE_API_KEY_HERE"  # <-- GANTI INI!
THINGSPEAK_CHANNEL_ID = "YOUR_CHANNEL_ID"  # Optional, untuk info saja

# URL ThingSpeak
THINGSPEAK_URL = "https://api.thingspeak.com/update"

# Setup Hardware
led = Pin(2, Pin.OUT)
sensor = dht.DHT22(Pin(15))

# Status LED - PERBAIKAN: LED langsung ON saat program start
led_status = True
led.on()  # Nyalakan LED di awal

def connect_wifi():
    """Koneksi ke WiFi"""
    print("="*60)
    print("🌐 MENGHUBUNGKAN KE WIFI")
    print("="*60)
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect(SSID, PASSWORD)
    
    timeout = 10
    while not wlan.isconnected() and timeout > 0:
        print("⏳ Menunggu koneksi", "." * (11 - timeout))
        time.sleep(1)
        timeout -= 1
    
    if wlan.isconnected():
        print("✅ WiFi Terhubung!")
        print(f"📍 IP Address: {wlan.ifconfig()[0]}")
        print("="*60)
        return True
    else:
        print("❌ Gagal terhubung ke WiFi")
        print("="*60)
        return False

def read_sensor():
    """Membaca data dari sensor DHT22"""
    try:
        sensor.measure()
        temp = sensor.temperature()
        humid = sensor.humidity()
        return temp, humid
    except Exception as e:
        print(f"❌ Error membaca sensor: {e}")
        return None, None

def send_to_thingspeak(temp, humid):
    """
    Kirim data ke ThingSpeak Cloud
    
    ThingSpeak API Format:
    https://api.thingspeak.com/update?api_key=YOUR_API_KEY&field1=VALUE1&field2=VALUE2
    
    Returns:
        int: Entry ID jika berhasil (> 0)
        int: 0 jika gagal
    """
    try:
        # Validasi API Key
        if THINGSPEAK_WRITE_API_KEY == "PASTE_YOUR_WRITE_API_KEY_HERE":
            print("⚠️  WARNING: API Key belum diganti!")
            print("📝 Silakan update THINGSPEAK_WRITE_API_KEY di kode")
            return False
        
        # Build URL dengan parameters
        url = f"{THINGSPEAK_URL}?api_key={THINGSPEAK_WRITE_API_KEY}"
        url += f"&field1={temp}"      # Field 1: Temperature
        url += f"&field2={humid}"     # Field 2: Humidity
        url += f"&field3={1 if led_status else 0}"  # Field 3: LED Status (optional)
        
        print(f"📤 Mengirim ke ThingSpeak...")
        
        # Send GET request
        response = urequests.get(url)
        entry_id = response.text.strip()
        status_code = response.status_code
        response.close()
        
        # Check response
        if status_code == 200 and entry_id != "0":
            print(f"✅ Data berhasil dikirim!")
            print(f"   Entry ID: {entry_id}")
            print(f"   Status Code: {status_code}")
            return True
        else:
            print(f"❌ Gagal mengirim data")
            print(f"   Response: {entry_id}")
            print(f"   Status Code: {status_code}")
            return False
            
    except Exception as e:
        print(f"❌ Error koneksi ke ThingSpeak: {e}")
        return False

def toggle_led():
    """Toggle LED untuk demo"""
    global led_status
    led_status = not led_status
    if led_status:
        led.on()
        print("💡 LED: ON 🟢")
    else:
        led.off()
        print("💡 LED: OFF 🔴")

def main():
    """Program utama"""
    print("\n")
    print("╔" + "═"*58 + "╗")
    print("║" + " "*15 + "ESP32 IoT SYSTEM" + " "*27 + "║")
    print("║" + " "*12 + "ThingSpeak Integration" + " "*23 + "║")
    print("╚" + "═"*58 + "╝")
    print()
    
    # PERBAIKAN: Tampilkan status LED awal
    print("💡 LED Status Awal: ON 🟢")
    print()
    
    # Koneksi WiFi
    if not connect_wifi():
        print("⚠️  Program dihentikan - WiFi tidak terhubung")
        return
    
    print()
    print("╔" + "═"*58 + "╗")
    print("║  ✅ SISTEM SIAP BERJALAN" + " "*31 + "║")
    print("╠" + "═"*58 + "╣")
    print("║  📊 Monitoring    : Suhu & Kelembaban (DHT22)" + " "*9 + "║")
    print("║  💡 Kontrol       : LED Pin 2" + " "*28 + "║")
    print("║  ⏱️  Interval      : 20 detik (ThingSpeak limit)" + " "*7 + "║")
    print("║  🌐 Cloud Platform: ThingSpeak" + " "*27 + "║")
    print("║  🔗 Dashboard     : https://thingspeak.com/channels" + " "*4 + "║")
    print("╚" + "═"*58 + "╝")
    print()
    
    # Info Channel
    if THINGSPEAK_CHANNEL_ID != "YOUR_CHANNEL_ID":
        print(f"📺 Channel ID: {THINGSPEAK_CHANNEL_ID}")
        print(f"🔗 View Dashboard: https://thingspeak.com/channels/{THINGSPEAK_CHANNEL_ID}")
        print()
    
    counter = 0
    led_toggle_interval = 2  # Toggle LED setiap 2 kali pengiriman
    
    try:
        while True:
            print("\n" + "─"*60)
            
            # Baca sensor
            temp, humid = read_sensor()
            
            if temp is not None and humid is not None:
                counter += 1
                
                print(f"📡 PENGIRIMAN DATA #{counter}")
                print("─"*60)
                print(f"🌡️  Suhu        : {temp:.1f}°C")
                print(f"💧 Kelembaban  : {humid:.1f}%")
                print(f"💡 LED Status  : {'ON 🟢' if led_status else 'OFF 🔴'}")
                print("─"*60)
                
                # Kirim ke ThingSpeak
                success = send_to_thingspeak(temp, humid)
                
                if success:
                    # Toggle LED setiap beberapa kali
                    if counter % led_toggle_interval == 0:
                        print()
                        toggle_led()
                
                print("─"*60)
                print("⏳ Menunggu 20 detik untuk pengiriman berikutnya...")
                print("   (ThingSpeak free: minimum 15 detik interval)")
            else:
                print("⚠️  Gagal membaca sensor, coba lagi...")
            
            # ThingSpeak free tier: minimum 15 detik
            # Gunakan 20 detik untuk keamanan
            time.sleep(20)
            
    except KeyboardInterrupt:
        print("\n\n")
        print("="*60)
        print("⚠️  PROGRAM DIHENTIKAN OLEH USER")
        print("="*60)
        led.off()
        print("💡 LED dimatikan")
        print("👋 Terima kasih! Sampai jumpa!")
        print("="*60)

# Jalankan program
if __name__ == "__main__":
    main()
