
Your queries have a Lot, Lot more weight than you think :)

This isn't really just for finding songs—it's hopefully your command center for exploring, organizing, and interacting with your entire music library.
The guide is to walk you through everything, from your first simple search to crafting complex queries that create instant playlists and execute powerful commands. For variety let's just go for Daniel Pemberton's intricate scores (Video games/Movies), Drake's chart-toppers, Wizkid's Afrobeats anthems, or Tove Lo's synth-pop vibes as artists I have in my case.

## Chapter 1: The Basics - Your First Search

The easiest way to begin is to just type what you're looking for. By default, Dimmer will search across a song's **Title, Artist, Album, and Genre**. If you type multiple words, Dimmer looks for songs that contain **all** of those words.

| You Type...                  | What It Finds                                                                 |
| :--------------------------- | :---------------------------------------------------------------------------- |
| `drake`                      | Every song in your library by Drake.                                          |
| `sunflower`                  | The song "Sunflower" by Swae Lee & Post Malone from the Spider-Verse soundtrack. |
| `tove lo cool girl`          | The specific song "Cool Girl" by Tove Lo.                                     |

**Pro Tip: Use Quotes for Precision!**
If your search term contains spaces or special characters, wrap it in double quotes (`"`) to treat it as a single, exact phrase.
*   `artist:"tove lo"` is more precise than `artist:tove lo`.
*   `album:"spider-man: into the spider-verse"` ensures you get the exact album.

---

## Chapter 2: Targeted Searching with Fields

To narrow your search, tell Dimmer exactly which field to look in using the `field:value` format. This is the key to unlocking TQL's power. Many fields have short aliases to save you typing.

### **Available Fields & Aliases**

| Field                 | Aliases (`or`)            | Type                                   | Example                                 |
| :-------------------- | :------------------------ | :------------------------------------- | :-------------------------------------- |
| **Title**             | `t`                       | Text                                   | `t:god's plan`                          |
| **Artist**              | `ar`                      | Text                                   | `ar:wizkid`                             |
| **Album**               | `al`                      | Text                                   | `al:"lady wood"`                        |
| **Genre**               | `g`                       | Text                                   | `g:soundtrack`                          |
| **Year**                | `year`                    | Numeric                                | `year:>2020`                            |
| **Duration**            | `len`, `time`, `length`   | Duration (`M:SS` or seconds)           | `len:<2:30`                              |
| **Rating**              | `rate`                    | Numeric (0-5)                          | `rate:5`                                |
| **Favorite**            | `fav`, `love`             | Boolean (`true`/`false`)                 | `fav:true`                              |
| **Has Lyrics**          | `singable`, `haslyrics`   | Boolean (`yes`/`no`)                     | `haslyrics:yes`                         |
| **Has Synced Lyrics**   | `synced`                  | Boolean                                | `synced:no`                             |
| **Play Count**          | `plays`                   | Numeric                                | `plays:>=10`                            |
| **Date Added**          | `added`                   | Date (`today`, `last week`, etc.)      | `added:today`                           |
| **Last Played**         | `played`                  | Date                                   | `played:"last month"`                   |
| **File Path**           | `path`                    | Text                                   | `path:$.mp3`                            |
| **Notes/Comments**      | `note`, `comment`         | Text                                   | `note:workout`                          |
| **Anything (Default)**  | `any`                     | Text                                   | `any:passionfruit`                      |

---

## Chapter 3: Mastering Operators

Operators let you refine your search beyond simple text matching. The available operators depend on the field's type.

### **3.1: Text Field Operators (`title`, `artist`, `album`, etc.)**

If you don't use an operator, Dimmer defaults to a "contains" search.

