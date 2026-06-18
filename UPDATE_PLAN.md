# Merciless Coffee Mod Update Plan

## Overview
This document outlines the plan to update the Merciless Coffee mod from CK3 version 1.2.* to the current version (1.20+).

## Current State
- **Mod Version**: 1.0
- **Supported CK3 Version**: 1.2.*
- **Last Tested**: 1.2.x
- **Repository**: Merged Merciless Ruler + Sadism mods
- **Total Files**: 28 mod files + localization

## Mod Components

### 1. Core Files
- `descriptor.mod` - Steam workshop descriptor
- `Merciless Coffee.mod` - Local mod file

### 2. Gameplay Content
- **Traits**: `common/traits/sadism_traits.txt` (spayed trait)
- **Character Interactions**: `common/character_interactions/00_prison_interactions.txt`
- **Decisions**: `common/decisions/ac_decisions.txt`
- **Events**: 
  - `events/ac_war_events.txt`
  - `events/ac_purge_events.txt`
  - `events/ac_genocide_events.txt`
  - `events/prison_events/prison_events.txt`
- **Modifiers**: 
  - `common/modifiers/ac_event_modifiers.txt`
  - `common/modifiers/sadism_event_modifiers.txt`
- **Opinion Modifiers**: 
  - `common/opinion_modifiers/ac_opinion_modifiers.txt`
  - `common/opinion_modifiers/sadism_crime_and_prison_opinions.txt`
- **Scripted Effects**: `common/scripted_effects/00_interaction_effects.txt`
- **On Actions**: `common/on_action/ac_on_actions.txt`
- **Nicknames**: `common/nicknames/ac_nicknames.txt`

### 3. Localization
- English: 8 YML files
- Korean: 5 YML files

### 4. Assets
- `gfx/interface/icons/traits/spayed.dds` - Trait icon
- `thumbnail.png` - Workshop thumbnail

---

## Major Breaking Changes Since 1.2.x

### 1. **Trait System Changes**
- **Issue**: Trait indices have shifted with new DLCs
- **Current**: `spayed` trait uses index 9753
- **Action**: Need to verify if this index is still available or find a new one
- **Risk**: HIGH - Index conflicts will break the mod

### 2. **Prison System Overhaul**
- **Issue**: Major changes to prison mechanics in later versions
- **Impact**: Prison interactions, torture events, ransom system
- **Action**: Review all prison-related code for deprecated commands
- **Risk**: HIGH - Core mod functionality

### 3. **Deprecated Commands**
Found in codebase:
- `prisoner_of_war_capture_effect` - May be deprecated
- `change_county_control` - May be deprecated
- `change_development_progress` - May be deprecated
- `remove_short_term_gold` / `pay_short_term_gold` - May be deprecated
- `add_dread = ` - Syntax may have changed

### 4. **BOM Characters in Files**
Files with UTF-8 BOM that need cleaning:
- `common/character_interactions/00_prison_interactions.txt`
- `common/scripted_effects/00_interaction_effects.txt`
- `events/prison_events/prison_events.txt`
- All localization YML files (15 files)

### 5. **Event Namespace Conflicts**
- Using `ac` namespace for events
- Using `prison` namespace for prison events
- **Action**: Verify no conflicts with base game or other mods

---

## Detailed Update Tasks

### Phase 1: Version Metadata Update (Priority: HIGH)
**Files**: `descriptor.mod`, `Merciless Coffee.mod`

**Changes**:
1. Update `supported_version` from `"1.2.*"` to `"1.20.*"` or `"1.*"`
2. Update `version` from `"1.0"` to `"2.0"` or `"1.20.0"`
3. Verify `remote_file_id` is still valid (2216805366)

**Risk**: LOW

---

### Phase 2: Trait System Update (Priority: HIGH)
**File**: `common/traits/sadism_traits.txt`

**Issues**:
1. `spayed` trait uses index 9753 - need to verify availability
2. Trait syntax may have changed

**Actions**:
1. Research current available trait indices
2. If 9753 is taken, find new index (suggest 20000+ for mod traits)
3. Update trait definition syntax if needed
4. Verify trait icon path: `gfx/interface/icons/traits/spayed.dds`

**Risk**: HIGH

---

### Phase 3: Deprecated Command Replacement (Priority: HIGH)

#### 3.1 Prison/War Commands
**Files**: All event files, scripted effects

**Deprecated Commands to Replace**:
```
# Old (1.2.x) -> New (1.20+)
prisoner_of_war_capture_effect -> imprison_character_effect
change_county_control -> change_control (or new equivalent)
change_development_progress -> change_development_level
remove_short_term_gold -> remove_gold
pay_short_term_gold -> pay_gold
add_dread = value -> add_dread = { value = X }
```

