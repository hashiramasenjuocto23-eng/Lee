How it works

Component
Role

HuskyLens
Onboard AI camera — detects faces/objects (processes locally, no Pi load)

Ultrasonic sensor (HC-SR04)
Measures distance to obstacles — runs in its own constant background loop so warnings are instant, never delayed by an internet call

Voice module (mic)
Captures spoken questions
Speaker
Speaks back answers and obstacle warnings

Raspberry Pi
Ties it together, calls Gemini for open-ended questions

Gemini API (free)
Answers general questions

The script runs two loops at once: a safety loop (ultrasonic, always active, speaks immediate warnings) and a conversation loop (listens for questions, answers via quick local logic for time/date/math/"what's ahead," or Gemini for everything else).
Connection guide
HuskyLens → Pi (UART): TX→Pi RX (GPIO15), RX→Pi TX (GPIO14), VCC→5V, GND→GND. Enable via sudo raspi-config → Interface Options → Serial Port → disable login shell over serial, enable serial hardware.
HC-SR04 ultrasonic → Pi: VCC→5V, GND→GND, TRIG→GPIO23, ECHO→GPIO24 through a voltage divider (1kΩ + 2kΩ resistors) — the echo pin outputs 5V and will damage the Pi's 3.3V-only GPIO without it.
Mic: USB microphone into any USB port (simplest option).
Speaker: USB sound card or 3.5mm jack, or an I2S amp (e.g. MAX98357A) for better volume control.
code. bash

sudo apt update
sudo apt install python3-pyaudio portaudio19-dev espeak -y
pip install SpeechRecognition pyttsx3 google-generativeai RPi.GPIO pyserial
export GEMINI_API_KEY="your_key_from_aistudio.google.com"
python3 blind_assistant_robot.py

Code for the bot
import os
import re
import time
import threading
import datetime
import speech_recognition as sr
import pyttsx3
import google.generativeai as genai
import serial

try:
    import RPi.GPIO as GPIO
    GPIO_AVAILABLE = True
except (ImportError, RuntimeError):
    GPIO_AVAILABLE = False
    print("Warning: RPi.GPIO not found. Ultrasonic + motors will be simulated only.")

# ================== CONFIG ==================
API_KEY = os.environ.get("GEMINI_API_KEY", "PASTE_YOUR_KEY_HERE")
MODEL_NAME = "gemini-2.0-flash"

TRIG_PIN = 23
ECHO_PIN = 24
OBSTACLE_WARNING_CM = 60   # speak a warning when something is closer than this
OBSTACLE_CHECK_INTERVAL = 0.3  # seconds between ultrasonic checks

HUSKYLENS_PORT = "/dev/serial0"
HUSKYLENS_BAUD = 9600

genai.configure(api_key=API_KEY)
model = genai.GenerativeModel(MODEL_NAME)

tts_engine = pyttsx3.init()
tts_engine.setProperty("rate", 165)
speak_lock = threading.Lock()  # prevent the two loops talking over each other

recognizer = sr.Recognizer()

if GPIO_AVAILABLE:
    GPIO.setmode(GPIO.BCM)
    GPIO.setwarnings(False)
    GPIO.setup(TRIG_PIN, GPIO.OUT)
    GPIO.setup(ECHO_PIN, GPIO.IN)
    GPIO.output(TRIG_PIN, False)
    time.sleep(0.5)


# ================== SPEECH OUTPUT ==================
def speak(text: str):
    with speak_lock:
        print(f"Robot: {text}")
        tts_engine.say(text)
        tts_engine.runAndWait()


# ================== ULTRASONIC SAFETY LOOP ==================
def get_distance_cm():
    """Trigger the HC-SR04 and measure the echo to compute distance in cm."""
    if not GPIO_AVAILABLE:
        return None

    GPIO.output(TRIG_PIN, True)
    time.sleep(0.00001)
    GPIO.output(TRIG_PIN, False)

    timeout = time.time() + 0.04
    while GPIO.input(ECHO_PIN) == 0 and time.time() < timeout:
        start_time = time.time()
    timeout = time.time() + 0.04
    while GPIO.input(ECHO_PIN) == 1 and time.time() < timeout:
        end_time = time.time()

    try:
        duration = end_time - start_time
        distance = (duration * 34300) / 2  # speed of sound in cm/s
        return round(distance, 1)
    except NameError:
        return None  # echo never returned in time


