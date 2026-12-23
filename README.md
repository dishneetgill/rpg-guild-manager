# RPG Guild Manager

**A database app for managing heroes, guilds and quests, built with Python and SQLite.**

## What it is

RPG Guild Manager is a command-line program I built for COMP 320 (Database Technologies) at Capilano University. It stores a fictional role-playing game world in a SQLite database and lets you manage it through a numbered menu.

The project shows how to design a relational database and build a working app on top of it: creating, reading, updating, deleting and searching records, while keeping the data valid.

## What it does

- **Create, read, update and delete** guilds, heroes, quests, quest stages and quest log records.
- **Search** for heroes by name or class, and for quests by words in their title or description.
- **Check every input** before saving it, so the database never gets bad data.
- **Loads sample data automatically** the first time it runs: 3 guilds, 8 heroes, 5 quests, 14 quest stages and 8 quest log entries.

## Database design

The database has five tables:

| Table | What it stores | Type |
|---|---|---|
| `guilds` | Guild names and mottos | Strong entity |
| `heroes` | Hero names, classes, levels, XP and guild | Strong entity |
| `quests` | Quest titles, descriptions and rewards | Strong entity |
| `quest_stages` | The stages and enemies of each quest | Weak entity |
| `quest_log` | Which heroes accepted or completed which quests | Link table (many-to-many) |

**How the tables connect:**

- **One guild has many heroes.** A hero can belong to one guild, or to none.
- **One quest has many stages.** `quest_stages` is a weak entity: stage numbers repeat across quests (every quest has a stage 1), so a stage is identified by its quest **and** its stage number together (a composite primary key).
- **Heroes and quests have a many-to-many relationship.** One hero can take many quests, and one quest can be taken by many heroes. The `quest_log` table connects them.

**Database rules used:** PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE and DEFAULT.

```mermaid
erDiagram
    guilds |o--o{ heroes : "has members"
    quests ||--o{ quest_stages : "is split into"
    heroes ||--o{ quest_log : "takes"
    quests ||--o{ quest_log : "is taken in"

    guilds {
        int guild_id PK
        text name UK
        text motto
    }
    heroes {
        int hero_id PK
        text name UK
        text hero_class
        int level
        int xp
        int guild_id FK
    }
    quests {
        int quest_id PK
        text title UK
        text description
        int min_level
        int xp_reward
        int gold_reward
    }
    quest_stages {
        int quest_id PK, FK
        int stage_no PK
        text title
        text enemy
        int difficulty
    }
    quest_log {
        int hero_id PK, FK
        int quest_id PK, FK
        text status
    }
```

PK = primary key, FK = foreign key, UK = unique. The original diagram is in [erd.pdf](erd.pdf).

## Keeping the data valid

The program checks for common mistakes before saving anything:

- Names cannot be empty.
- Numbers must be within the allowed range.
- Duplicate names are not allowed.
- An ID you enter must already exist in the database.
- Hero classes and quest statuses must be valid options.
- A hero can't accept a quest above their level, or the same quest twice.

Deleting is handled carefully too, so no record is left pointing to something that no longer exists. When a guild is deleted, its heroes stay in the database but no longer belong to any guild. When a hero or a quest is deleted, its quest log entries (and a quest's stages) are removed first.

## How to run it

You only need **Python 3**. Nothing else to install, because SQLite comes built into Python.

1. Click the green **Code** button, then **Download ZIP**, and unzip it.
2. Open a terminal in the folder and run:

   ```
   python app.py
   ```

   On a Mac, you may need to type `python3` instead.

3. Choose an option from the menu by typing its number.

To start over with fresh sample data, delete `guild.db` and run the program again.

## Testing

I tested every feature through the menus: adding, viewing, updating, deleting and searching records. I also tested what happens with bad input, such as an empty name, a number out of range, an ID that doesn't exist, or a duplicate name.

## What I learned

- How to design related tables using primary keys, foreign keys and composite keys.
- When an entity is weak, and how a link table handles a many-to-many relationship.
- How to keep data valid with both database rules and checks in the code.

## Built with

Python 3 and SQLite.

## AI acknowledgement

I used ChatGPT to help create the sample data, plan the relationships between the tables and write parts of the Python code.

## Author

Dishneet Gill, Bachelor of Science student (computational science), Capilano University. Built for COMP 320, starting from a project template by my instructor, Jason Madar.
