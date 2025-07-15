# Dimmer Search through TQL : Topaz Query Language.

Beyond simple text searching and by combining keywords, filters, and commands to find the exact song(s) you want, (pretty) instantly.

## Table of Contents
1.  **[The Basics: Simple Searches](#the-basics)**
2.  **[Filtering by Field](#filtering-by-field)**
    *   [Available Fields & Aliases](#available-fields--aliases)
    *   [Text Filtering](#text-filtering)
    *   [Numeric & Duration Filtering](#numeric--duration-filtering)
    *   [Date Filtering](#date-filtering)
    *   [Boolean (Yes/No) Filtering](#boolean-yesno-filtering)
3.  **[Combining Filters: `AND`, `OR`, `NOT`](#combining-filters)**
4.  **[Multi-part Queries: `ADD`, `REMOVE`](#multi-part-queries)**
5.  **[Sorting Your Results: `asc`, `desc`, `random`](#sorting-your-results)**
6.  **[Limiting Your Results: `first`, `last`](#limiting-your-results)**
7.  **[Putting It All Together: Pro Examples](#pro-examples)**

---

### 1. The Basics: Simple Searches <a name="the-basics"></a>

If you just type text, Dimmer will search for it across all major fields like Title, Artist, and Album.

| Your Query | What It Finds |
| :--- | :--- |
| `love story` | Songs with "love story" in the title, by an artist named "Love Story", etc. |
| `live at wembley` | Songs from an album titled "Live at Wembley". |

**Pro Tip:** If your search term includes spaces, you can wrap it in quotes `"` to treat it as a single phrase. `artist:"guns n roses"` is more precise than `artist:guns n roses`.

---

### 2. Filtering by Field <a name="filtering-by-field"></a>

To search within a specific field, use the format `field:value`. You can use the full field name or a shorter alias.

#### Available Fields & Aliases <a name="available-fields--aliases"></a>

| Field | Aliases | Type | Example |
| :--- | :--- | :--- | :--- |
| **Anything**| `any` | Text | `hello` to find all songs having `hello` anywhere in their properties |
| **Title** | `t` | Text | `t:love` or `title:love` - to find all songs with title *having* love|
| **Artist** | `ar`, `artist`| Text | `ar:queen` |
| **Album** | `al`, `album` | Text | `al:a night at the opera` |
| **Genre** | `genre` | Text | `genre:rock` |
| **Year** | `year` | Numeric | `year:>2000` |
| **Rating** | `rate` | Numeric | `rate:5` |
| **Duration** | `len`, `time`, `duration`, `length`| Duration | `len:<3:00`, `len:=180` (for 180s = 3mins) |
| **Is Favorite**| `fav`, `love` | Boolean | `fav:true` |
| **Has Lyrics**| `singable`,`haslyrics` | Boolean | `singable:yes` |
| **Has Synced Lyrics**| `synced`| Boolean | `synced:true` |
| **Date Added**| `added` | Date | `added:today` |
| **Last Played**| `played` | Date | `played:last week` |
| **Notes/Comments**| `note`| Text | `note:great solo`|

---

#### Text Filtering

Use operators to control how text is matched. If no operator is used, `contains` is the default.

| Operator | Name | Example | Description |
| :--- | :--- | :--- | :--- |
| *(none)* | Contains | `artist:dylan` | Artist name contains "dylan". |
| `=` | Equals | `title="Stairway to Heaven"`| Title is an exact match. |
| `^` | Starts With | `al:^dark` | Album name starts with "dark". |
| `$` | Ends With | `path:$.mp3` | File path ends with ".mp3". |
| `~` | Fuzzy Match | `t:~bohemien`| Finds "Bohemian" even with a typo. |

---

#### Numeric & Duration Filtering

Use comparison operators for numbers (like Year, Rating) and durations.

| Operator | Name | Example | Description |
| :--- | :--- | :--- | :--- |
| `>` | Greater Than| `year:>1999`| Songs from the year 2000 or later. |
| `<` | Less Than | `len:<1:30` | Songs shorter than 1 minute 30 seconds. |
| `>=` | Greater/Equal| `rate:>=4` | Songs with a rating of 4 or 5 stars. |
| `<=` | Less/Equal | `plays:<=10` | Songs played 10 times or fewer. |
| `-` | Range | `year:1980-1989`| Songs from the 1980s. |

---

#### Date Filtering

Use simple, natural language for dates.

| Date Query | What It Finds |
| :--- | :--- |
| `added:today` | Songs added to the library today. |
| `played:yesterday`| Songs you listened to yesterday. |
| `added:"last month"`| Songs added during the previous calendar month. |
| `played:"this week"`| Songs played since the last Sunday. |
| `added:2023-12-25`| Songs added on Christmas Day 2023. |
| `played:>"2 weeks ago"`| Songs played in the last 14 days. |

---

#### Boolean (Yes/No) Filtering

For fields like `Is Favorite`, you can use `true`/`false` or `yes`/`no`.

| Query | What It Finds |
| :--- | :--- |
| `fav:true` | All your favorite songs. |
| `love:yes` | Same as above. |
| `synced:false`| Songs that do not have synced lyrics. |

---

### 3. Combining Filters: `AND`, `OR`, `NOT` <a name="combining-filters"></a>

Combine any clauses to create powerful, specific queries.

*   **AND (Implicit):** Just type two filters. This is the default.
    *   `artist:queen year:>1975` finds songs by Queen released after 1975.

*   **OR:** Use the `or` keyword or `|` symbol.
    *   `genre:rock or genre:pop` finds all songs that are either Rock or Pop.

*   **NOT:** Use the `not` keyword or `!` symbol before a filter.
    *   `genre:rock not artist:nirvana` finds all rock music *except* for Nirvana.

*   **Grouping `()`:** Use parentheses to control the order.
    *   `artist:metallica and (album:"master of puppets" or album:ride)` finds songs by Metallica from only those two albums.

---

### 4. Multi-part Queries: `ADD`, `REMOVE` <a name="multi-part-queries"></a>

Build a set of results and then add to it or subtract from it using `add` (or `include`) and `remove` (or `exclude`).

*   **`add`**: Starts with a base query, then adds more songs that match a second query.
    *   `artist:drake add artist:kanye` finds all songs by Drake, plus all songs by Kanye.

*   **`remove`**: Starts with a base query, then removes any songs that match a second query.
    *   `genre:rock remove fav:true` finds all rock songs, but excludes any that you've marked as a favorite.

---

### 5. Sorting Your Results: `asc`, `desc`, `random` <a name="sorting-your-results"></a>

Control the order of your search results. You can add sort commands anywhere in the query.

*   **`asc [field]`**: Sorts Ascending (A-Z, 0-9).
    *   `fav:true asc title` shows your favorites sorted by title from A to Z.

*   **`desc [field]`**: Sorts Descending (Z-A, 9-0).
    *   `desc added` shows your most recently added songs first.

*   **`random` or `shuffle`**: Shuffles the results into a random order.
    *   `rating:5 random` shuffles all your 5-star songs.

*   **Multi-level Sort:** Just add more sort commands. They are applied in order.
    *   `artist:drake asc album` sorts Drake songs by Album (A-Z) - *sort only works on **one field**, the first.
<img width="1100" height="851" alt="image" src="https://github.com/user-attachments/assets/7c535882-c087-489a-a9f7-7c54d11c84c6" />

---

### 6. Limiting Your Results: `first`, `last` <a name="limiting-your-results"></a>

After sorting, you can take just a slice of the results.

*   **`first [count]`**: Takes the top N results after sorting.
    *   `desc plays first 10` shows your 10 most played songs.

*   **`random [count]`**: Takes N random songs from the results.
    *   `year:1990-1999 random 50` creates a playlist of 50 random songs from the 90s.

---

### 7. Putting It All Together: Pro Examples <a name="pro-examples"></a>

Now let's combine these concepts into powerful "one-liner" playlists.

| Your Goal | The Ultimate Dimmer Query |
| :--- | :--- |
| My 50 favorite rock songs from the 70s, shuffled. | `fav:true genre:rock year:1970-1979 random 50` |
| All my music, but remove all Christmas songs. | `remove genre:christmas` or `exclude genre:christmas` |
| The 10 shortest songs in my library. | `asc len first 10` |