| Operator | Name          | What It Does                                      | Example                                     |
| :------- | :------------ | :------------------------------------------------ | :------------------------------------------ |
| *(none)* | **Contains**  | The field contains your value.                    | `artist:drake`                              |
| `=`      | **Equals**    | The field matches your value *exactly*.           | `t:="Cool Girl"`                            |
| `^`      | **Starts With** | The field must begin with your value.             | `al:^"spider-man"`                          |
| `$`      | **Ends With**   | The field must end with your value.               | `t:$(remix)`                                |
| `~`      | **Fuzzy Match** | Finds values that are *similar* (handles typos).  | `ar:~drkl`                      |

*   **Example (Equals):** `t:="Essence"` will find the song by Wizkid, but not a track titled "The Essence of Cool".
*   **Example (Starts With):** `al:^views` will find the album "Views" by Drake, but not an album called "Point of Views".
*   **Example (Fuzzy Match):** If you type `ar:~drkl`, the fuzzy match is smart enough to find "Drake".

### **3.2: Numeric & Duration Operators (`year`, `plays`, `len`, etc.)**

Use standard mathematical symbols for powerful filtering.

| Operator | Name                      | Example                               | What It Finds                                                   |
| :------- | :------------------------ | :------------------------------------ | :-------------------------------------------------------------- |
| `>`      | **Greater Than**          | `year:>2022`                          | Songs released in 2023 or later.                                |
| `<`      | **Less Than**             | `len:<2:00`                            | Songs shorter than 2 minutes.                                   |
| `>=`     | **Greater Than or Equal**   | `plays:>=20`                          | Songs you've played 20 or more times.                           |
| `<=`     | **Less Than or Equal**      | `rate:<=2`                            | Songs you've rated 2 stars or less.                             |
| `-`      | **Range** (Inclusive)       | `year:2016-2018`                      | Songs released between 2016 and 2018.                           |

*   **Example (Duration):** `artist:drake len:>5:00` finds all of Drake's songs that are longer than five minutes.
*   **Example (Rating):** `rate:5` instantly shows you every song you've given a perfect 5-star rating.

### **3.3: Date Operators (`added`, `played`)**

You can use precise dates (`YYYY-MM-DD`) or, more powerfully, intuitive keywords.

**Supported Keywords:** `today`, `yesterday`, `this week`, `last week`, `last few days`, `this month`, `last month`, `this year`.

*   **Example (Recent Additions):** `added:"last few days"` shows you everything you've recently added to your library.
*   **Example (Rediscovery):** `played:<"last month"` is a fantastic way to find forgotten gems! It shows you songs you have **not** played in over a month.

### **3.4: Boolean Operators (`fav`, `haslyrics`, etc.)**

These fields accept `true`/`false` or `yes`/`no`.

*   **Example:** `artist:"tove lo" fav:true` finds all of Tove Lo's songs that you've marked as a favorite.
*   **Example:** `synced:false` finds all songs that are missing synced lyrics.

---

## Chapter 4: Building Complex Queries

Combine any of the filters above to create precise and powerful queries.

*   **`AND` (or a space):** Narrows your search. Results must match **all** conditions.
    > `artist:wizkid and genre:afrobeats`
    > (This is the same as `artist:wizkid genre:afrobeats`)

*   **`OR` (or `|`):** Broadens your search. Results can match **either** condition.
    > `artist:drake or artist:tove lo`
    > **Result:** A combined list of every song by Drake and Tove Lo.

*   **`NOT` (or `!`):** Excludes results from your search.
    > `genre:soundtrack not artist:"daniel pemberton"`
    > **Result:** Finds every soundtrack in your library *except* for those by Daniel Pemberton.

*   **`()` (Parentheses):** Group conditions to control the order of logic, just like in math. This is essential for mixing `AND` and `or`.
    > `year:>=2020 and (artist:drake or artist:wizkid)`
    > **Result:** Finds all songs from 2020 or newer that are by *either* Drake or Wizkid.

---

## Chapter 5: Creating Dynamic "Set" Playlists

The `include` (or `add`) and `exclude` (or `remove`) keywords let you perform set operations, starting with a base list and then adding to or subtracting from it.