**Files to Update**:
- `events/ac_purge_events.txt` (6 occurrences of prisoner_of_war_capture_effect)
- `events/ac_war_events.txt` (change_county_control, change_development_progress)
- `events/ac_genocide_events.txt` (change_county_control, change_development_progress, remove_short_term_gold)
- `common/scripted_effects/00_interaction_effects.txt` (remove_short_term_gold, pay_short_term_gold, change_county_control)
- `common/character_interactions/00_prison_interactions.txt` (pay_short_term_gold)

**Risk**: HIGH

#### 3.2 Dread System
**Issue**: `add_dread = minor_dread_loss` syntax
**Action**: Update to `add_dread = { value = minor_dread_loss }` or new syntax

**Files**:
- `common/character_interactions/00_prison_interactions.txt`
- `common/scripted_effects/00_interaction_effects.txt`

---

### Phase 4: BOM Character Removal (Priority: MEDIUM)
**Files**: 18 files with UTF-8 BOM

**Action**: Remove BOM from all files while preserving UTF-8 encoding

**List**:
- 3 code files (txt)
- 15 localization files (yml)

**Risk**: LOW (but can cause encoding issues if not done properly)

---

### Phase 5: Syntax Modernization (Priority: MEDIUM)

#### 5.1 Scope Syntax
**Issue**: Some files use `scope:actor = {` without proper scoping
**Action**: Review and standardize scope syntax

**Files**:
- `common/character_interactions/00_prison_interactions.txt`

#### 5.2 Trigger Syntax
**Issue**: `NOT = { exists = this }` may need updating
**Action**: Review all NOT/exists patterns

**Files**:
- `common/traits/sadism_traits.txt`
- `common/scripted_effects/00_interaction_effects.txt`
- `common/character_interactions/00_prison_interactions.txt`

#### 5.3 Opinion Modifier Syntax
**Issue**: Opinion modifiers may need updated syntax
**Action**: Review all opinion modifier definitions

**Files**:
- `common/opinion_modifiers/ac_opinion_modifiers.txt`
- `common/opinion_modifiers/sadism_crime_and_prison_opinions.txt`

---

### Phase 6: Event System Update (Priority: MEDIUM)

#### 6.1 Event Namespaces
**Action**: Verify `ac` and `prison` namespaces don't conflict

#### 6.2 Event Triggers
**Action**: Review all event triggers for deprecated conditions

**Files**:
- All event files
- `common/on_action/ac_on_actions.txt`

#### 6.3 Event Effects
**Action**: Review all event effects for deprecated commands

---

### Phase 7: Decision System Update (Priority: MEDIUM)
**File**: `common/decisions/ac_decisions.txt`

**Actions**:
1. Review `is_shown` triggers
2. Review `is_valid` triggers
3. Review `effect` blocks
4. Update any deprecated realm law references (tribal_authority_*, crown_authority_*)

**Risk**: MEDIUM

---

### Phase 8: Character Interactions Update (Priority: MEDIUM)
**File**: `common/character_interactions/00_prison_interactions.txt`

**Actions**:
1. Review all interaction definitions
2. Update deprecated AI behavior syntax
3. Update deprecated scope syntax
4. Verify all send_option flags are valid

**Risk**: MEDIUM

---

### Phase 9: Localization Update (Priority: LOW)
**Files**: All YML files in `localization/`

**Actions**:
1. Remove BOM characters
2. Verify YML syntax (indentation, colons, etc.)
3. Check for any deprecated localization keys
4. Verify all localization references exist

**Risk**: LOW

---

### Phase 10: Modifiers Update (Priority: LOW)
**Files**:
- `common/modifiers/ac_event_modifiers.txt`
- `common/modifiers/sadism_event_modifiers.txt`

**Actions**:
1. Review all modifier definitions
2. Check for deprecated modifier types
3. Verify icon paths exist

**Risk**: LOW

---

### Phase 11: On Actions Update (Priority: LOW)
**File**: `common/on_action/ac_on_actions.txt`

**Actions**:
1. Verify all on_action hooks exist in current CK3
2. Review event references

**Risk**: LOW

---

### Phase 12: Nicknames Update (Priority: LOW)
**File**: `common/nicknames/ac_nicknames.txt`

**Actions**:
1. Verify nickname syntax
2. Check localization references

**Risk**: LOW

---

## Testing Plan

### 1. Syntax Validation
- Use CK3 mod validator (if available)
- Check for parse errors on mod load