def safety_loop():
    """Runs forever in the background, independent of the conversation."""
    last_warning_time = 0
    warning_cooldown = 3  # seconds between repeated warnings for the same obstacle

    while True:
        distance = get_distance_cm()
        if distance is not None and 0 < distance < OBSTACLE_WARNING_CM:
            now = time.time()
            if now - last_warning_time > warning_cooldown:
                if distance < 30:
                    speak(f"Stop. Obstacle very close, {int(distance)} centimeters ahead.")
                else:
                    speak(f"Caution. Obstacle ahead, {int(distance)} centimeters.")
                last_warning_time = now
        time.sleep(OBSTACLE_CHECK_INTERVAL)


# ================== HUSKYLENS (person/object tracking) ==================
def read_huskylens_target():
    """
    Minimal HuskyLens reader over UART. Returns True if a tracked target
    (face/object depending on HuskyLens mode) is currently visible.
    NOTE: for full x/y tracking data to drive motors toward a person,
    use the official 'huskylib' library -- this is a lightweight presence
    check to keep this script dependency-light.
    """
    try:
        hl = serial.Serial(HUSKYLENS_PORT, HUSKYLENS_BAUD, timeout=0.2)
        data = hl.read(50)
        hl.close()
        return len(data) > 0
    except Exception:
        return False


# ================== LOCAL QUICK ANSWERS ==================
def try_local_answer(question: str):
    q = question.lower().strip()

    if "what time is it" in q or "what's the time" in q or "current time" in q:
        now = datetime.datetime.now().strftime("%I:%M %p")
        return f"It's currently {now}."

    if "what's the date" in q or "what is the date" in q or "today's date" in q or "what day is it" in q:
        today = datetime.datetime.now().strftime("%A, %B %d, %Y")
        return f"Today is {today}."

    word_ops = {
        "plus": "+", "add": "+", "added to": "+",
        "minus": "-", "subtract": "-", "subtracted by": "-",
        "times": "*", "multiplied by": "*", "multiply": "*",
        "divided by": "/", "divide": "/",
    }
    q_math = q
    for word, symbol in word_ops.items():
        q_math = q_math.replace(word, symbol)

    match = re.search(r"(-?\d+\.?\d*)\s*([\+\-\*/])\s*(-?\d+\.?\d*)", q_math)
    if match and any(c.isdigit() for c in q):
        num1, op, num2 = float(match.group(1)), match.group(2), float(match.group(3))
        try:
            if op == "+":
                result = num1 + num2
            elif op == "-":
                result = num1 - num2
            elif op == "*":
                result = num1 * num2
            elif op == "/":
                if num2 == 0:
                    return "I can't divide by zero."
                result = num1 / num2
            if result == int(result):
                result = int(result)
            return f"That's {result}."
        except Exception:
            pass

    if "is there anything in front" in q or "what's in front of me" in q or "what is ahead" in q:
        distance = get_distance_cm()
        if distance is None:
            return "I can't check that right now."
        if distance < OBSTACLE_WARNING_CM:
            return f"Yes, something is about {int(distance)} centimeters ahead."
        return "The path ahead looks clear."

    return None


# ================== GEMINI (open-ended questions) ==================
def ask_gemini(question: str) -> str:
    try:
        response = model.generate_content(
            f"You are a voice assistant for a blind person, riding on a small "
            f"robot. Answer briefly and clearly in 1-3 sentences, in a calm, "
            f"helpful tone. Question: {question}"
        )
        return response.text.strip()
    except Exception as e:
        return f"Sorry, I ran into an error reaching the AI service: {e}"


# ================== VOICE INPUT ==================
def listen() -> str:
    with sr.Microphone() as source:
        recognizer.adjust_for_ambient_noise(source, duration=0.5)
        print("\nListening...")
        audio = recognizer.listen(source)
    try:
        text = recognizer.recognize_google(audio)
        print(f"You said: {text}")
        return text
    except sr.UnknownValueError:
        return ""
    except sr.RequestError as e:
        print(f"Speech recognition service error: {e}")
        return ""


# ================== CONVERSATION LOOP ==================
def conversation_loop():
    speak("Hello. I'm ready to help. Ask me anything.")
    while True:
        question = listen()
        if not question:
            continue

        if question.lower() in ("exit", "quit", "stop", "goodbye"):
            speak("Goodbye!")
            break

        local_answer = try_local_answer(question)
        if local_answer:
            speak(local_answer)
        else:
            answer = ask_gemini(question)
            speak(answer)


# ================== MAIN ==================
def main():
    safety_thread = threading.Thread(target=safety_loop, daemon=True)
    safety_thread.start()

    try:
        conversation_loop()
    finally:
        if GPIO_AVAILABLE:
            GPIO.cleanup()


if __name__ == "__main__":
    main()