*   **`include`:** Starts with a base set and adds more songs.
    > `artist:drake include genre:soundtrack`
    > **Result:** Gives you all of Drake's songs, PLUS all songs from the soundtrack genre.

*   **`exclude`:** Starts with a base set and then removes songs.
    > `year:>2015 exclude fav:true`
    > **Result:** Finds all songs released after 2015, but then removes any that you have marked as a favorite.

---

## Chapter 6: Sorting and Limiting Your Results

**Directives** are special keywords that don't change *what* songs are found, but *how* they are sorted and displayed.

### **Sorting (`asc`, `desc`, `random`)**

*   `asc [field]`: Sorts in **ascending** order (A-Z, 0-9, oldest-newest).
*   `desc [field]`: Sorts in **descending** order (Z-A, 9-0, newest-oldest).
*   `random` / `shuffle`: Puts the results in a random order.

**Note:** You can have multiple sort directives. They are applied in order of appearance. `desc artist asc title` will first sort by artist Z-A, and then for songs by the same artist, it will sort their titles A-Z.

*   **Example:** `artist:"tove lo" desc year` shows Tove Lo's songs with her newest releases first.
*   **Example:** `fav:true random` creates a shuffled playlist of all your favorite songs.

### **Limiting (`first`, `last`)**

After sorting, you can grab a specific number of results from the top or bottom of the list.

*   `first [N]`: Takes the top N results.
*   `last [N]`: Takes the bottom N results.

*   **Example (Top 10):** `desc plays first 10` instantly finds your top 10 most-played songs of all time.
*   **Example (Random Playlist):** `genre:soundtrack random 20` gives you a 20-song random playlist of your soundtracks.

---

## Chapter 7: Taking Action with Commands

Commands are the most advanced feature of TQL. They let you perform an action on the results of your filter. To enter "command mode," type a space and a greater-than symbol (` >`) after your filter.

**Syntax:** `your_filter_query > command_name [arguments]`

### **Available Commands**

*   **`save [playlist name]`**
    *   Saves the results of your filter query as a new playlist. The playlist name is everything after the word `save`.
    > `artist:wizkid fav:true >save My Favorite Wizkid`
    > **Action:** Finds all of Wizkid's songs you've marked as a favorite and saves them to a new playlist named "My Favorite Wizkid".

*   **`addnext`**
    *   Takes the results of your filter and inserts them into the playback queue right after the currently playing song.
    > `artist:"tove lo" >addnext`
    > **Action:** Finds all of Tove Lo's songs and queues them up to play next, without interrupting your current song.

*   **`addend`**
    *   Adds the results of your filter to the very end of the current playback queue.
    > `album:"spider-man: across the spider-verse" >addend`
    > **Action:** Adds the entire "Across the Spider-Verse" soundtrack to the end of your queue.

*   **`deleteall`**
    *   **DANGER:** This command is for queue management. It will **remove** all the songs found by your filter from the **current playback queue**. It does not delete files.
    > `genre:pop >deleteall`
    > **Action:** If you have pop songs in your current queue, this will remove them.

---

## Chapter 8: Natural Language - Just Speak Your Mind

We've taught Dimmer to understand many common phrases so you don't always have to remember the exact TQL syntax.

| If You Type This...               | Dimmer Translates It To...        |
| :-------------------------------- | :-------------------------------- |
| `songs by drake`                  | `artist:drake`                    |
| `music from the 90s`              | `year:1990-1999`                  |
| `my favorite songs`               | `fav:true`                        |
| `songs with lyrics`               | `haslyrics:true`                  |
| `soundtrack music`                | `genre:soundtrack`                |
| `longer than 4 minutes`           | `len:>4:00`                       |
| `songs added in the last 3 days`  | (A query for the last 3 days)     |

Remember: Your queries have a Lot, Lot more weight than you think :)