### 2. In-Game Testing
- Load mod with current CK3 version
- Test all decisions
- Test all character interactions
- Test all events trigger correctly
- Verify traits work properly

### 3. Compatibility Testing
- Test with major DLCs enabled
- Test with other popular mods
- Check for conflicts

---

## Risk Assessment

### HIGH RISK Items
1. Trait index conflicts
2. Deprecated prison system commands
3. Deprecated gold/control commands

### MEDIUM RISK Items
1. Event/decision trigger syntax
2. Character interaction definitions
3. Scope syntax issues

### LOW RISK Items
1. BOM character removal
2. Localization updates
3. Modifier definitions
4. On actions hooks

---

## Estimated Timeline

| Phase | Task | Estimated Time | Priority |
|-------|------|----------------|----------|
| 1 | Version metadata | 15 min | HIGH |
| 2 | Trait system | 1-2 hours | HIGH |
| 3 | Deprecated commands | 2-4 hours | HIGH |
| 4 | BOM removal | 30 min | MEDIUM |
| 5 | Syntax modernization | 2-3 hours | MEDIUM |
| 6 | Event system | 1-2 hours | MEDIUM |
| 7 | Decision system | 1 hour | MEDIUM |
| 8 | Character interactions | 1-2 hours | MEDIUM |
| 9 | Localization | 1 hour | LOW |
| 10 | Modifiers | 30 min | LOW |
| 11 | On actions | 30 min | LOW |
| 12 | Nicknames | 15 min | LOW |
| 13 | Testing | 2-4 hours | HIGH |
| **Total** | | **15-25 hours** | |

---

## File-by-File Update Checklist

### Core Files
- [ ] descriptor.mod
- [ ] Merciless Coffee.mod

### Traits
- [ ] common/traits/sadism_traits.txt

### Character Interactions
- [ ] common/character_interactions/00_prison_interactions.txt

### Decisions
- [ ] common/decisions/ac_decisions.txt

### Events
- [ ] events/ac_war_events.txt
- [ ] events/ac_purge_events.txt
- [ ] events/ac_genocide_events.txt
- [ ] events/prison_events/prison_events.txt

### Modifiers
- [ ] common/modifiers/ac_event_modifiers.txt
- [ ] common/modifiers/sadism_event_modifiers.txt

### Opinion Modifiers
- [ ] common/opinion_modifiers/ac_opinion_modifiers.txt
- [ ] common/opinion_modifiers/sadism_crime_and_prison_opinions.txt

### Scripted Effects
- [ ] common/scripted_effects/00_interaction_effects.txt

### On Actions
- [ ] common/on_action/ac_on_actions.txt

### Nicknames
- [ ] common/nicknames/ac_nicknames.txt

### Localization (English)
- [ ] localization/english/ac_l_english.yml
- [ ] localization/english/ac_events_l_english.yml
- [ ] localization/english/ac_interactions_l_english.yml
- [ ] localization/english/ac_modifiers_l_english.yml
- [ ] localization/english/sadism_interactions_l_english.yml
- [ ] localization/english/sadism_traits_l_english.yml
- [ ] localization/english/opinions/sadism_murder_opinions_l_english.yml
- [ ] localization/english/event_localization/prison_events/prison_events_l_english.yml
- [ ] localization/english/modifiers/sadism_event_modifiers_l_english.yml

### Localization (Korean)
- [ ] localization/korean/sadism_interactions_l_korean.yml
- [ ] localization/korean/sadism_traits_l_korean.yml
- [ ] localization/korean/opinions/sadism_murder_opinions_l_korean.yml
- [ ] localization/korean/event_localization/prison_events/prison_events_l_korean.yml
- [ ] localization/korean/modifiers/sadism_event_modifiers_l_korean.yml

---

## Known Issues to Address

1. **BOM Characters**: 18 files have UTF-8 BOM that should be removed
2. **Trait Index**: spayed trait uses index 9753 - needs verification
3. **Deprecated Commands**: Multiple deprecated commands need replacement
4. **Version Metadata**: Needs update to current CK3 version

---

## Recommendations

1. **Start with Phase 1-3** (HIGH priority items) as they are most likely to cause crashes
2. **Test frequently** after each major change
3. **Backup original files** before making changes
4. **Use version control** to track changes
5. **Document all changes** for future reference

---

## Next Steps

1. Update version metadata files (Phase 1)
2. Research current trait indices and update spayed trait (Phase 2)
3. Replace all deprecated commands (Phase 3)
4. Remove BOM characters from all files (Phase 4)
5. Continue with remaining phases
6. Test thoroughly

---

*Document created: 2024
*Target CK3 version: 1.20+
*Mod version: 1.0 -> 2.0*
