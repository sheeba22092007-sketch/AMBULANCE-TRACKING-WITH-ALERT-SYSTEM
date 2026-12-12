# AMBULANCE TRACKING WITH ALERT SYSTEM

A Smart Ambulance Tracking System. When an ambulance comes within 1 km, it gives an Alert + Siren to the Traffic Signal.

## Features
- Live Ambulance Tracking with Map
- Distance Calculation
- 1 km Alert - Signal turns RED + ALERT + Siren Sound
- Add Ambulance / Add Signal
- Live Distance Update Every Second

## Technologies Used
- Frontend: HTML, CSS, JavaScript, Leaflet Map
- Backend: Python Flask
- Database: MongoDB

## How to Run
1. Install packages:
pip install flask pymongo
2. Run the project:
python app.py
3. Open in Browser:
http://127.0.0.1:5000
4.Click on the Map once - Sound will be Enabled
## Testing
- Distance 1.01 km - No Sound
- Distance 1.00 km - Siren + ALERT!

## AI Development Experience - Code0 Usage
I used Code0 VS Code Extension:

1. API Creation - I used Code0 to generate Flask API structure. I verified status code and response.
2. Component Development - I used Code0 to generate Dashboard and Map component. I added 1 km logic myself.
3. Debugging - I used Code0 to debug Sound issue. I found and fixed the soundOn line.
4. Refactoring - I used Code0 to clean Siren code. I changed Beep to Siren.
5. Documentation - I used Code0 to create README structure and edited it for my project.

## Known Limitations
- Needs internet for Map
- Needs one Click in Browser for Sound (Browser Policy)

## Author
Evangeline Sheeba M
