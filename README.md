import json
from pathlib import Path

FILE = Path("recipes.json")

def load_recipes():
    if FILE.exists():
        try:
            return json.loads(FILE.read_text(encoding="utf-8"))
        except json.JSONDecodeError:
            print("Warning: Recipe file is invalid.")
    return []

def save_recipes(recipes):
    FILE.write_text(
        json.dumps(recipes, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )

def add_recipe(recipes):
    name = input("Recipe name: ").strip()

    if not name:
        print("Recipe name cannot be empty.")
        return

    ingredients = input(
        "Ingredients (separate with commas): "
    ).strip()

    instructions = input("Cooking instructions: ").strip()

    recipes.append({
        "name": name,
        "ingredients": [
            item.strip()
            for item in ingredients.split(",")
            if item.strip()
        ],
        "instructions": instructions
    })

    save_recipes(recipes)
    print("Recipe added successfully!")

def show_recipes(recipes):
    if not recipes:
        print("No recipes found.")
        return

    print("\n=== MY COOKBOOK ===")

    for index, recipe in enumerate(recipes, 1):
        print(f"{index}. {recipe['name']}")

def search_recipe(recipes):
    keyword = input("Search recipe: ").strip().lower()

    results = [
        recipe for recipe in recipes
        if keyword in recipe["name"].lower()
    ]

    if not results:
        print("No matching recipes found.")
        return

    for recipe in results:
        print(f"\nRecipe: {recipe['name']}")
        print("Ingredients:")

        for ingredient in recipe["ingredients"]:
            print(f"- {ingredient}")

        print("Instructions:")
        print(recipe["instructions"])

def view_recipe(recipes):
    show_recipes(recipes)

    if not recipes:
        return

    try:
        number = int(input("Recipe number: "))

        if 1 <= number <= len(recipes):
            recipe = recipes[number - 1]

            print(f"\n=== {recipe['name']} ===")
            print("Ingredients:")

            for ingredient in recipe["ingredients"]:
                print(f"- {ingredient}")

            print("\nInstructions:")
            print(recipe["instructions"])
        else:
            print("Invalid recipe number.")

    except ValueError:
        print("Please enter a valid number.")

def delete_recipe(recipes):
    show_recipes(recipes)

    if not recipes:
        return

    try:
        number = int(input("Recipe number to delete: "))

        if 1 <= number <= len(recipes):
            removed = recipes.pop(number - 1)
            save_recipes(recipes)
            print(f"{removed['name']} deleted successfully!")
        else:
            print("Invalid recipe number.")

    except ValueError:
        print("Please enter a valid number.")

def main():
    recipes = load_recipes()

    while True:
        print("\n=== PYTHON RECIPE MANAGER ===")
        print("1. Add recipe")
        print("2. Show all recipes")
        print("3. Search recipe")
        print("4. View recipe details")
        print("5. Delete recipe")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_recipe(recipes)
        elif choice == "2":
            show_recipes(recipes)
        elif choice == "3":
            search_recipe(recipes)
        elif choice == "4":
            view_recipe(recipes)
        elif choice == "5":
            delete_recipe(recipes)
        elif choice == "6":
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Try again.")

if __name__ == "__main__":
    main()
