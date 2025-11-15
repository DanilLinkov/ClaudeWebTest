# Personal Health & Wellness Vault

Welcome to your Obsidian vault for tracking cooking, fitness, running, and personal ideas!

## 📁 Vault Structure

```
/
├── 🍳 Cooking/
│   ├── Recipes/              # Organized by meal type
│   │   ├── Breakfast/
│   │   ├── Lunch/
│   │   ├── Dinner/
│   │   ├── Snacks/
│   │   └── Desserts/
│   ├── Meal Plans/           # Weekly meal planning
│   ├── Shopping Lists/       # Grocery lists
│   └── Ingredients Database/ # Ingredient info & nutrition
│
├── 💪 Fitness/
│   ├── Strength Training/    # Weightlifting & resistance workouts
│   ├── Stretches/            # Flexibility & mobility routines
│   ├── Running/
│   │   ├── Training Plans/   # Training programs
│   │   ├── Run Logs/         # Individual run records
│   │   └── Routes/           # Favorite running routes
│   └── Progress Tracking/    # Photos, measurements, PRs
│
├── 💭 Ideas & Thoughts/
│   ├── Daily Notes/          # Daily journal entries
│   └── Random Ideas/         # Quick captures & brainstorms
│
├── 📊 Tracking/
│   ├── Calorie Logs/         # Daily calorie tracking
│   ├── Workout Logs/         # Consolidated workout history
│   └── Progress Photos/      # Visual progress tracking
│
├── Templates/                # Note templates
├── Attachments/              # Images, PDFs, files
└── Archive/                  # Completed/old notes
```

## 🚀 Getting Started

### First Time Setup
1. Open this folder in Obsidian
2. Familiarize yourself with the folder structure
3. Review the templates in the `Templates/` folder
4. Create your first daily note using the Daily Note template
5. Add your first recipe, workout, or run!

### Using Templates

All templates are located in the `Templates/` folder:

- **Recipe Template** - Track recipes with calorie breakdowns and shopping lists
- **Workout Template** - Log strength training, stretches, and exercises
- **Running Log Template** - Record runs with pace, distance, and conditions
- **Daily Note Template** - Daily journal with meals and activities
- **Idea Capture Template** - Quick capture for random thoughts
- **Shopping List Template** - Organized grocery shopping lists

To use a template:
1. Create a new note in the appropriate folder
2. Copy content from the template
3. Fill in your information

### Recommended Workflow

#### Daily Routine
1. Create a daily note from the template
2. Log meals and link to recipes
3. Record workouts/runs
4. Capture ideas and thoughts
5. Review and plan for tomorrow

#### Weekly Routine
1. Review weekly calorie and workout logs
2. Plan next week's meals
3. Create shopping list from meal plan
4. Review progress toward goals

## 🏷️ Tagging System

Use tags to organize and find notes quickly:

### Recipe Tags
- `#recipe` - All recipes
- `#breakfast #lunch #dinner #snack #dessert` - Meal type
- `#quick` - Quick recipes (<30 min)
- `#high-protein #low-carb #vegetarian` - Dietary attributes
- `#meal-prep` - Good for meal prepping

### Fitness Tags
- `#workout #strength #cardio #stretching` - Workout type
- `#running` - Running logs
- `#upper-body #lower-body #full-body` - Body focus
- `#home #gym #outdoor` - Location

### General Tags
- `#daily` - Daily notes
- `#idea` - Random ideas
- `#shopping` - Shopping lists
- `#progress` - Progress tracking

## 📊 Recommended Plugins

To enhance your vault, consider installing these Obsidian community plugins:

### Essential
- **Templater** - Advanced template functionality with auto-dates
- **Calendar** - Visual calendar for daily notes
- **Dataview** - Query and display data from your notes

### Optional but Useful
- **Tracker** - Track metrics over time (weight, calories, miles)
- **Charts** - Visualize your progress
- **Excalidraw** - Draw workout diagrams
- **Tasks** - Advanced task management
- **QuickAdd** - Quick note creation with templates

## 💡 Tips & Best Practices

### For Recipes
- Always fill in nutrition info for calorie tracking
- Use checkboxes in ingredients for shopping lists
- Link related recipes (variations, meal combos)
- Tag by prep time and difficulty

### For Workouts
- Be specific with sets, reps, and weights
- Track how you felt and energy levels
- Note any PRs or improvements
- Link to related training plans

### For Running
- Log every run consistently
- Track weather and conditions
- Monitor pace trends over time
- Link runs to training plans

### For Daily Notes
- Keep it simple and quick
- Link to detailed notes (recipes, workouts)
- Use it as a hub for the day
- Review periodically for insights

## 🔗 Useful Dataview Queries

Add these to a "Dashboard" note to track your progress:

### Recent Runs
\`\`\`dataview
TABLE distance, duration, pace
FROM "💪 Fitness/Running/Run Logs"
SORT created DESC
LIMIT 10
\`\`\`

### High Protein Recipes
\`\`\`dataview
LIST
FROM "🍳 Cooking/Recipes"
WHERE contains(tags, "#high-protein")
\`\`\`

### This Week's Workouts
\`\`\`dataview
TABLE duration, type
FROM "💪 Fitness"
WHERE type = "workout" AND created >= date(today) - dur(7 days)
SORT created DESC
\`\`\`

## 🎯 Future Enhancements

Ideas to expand your vault:
- Create a Dashboard note with key metrics
- Build a recipe index by category
- Track progress photos monthly
- Create training plan progressions
- Build meal prep guides
- Track supplement intake
- Monitor sleep quality
- Set and track fitness goals

## 📝 Notes

- The `.obsidian/` folder contains your Obsidian settings and is tracked in git
- The `workspace.json` file is ignored as it's personal to each device
- Use the Archive folder for completed goals or old recipes

---

Happy tracking! 🎉
