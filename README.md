# React Native HealthKit Skill

A Claude Code skill that helps developers use `@kingstinct/react-native-healthkit` to access Apple HealthKit APIs in React Native apps.

## 📋 What This Skill Does

This skill provides expert guidance for:

- **Authorization** - Requesting HealthKit permissions properly (critical to avoid crashes)
- **Querying Data** - Finding the right API for specific health data types
- **Saving Data** - Storing workouts, steps, heart rate, and more
- **Subscriptions** - Real-time updates when health data changes
- **Development Workflow** - Following the monorepo workflow (codegen, typecheck, build)
- **Debugging** - Troubleshooting common HealthKit issues

## 🎯 When to Use

Use this skill when working with:
- HealthKit data types (QuantityTypeIdentifier, CategoryTypeIdentifier, WorkoutActivityType)
- Authorization and permissions
- Querying/saving samples (steps, heart rate, workouts, sleep, etc.)
- Subscribing to HealthKit changes
- The `bun codegen` workflow after modifying specs
- Finding the right API for a specific health data type

## 📦 Installation

### Claude Code (Recommended)

1. Download `react-native-healthkit.skill`
2. Place it in your Claude skills directory:
   - **macOS**: `~/.claude/skills/`
   - **Linux**: `~/.claude/skills/`
   - **Windows**: `%USERPROFILE%\.claude\skills\`
3. Restart Claude Code

### Manual Installation

```bash
# Create skills directory if it doesn't exist
mkdir -p ~/.claude/skills

# Copy the skill file
cp react-native-healthkit.skill ~/.claude/skills/

# Verify installation
ls ~/.claude/skills/react-native-healthkit.skill
```

## 🚀 Usage Examples

### Requesting Authorization

```
How do I request HealthKit authorization for step count?
```

### Querying Health Data

```
I need to query the user's heart rate data from the last 7 days
```

### Saving Workouts

```
How do I save a 5km run workout to HealthKit?
```

### Development Workflow

```
I modified the .nitro.ts spec files but TypeScript is complaining
```

## 📚 What's Included

The skill contains comprehensive reference documentation:

- **Quantity Types** - 100+ identifiers for numeric health data (steps, heart rate, etc.)
- **Category Types** - 63 identifiers for discrete states (sleep, symptoms, etc.)
- **Workout Types** - 75+ activity types (running, swimming, cycling, etc.)
- **Development Workflow** - Monorepo structure and build commands

## 🏗️ Skill Structure

```
react-native-healthkit-skill/
├── SKILL.md              # Main skill documentation
└── references/           # Detailed reference docs
    ├── category-types.md
    ├── development-workflow.md
    ├── quantity-types.md
    └── workout-types.md
```

## 📖 Reference Documentation

The skill includes detailed references for:

| Topic | File | Description |
|-------|------|-------------|
| **Quantity Types** | `references/quantity-types.md` | All 100+ quantity type identifiers, units, and statistics options |
| **Category Types** | `references/category-types.md` | Sleep analysis values, symptom codes, and more |
| **Workout Types** | `references/workout-types.md` | 75+ workout activity types with examples |
| **Development Workflow** | `references/development-workflow.md` | Monorepo structure, commands, and build verification |

## 🔗 Related Resources

- **[@kingstinct/react-native-healthkit](https://github.com/kingstinct/react-native-healthkit)** - The main library
- **[Apple HealthKit Documentation](https://developer.apple.com/documentation/healthkit)** - Official Apple docs

## ⚠️ Important Notes

- This skill is designed for **iOS development only** (HealthKit is iOS-specific)
- Always request authorization before querying/saving data to avoid crashes
- After modifying `.nitro.ts` spec files, run `bun codegen` to regenerate types

## 📝 License

This skill is provided as-is for use with Claude Code and the @kingstinct/react-native-healthkit library.

## 🤝 Contributing

To improve this skill:

1. Edit the SKILL.md or reference files
2. Repackage: `tar -czf react-native-healthkit.skill -C <skill-dir> react-native-healthkit`
3. Test with your use cases

---

**Version**: 1.0.0
**Last Updated**: 2025-03-06
**Compatible with**: Claude Code, @kingstinct/react-native-healthkit v9.0.0+
