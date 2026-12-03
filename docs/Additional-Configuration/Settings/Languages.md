# Language Settings

Configure subtitle languages, create language profiles, and manage language mappings.

## Selection Tab

Configure which languages are available and how Bazarr handles unknown language tracks.

### Subtitles Language

**Single Language**

Download subtitles without language codes in the filename (e.g., `movie.srt` instead of `movie.en.srt`).

!!! warning
    Only enable if your media player doesn't support language codes in filenames. Results may vary. Not recommended.

**Languages Filter**

Select which languages are available in Bazarr. This filters dropdown menus throughout the UI to show only your enabled languages.

!!! tip
    You can start typing to search for languages quickly.

### Embedded Tracks Language

**Deep Analyze Media Files for Audio Tracks**

When enabled, Bazarr scans media files to detect audio track languages using ffprobe or mediainfo. This is more accurate but slower.

**Treat Unknown Language Audio Tracks As**

If Bazarr can't identify an audio track's language, assume it is this language. **Triggers missing subtitles recalculation when changed.**

!!! example
    If all your videos have undefined audio tracks that are actually English, set this to English.

**Treat Unknown Embedded Subtitles As**

If Bazarr can't identify an embedded subtitle's language, assume it is this language. **Triggers full subtitles indexing when changed.**

!!! example
    Useful if your embedded subtitles have no language metadata but are in a known language.

---

## Mappings Tab

Create custom language mappings to accept subtitles reported as one language as another canonical language.

### Language Mappings

!!! example
    If a provider reports subtitles as "Simplified Chinese" but you want them treated as "Chinese", create a mapping from Simplified Chinese to Chinese.

**How Mappings Work**:

- Mappings are **one-way** (A → B doesn't mean B → A)
- Mappings apply **globally** to all searches
- Useful for non-standard or misspelled language codes from providers

!!! note
    You must have at least one enabled language in the Selection tab before using mappings.

---

## Profiles Tab

Create and manage language profiles that define automatic subtitle selection rules.

Profiles are listed as cards. Select **New** to create a profile, or select a profile to edit it. Changes are staged until you save the settings.

### Profile Types

- **Enhanced**: Created by **New**. Supports requirement groups, a stopping rule, and per-language audio conditions.
- **Basic**: Profiles created in earlier versions keep their type. They use a flat list of languages with one cutoff and do not show the stopping-rule options.

### Profile Settings

1. **Profile Name**: A descriptive name (e.g., "English + French", "Spanish Only")

2. **Requirements**: Each requirement is either one language or a group of languages:
    - **All languages**: Every language in the group must be found.
    - **Any language**: Any single language in the group is enough.

3. **Subtitle Type**: For each language, choose one of:
    - **Full subtitles · hearing-impaired allowed**
    - **Hearing-impaired required**
    - **Exclude hearing-impaired**
    - **Forced subtitles · foreign dialogue only**

4. **Search Only When**: For each language, choose whether it is always searched, only when a matching audio track is present, or only when no matching audio track is present.

5. **Stopping Rule** (enhanced profiles): Choose **Keep searching for all unmet requirements**, or **When any requirement is satisfied**. Then use the stop action on a requirement to mark it as the one that ends the search.

6. **Advanced Settings**: Optional **Tag**, **Must contain**, **Must not contain**, and **Use original format**.

!!! example

    - Basic profile: `English, Dutch, German, French` with cutoff `Dutch`
    - If Dutch found → Download Dutch and stop searching
    - If Dutch not found → Continue searching German and French
    - English only downloaded if nothing else matches

### Tag-Based Automatic Language Profile Selection

Assign language profiles to shows/movies automatically based on Sonarr/Radarr tags.

**Enable for Series** / **Enable for Movies**

Toggle to enable tag-based profile assignment.

**How It Works**:

1. Bazarr checks tags assigned to a series/movie in Sonarr/Radarr
2. Finds the **FIRST** tag that exactly matches a Bazarr language profile tag
3. Assigns that profile to the series/movie

!!! warning
    If multiple tags match, there's no guarantee which one is used. Choose tag names carefully to avoid ambiguity.

**Remove Profile Tags**

Enter tags that, when present on a show/movie, **remove** any assigned language profile.

!!! example
    Tag a show "no-subtitles" and add it to Remove Profile Tags. Shows with this tag won't have a profile applied, even if another tag matches a profile.

<!-- -->
!!! note
    **Conflict Resolution**: If a show has both a matching profile tag and a removal tag, the **removal tag takes priority**.

### Default Language Profiles for Newly Added Content

Automatically apply a language profile to new content added to Bazarr.

**Series Default Setting**

Enable to automatically assign a language profile to all new TV shows added to Bazarr.

!!! note
    Only applies to shows added AFTER enabling this option. Existing shows are not affected.

**Movies Default Setting**

Enable to automatically assign a language profile to all new movies added to Bazarr.

!!! note
    Only applies to movies added AFTER enabling this option. Existing movies are not affected.
