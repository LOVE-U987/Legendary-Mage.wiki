# 🎮 Legendary-Mage Command Datapack Extension WIKI

> **Version**: 1.0.7+  
> **Author**: Love_U  
> **Last Updated**: 2026-04-18

---

## 📖 Table of Contents

1. [Feature Overview](#-feature-overview)
2. [Command System](#-command-system)
3. [Quick Start](#-quick-start)
4. [Detailed Usage](#-detailed-usage)
5. [Datapack Export](#-datapack-export)
6. [Hot Reload Mechanism](#-hot-reload-mechanism)
7. [FAQ](#-faq)
8. [Technical Details](#-technical-details)

---

## 🎯 Feature Overview

The Legendary-Mage mod provides a powerful **in-game command system** that allows players to configure **element mark compatibility** for any spell school through simple commands without exiting the game.

### ✨ Core Features

| Feature | Description |
|---------|-------------|
| 🔥 **Real-time Configuration** | Configure directly in-game, no file editing needed |
| 🌐 **Bilingual Support** | Supports both Chinese and English commands |
| ⚡ **Hot Reload** | Changes take effect immediately, no restart required |
| 💾 **Datapack Export** | Export configurations as persistent datapacks |
| 🎨 **Visualization** | Scroll tooltips display element mark information |

---

## ⌨️ Command System

### 🇬🇧 English Commands

```
/legendarymage elementcompat [element list]
```

**Subcommands**:

- `/legendarymage elementcompat` - View current spell school info
- `/legendarymage elementcompat <element list>` - Set element marks
- `/legendarymage elementcompat info` - View detailed info
- `/legendarymage elementcompat clear` - Clear configuration
- `/legendarymage elementcompat auto` - Auto-detect elements
- `/legendarymage elementcompat export` - Export to datapack

### 🇨🇳 Chinese Commands

```
/传奇法师 元素兼容性 [元素列表]
```

**Subcommands**:

- `/传奇法师 元素兼容性` - View current spell school info
- `/传奇法师 元素兼容性 <element list>` - Set element marks
- `/传奇法师 元素兼容性 info` - View detailed info
- `/传奇法师 元素兼容性 clear` - Clear configuration
- `/传奇法师 元素兼容性 auto` - Auto-detect elements
- `/传奇法师 元素兼容性 导出` - Export to datapack

---

## 🚀 Quick Start

### Step 1: Hold a Scroll

Hold the spell scroll or spellbook you want to configure in your main hand.

### Step 2: Configure Elements

**Example 1**: Configure Blood and Eldritch elements for Spellblade school
```bash
/legendarymage elementcompat blood eldritch
```

**Example 2**: Configure Ice element for Ice school
```bash
/legendarymage elementcompat ice
```

**Example 3**: Configure multiple elements
```bash
/legendarymage elementcompat fire ice lightning
```

### Step 3: Take Effect Immediately!

The configuration takes **effect immediately**! Spells from this school will now apply the configured element marks.

---

## 📚 Detailed Usage

### 🎨 Supported Element Names

#### English Names (Recommended)

| Element | Available Names |
|---------|-----------------|
| 🔥 Fire | `fire` |
| ❄️ Ice | `ice` |
| ⚡ Lightning | `lightning` |
| ☠️ Poison | `poison` |
| 🩸 Blood | `blood` |
| ✨ Holy | `holy` |
| 🔮 Eldritch | `eldritch` |
| 🌑 Ender | `ender` |

#### Chinese Names

| Element | Available Names |
|---------|-----------------|
| 🔥 Fire | `火`, `火焰`, `炎` |
| ❄️ Ice | `冰`, `霜`, `雪` |
| ⚡ Lightning | `雷`, `电`, `闪电` |
| ☠️ Poison | `毒`, `毒素`, `自然` |
| 🩸 Blood | `血`, `血系`, `暗`, `暗影` |
| ✨ Holy | `圣`, `神圣`, `光`, `光明` |
| 🔮 Eldritch | `邪`, `邪术`, `咒`, `秘` |
| 🌑 Ender | `末影`, `末`, `虚空` |

### 📋 View Configuration

```bash
/legendarymage elementcompat
```

**Example Output**:
```
========== School Info ==========
School ID: irons_spellbooks:spellblade
Display Name: Spellblade
Configured Elements:
  - blood
  - eldritch
=================================
```

### 🧹 Clear Configuration

```bash
/legendarymage elementcompat clear
```

### 🤖 Auto Detection

The system automatically detects appropriate elements based on the school name:

```bash
/legendarymage elementcompat auto
```

**Detection Rules**:
- Name contains "fire"/"flame"/"Fire" → Fire element
- Name contains "ice"/"frost"/"Ice" → Ice element
- Name contains "lightning"/"thunder"/"Lightning" → Lightning element
- And so on...

---

## 📦 Datapack Export

### Why Export?

- **Persistent Storage**: Configurations persist after game restart
- **Share Configurations**: Share your setups with other players
- **Server Usage**: Easy deployment on servers

### Export Methods

#### Export Current School

Hold a scroll and execute:
```bash
/legendarymage elementcompat export
```

#### Export All Configurations

Execute with empty hand:
```bash
/legendarymage elementcompat export
```

### Export Location

```
config/legendarymage/datapacks/<namespace>/custom_schools/<school_id>.json
```

**Example**:
```
config/legendarymage/datapacks/irons_spellbooks/custom_schools/spellblade.json
```

### Exported File Format

```json
{
  "name": "Spellblade",
  "color": 7025413,
  "description": "Auto-generated element compatibility config for irons_spellbooks:spellblade",
  "target_school_id": "irons_spellbooks:spellblade",
  "compatible_elements": ["blood", "eldritch"],
  "element_mark_mapping": {
    "default": "blood",
    "condition_1": "eldritch"
  },
  "attribute_modifiers": {
    "spell_power_bonus": 0.0,
    "magic_resist_bonus": 0.0,
    "mana_cost_reduction": 0.0,
    "cast_time_reduction": 0.0
  }
}
```

### Using Exported Datapacks

1. **Copy to World Directory**
   ```
   Copy config/legendarymage/datapacks/<namespace>/
   to saves/<your_world>/datapacks/
   ```

2. **Load Datapack**
   ```
   /reload
   ```

3. **Done!** The configuration will now auto-load on game startup

---

## ⚡ Hot Reload Mechanism

### What is Hot Reload?

Hot reload allows configurations to take effect **without restarting the game**.

### How It Works

```
Player inputs command
      ↓
Command system updates configuration
      ↓
Hot reload system syncs to cache
      ↓
Element reaction system uses new configuration immediately
```

### Hot Reload vs Datapack

| Feature | Hot Reload | Datapack |
|---------|------------|----------|
| Effect Speed | Immediate | Requires /reload |
| Persistence | No (lost on restart) | Yes |
| Use Case | Testing/Development | Production |
| Recommended Usage | During development | After finalized |

### Best Practices

1. **Development/Testing Phase**: Use hot reload for quick adjustments
2. **After Finalizing**: Export as datapack
3. **Production Game**: Use datapack for persistence

---

## ❓ FAQ

### Q1: Why does my configuration disappear after restart?

**A**: Hot reload configurations are not automatically saved. You need to use the **export feature** to save configurations as datapacks.

```bash
/legendarymage elementcompat export
```

### Q2: How do I view the current configuration for a school?

**A**: Hold a scroll from that school and execute:
```bash
/legendarymage elementcompat
```

### Q3: Can I configure multiple elements at once?

**A**: Yes! Separate multiple elements with spaces:
```bash
/legendarymage elementcompat fire ice lightning
```

### Q4: Will configurations override existing datapack configurations?

**A**: No. Command configurations will be **merged** with existing configurations without deleting datapack configurations.

### Q5: Why doesn't the tooltip show element marks?

**A**: Ensure:
1. You have configured elements
2. You are holding the correct scroll
3. If issues persist, try re-logging or executing `/reload`

### Q6: What's the difference between English and Chinese commands?

**A**:
- Chinese version only accepts Chinese element names
- English version only accepts English element names
- Functionality is identical

### Q7: How do I remove a specific element?

**A**: Currently, you can only clear all configurations and reconfigure:
```bash
/legendarymage elementcompat clear
/legendarymage elementcompat <elements_you_want_to_keep>
```

### Q8: How do I modify an exported datapack?

**A**: You can:
1. Edit the JSON file directly
2. Reconfigure in-game and export again (will overwrite original file)

---

## 🔧 Technical Details

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Command Layer                             │
│  ┌─────────────────────┐    ┌─────────────────────┐         │
│  │ ElementCompatEnglish │    │ ElementCompatChinese │         │
│  │   (English Commands) │    │   (Chinese Commands) │         │
│  └──────────┬──────────┘    └──────────┬──────────┘         │
└─────────────┼──────────────────────────┼───────────────────┘
              │                          │
              └──────────┬───────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                 Hot Reload Layer                             │
│              ElementMappingHotReload                        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Functions:                                          │   │
│  │  • Cache runtime configurations                      │   │
│  │  • Merge datapack and runtime configurations         │   │
│  │  • Provide query interface                           │   │
│  └─────────────────────────────────────────────────────┘   │
└────────────────────────┬────────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
┌────────▼──────┐ ┌──────▼──────┐ ┌──────▼──────┐
│  Datapack     │ │  Runtime    │ │  Export     │
│  Config       │ │  Config     │ │  System     │
│  (Persistent) │ │  (Temporary)│ │  (JSON)     │
└───────────────┘ └─────────────┘ └─────────────┘
```

### Configuration Priority

When multiple configuration sources exist for the same school, the system **merges** all configurations:

1. **Datapack Configuration** - Loaded from JSON files
2. **Runtime Configuration** - Configured through commands
3. **Merged Result** = Datapack Configuration ∪ Runtime Configuration

### File Locations

| Type | Path |
|------|------|
| Runtime Config Cache | In memory (lost on restart) |
| Exported Datapack | `config/legendarymage/datapacks/` |
| World Datapack | `saves/<world>/datapacks/` |

---

## 📝 Changelog

### v1.0.7+
- ✨ Added command-based datapack extension feature
- ✨ Support for hot reload mechanism
- ✨ Support for datapack export
- ✨ Bilingual command support (Chinese/English)
- ✨ Tooltip display for element mark information

---

## 💡 Usage Recommendations

### For Players

1. **Exploration Phase**: Use `auto` command for quick experience
2. **Adjustment Phase**: Use hot reload to test different combinations in real-time
3. **Finalization Phase**: Export as datapack to save configuration

### For Server Administrators

1. Use hot reload for debugging on test servers
2. Export after determining optimal configuration
3. Deploy datapack to production server
4. Inform players of available element combinations

### For Mod Developers

1. Use commands to quickly test element compatibility for new schools
2. Export configurations as default datapacks
3. Include preset configurations in mod releases

---

## 🔗 Related Links

- [Main WIKI](./README.md)
- [Element System Documentation](./ELEMENT_SYSTEM.md)
- [Datapack Format Documentation](./DATAPACK_FORMAT.md)

---

**Enjoy your game!** 🎮✨

For issues, please report on GitHub Issues.
