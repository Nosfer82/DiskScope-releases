# DiskScope

See what fills your disk, find what you can safely delete, and get the space back. DiskScope is a small, fast disk analyser for Windows, made as a modern replacement for WinDirStat: one file, no installation, no administrator rights, in Greek and English.

*Δες τι γεμίζει τον δίσκο σου και ελευθέρωσε χώρο με ασφάλεια. Ένα μικρό αρχείο, χωρίς εγκατάσταση, στα ελληνικά και στα αγγλικά.*

![DiskScope showing a folder, its file types and the map](pictures/dark.png)

## Download

From [Releases](https://github.com/Nosfer82/DiskScope-releases/releases/latest):

- `DiskScope-0.2.2.zip`: unpack it anywhere and run `diskscope.exe`.

For Windows 10 and 11, 64-bit. The program is not signed with a paid certificate, so Windows may show "Windows protected your PC" the first time. Choose **More info**, then **Run anyway**. The download page lists SHA-256 sums, so you can check your file.

## What it can do

### See where the space went
- **Fast scan** of a whole drive or one folder with all processor cores, with live progress and a Stop button. What was found so far stays on screen when you stop.
- **Folder list** sorted by size, with bars for each folder's share, size on disk, real size, number of files and last change. Click a column to sort.
- **Map (treemap)** of every file as a coloured tile: the bigger the tile, the bigger the file. Click to select, double-click to go inside, Backspace to come out. The list follows the map.
- **Two looks for the map:** classic cushions like WinDirStat, or frames with folder names. Colours by extension or by kind of file.
- **File types list** with colour, Windows' own description, size and count. Click a type to outline all its files in the map.
- **Size or space on disk:** switch between the real length and what the file really takes, also for compressed files.

### Find the big and the forgotten
- **Largest files:** the 1000 biggest, in one list.
- **Search** with simple words that can be combined. Matching files stay bright in the map and the rest dim.

| Type | Finds |
|---|---|
| `*.iso` or part of a name | names, with `*` and `?` |
| `>1g`, `<10m` | by size |
| `older:365`, `newer:7` | by days since the last change |
| `ext:mp4` | one extension |
| `dir:` | folders instead of files |
| `!word` | everything except this |

### Clean up
- **Junk suggestions:** Temp, browser caches, developer caches and folders that can be rebuilt, each with an explanation and a risk level. Nothing is ever ticked for you.
- **Duplicates:** files with exactly the same content, checked with a strong checksum of the whole file, whatever their names. At least one copy of each group always stays.
- **Right-click** anything to open it, show it in its folder, copy its path or delete it.

| | |
|---|---|
| ![The largest files](pictures/largest.png)<br>*The largest files* | ![Junk suggestions with a risk level](pictures/junk.png)<br>*Junk suggestions with a risk level* |
| ![Duplicates and what they would free](pictures/duplicates.png)<br>*Duplicates and what they would free* | ![Settings](pictures/settings.png)<br>*Settings* |

### Made to be safe
- Nothing is deleted without a window that shows the items, the number of files and the total size.
- Deleted files go to the **Recycle Bin**. On drives without one, a second red warning must be ticked first.
- Windows, Program Files, start-up files and your own profile folders need an extra tick.
- Temp and similar folders are emptied, never removed.
- OneDrive files that are only in the cloud are never opened, so nothing is downloaded.
- Links are shown but never followed, so nothing is counted twice and a link's target is never touched.
- Every deletion is written to a log beside the settings.

### Make it yours
Dark, light or as Windows; tinted, clear or solid glass; roomy or compact rows; Greek or English. The glass effect needs Windows 11 22H2 or later; elsewhere the window is solid.

![DiskScope in Greek, light](pictures/light-greek.png)

## Keys

| Key | Does |
|---|---|
| Ctrl+F | search |
| Arrows | move in the list, open and close folders |
| Enter | same as a double-click |
| Backspace | one level up |
| Delete | delete, after asking |

## Command line

```
diskscope.exe D:\Photos          open and scan a folder
diskscope.exe --report C:\       print the totals and exit
```

## Good to know
- Settings stay beside the program when its folder can be written to, so it works from a USB stick. Otherwise they go to `%APPDATA%\DiskScope`.
- Folders that Windows does not let you read are skipped and counted behind a warning sign.
- A file with several names (hard links) is counted once for each name, as Explorer does.

## Licence

DiskScope is free to use; the source code is not published. See [LICENSE](LICENSE), and [Licenses.txt](Licenses.txt) for the open-source parts inside it.

---

# DiskScope (Ελληνικά)

Γρήγορος, ασφαλής, φορητός αναλυτής χώρου δίσκου, σύγχρονη αντικατάσταση του WinDirStat.
Ένα μικρό `diskscope.exe`, χωρίς εγκατάσταση και χωρίς δικαιώματα διαχειριστή.

## Τι κάνει

- **Σάρωση** δίσκου ή φακέλου με όλους τους πυρήνες, με πρόοδο σε πραγματικό χρόνο και κουμπί Διακοπή.
- **Διάταξη όπως το WinDirStat**: δέντρο φακέλων πάνω αριστερά, λίστα επεκτάσεων πάνω δεξιά, χάρτης κάτω.
- **Δέντρο φακέλων** με μπάρες αναλογίας (χρώμα ανά επίπεδο), %, χώρο στον δίσκο, μέγεθος, αρχεία, τελευταία αλλαγή.
- **Χάρτης (treemap)** στην κλασική εμφάνιση του WinDirStat: «μαξιλαράκια» με φωτισμό και χρώμα ανά επέκταση
  (η επέκταση με τα περισσότερα bytes μπλε, μετά κόκκινο, πράσινο, κίτρινο…). Κλικ = επιλογή, διπλό κλικ = ένα
  επίπεδο μέσα, γραμμή διαδρομής ή ⬆ / Backspace = πάνω. Το ⋯ (ή οι Ρυθμίσεις) αλλάζει σε πλαίσια με ονόματα ή χρώματα ανά τύπο.
- **Λίστα επεκτάσεων** με χρώμα και την περιγραφή των Windows· κλικ για περίγραμμα των αρχείων της στον χάρτη.
- **Μεγαλύτερα αρχεία**: τα 1000 μεγαλύτερα αρχεία.
- **Αναζήτηση**: `*.iso`, `>1g`, `<10m`, `older:365`, `newer:7`, `ext:mp4`, `dir:`, `!όρος`.
- **Προτάσεις καθαρισμού**: γνωστά cache και φάκελοι που ξαναφτιάχνονται, με εξήγηση και επίπεδο κινδύνου.
  Τίποτα δεν επιλέγεται αυτόματα.
- **Διπλότυπα**: αρχεία με ακριβώς ίδιο περιεχόμενο. Σε κάθε ομάδα μένει πάντα τουλάχιστον ένα αντίγραφο.
  Το σήμα της αλυσίδας δείχνει αντίγραφα με κι άλλα ονόματα (hard links): μόνα τους δεν ελευθερώνουν χώρο.
- Διακόπτης **Μέγεθος / Στον δίσκο**, δεξί κλικ για Άνοιγμα, Εμφάνιση στον φάκελο, Αντιγραφή διαδρομής, Διαγραφή.
- Ίδιο «γυάλινο» παράθυρο με το Kouti και το TorrentZ. Στις Ρυθμίσεις: σκούρα / φωτεινή εμφάνιση, γυαλί με
  χρώμα / διαφανές / συμπαγές, άνετες / πυκνές γραμμές, Ελληνικά / English. Το εφέ γυαλιού θέλει Windows 11 22H2
  ή νεότερα· αλλού το παράθυρο είναι συμπαγές.

## Ασφάλεια

- Καμία διαγραφή χωρίς παράθυρο επιβεβαίωσης με τα στοιχεία, το πλήθος και το συνολικό μέγεθος.
- Στους κανονικούς δίσκους όλα πάνε στον **Κάδο Ανακύκλωσης**· αν τα Windows θα έπρεπε να διαγράψουν
  οριστικά (π.χ. πολύ μεγάλο αρχείο), ρωτούν πρώτα τα ίδια.
- Σε δίσκους χωρίς Κάδο (USB, δίσκοι δικτύου) η οριστική διαγραφή θέλει δεύτερη, κόκκινη επιβεβαίωση
  και τσεκάρισμα «Καταλαβαίνω ότι δεν αναιρείται».
- Θέσεις συστήματος (ρίζα δίσκου, αρχεία εκκίνησης, Windows, Program Files, ProgramData, φάκελος χρήστη, AppData)
  θέλουν επιπλέον τσεκάρισμα.
- Στον Temp και σε παρόμοιους φακέλους των προτάσεων διαγράφεται μόνο το περιεχόμενο· ο φάκελος μένει.
- Το «Άκυρο» όσο τα Windows διαγράφουν σταματά όλα όσα απομένουν.
- Τα αρχεία OneDrive «μόνο στο cloud» δεν ανοίγονται ποτέ, άρα δεν κατεβαίνουν.
- Οι σύνδεσμοι (junctions/symlinks) δεν ακολουθούνται ποτέ.
- Κάθε διαγραφή καταγράφεται στο `diskscope-deletions.log`.

## Χρήση

Διπλό κλικ στο `diskscope.exe`, επιλέξτε δίσκο (ή 📂 για φάκελο) και πατήστε **Σάρωση**.
Πλήκτρα: `Ctrl+F` αναζήτηση · βελάκια για κίνηση στη λίστα που φαίνεται · `Enter` ό,τι και το διπλό κλικ · `Backspace` έξω ·
`Delete` διαγραφή (με επιβεβαίωση).

Οι ρυθμίσεις αποθηκεύονται δίπλα στο exe (φορητή χρήση, π.χ. σε USB), αλλιώς στο `%APPDATA%\DiskScope`.

Τα hard links μετριούνται μία φορά ανά διαδρομή, όπως στην Εξερεύνηση και στο PowerShell.
