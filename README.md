import datetime
import json
import os

# Predefined plant care database
PLANT_DATABASE = {
    "Snake Plant": {"water_days": 14, "sunlight": "Indirect sunlight", "soil": "Well-draining soil"},
    "Spider Plant": {"water_days": 7, "sunlight": "Bright, indirect light", "soil": "Moist, well-drained soil"},
    "Aloe Vera": {"water_days": 21, "sunlight": "Direct sunlight", "soil": "Sandy, well-draining soil"},
    "Peace Lily": {"water_days": 5, "sunlight": "Low to medium light", "soil": "Moist soil"},
}

DATA_FILE = "plant_data.json"

# Load saved user plant data
def load_data():
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, "r") as file:
            return json.load(file)
    return {}

# Save user plant data
def save_data(data):
    with open(DATA_FILE, "w") as file:
        json.dump(data, file)

# Show plant care tips
def show_plant_tips(plant_name):
    care = PLANT_DATABASE[plant_name]
    print(f"\n🌿 {plant_name} Care Tips:")
    print(f"Water every {care['water_days']} days")
    print(f"Sunlight: {care['sunlight']}")
    print(f"Soil: {care['soil']}\n")

# Add a plant to user’s list
def add_plant(user_data):
    print("\nAvailable plants:")
    for i, plant in enumerate(PLANT_DATABASE.keys()):
        print(f"{i+1}. {plant}")
    choice = int(input("Choose a plant by number: ")) - 1
    plant_name = list(PLANT_DATABASE.keys())[choice]
    today = datetime.date.today().isoformat()
    user_data[plant_name] = {"last_watered": today}
    save_data(user_data)
    print(f"\n✅ {plant_name} added to your plant list!\n")
    show_plant_tips(plant_name)

# Show watering reminders
def check_watering_schedule(user_data):
    print("\n🕒 Watering Schedule Check:")
    today = datetime.date.today()
    for plant, info in user_data.items():
        last_watered = datetime.date.fromisoformat(info["last_watered"])
        days_since = (today - last_watered).days
        water_every = PLANT_DATABASE[plant]["water_days"]
        if days_since >= water_every:
            print(f"💧 {plant} needs watering! (Last watered {days_since} days ago)")
        else:
            print(f"🌱 {plant} is fine (Water in {water_every - days_since} days)")
    print()

# Update watering date
def mark_watered(user_data):
    plant = input("Enter the plant name you watered: ")
    if plant in user_data:
        user_data[plant]["last_watered"] = datetime.date.today().isoformat()
        save_data(user_data)
        print(f"✅ Marked {plant} as watered today.\n")
    else:
        print("❌ Plant not found in your list.\n")

# Main menu
def main():
    print("🌿 Ultimate Plant Care Assistant 🌿")
    user_data = load_data()
    while True:
        print("Menu:")
        print("1. Add a plant")
        print("2. Show care tips")
        print("3. Check watering schedule")
        print("4. Mark plant as watered")
        print("5. Exit")

        choice = input("Choose an option: ")
        if choice == "1":
            add_plant(user_data)
        elif choice == "2":
            name = input("Enter plant name: ")
            if name in PLANT_DATABASE:
                show_plant_tips(name)
            else:
                print("❌ Plant not found.\n")
        elif choice == "3":
            check_watering_schedule(user_data)
        elif choice == "4":
            mark_watered(user_data)
        elif choice == "5":
            print("Goodbye! 🌼")
            break
        else:
            print("Invalid option. Try again.\n")

if __name__ == "__main__":
    main()
