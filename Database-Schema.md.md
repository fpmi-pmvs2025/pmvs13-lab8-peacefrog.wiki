# Database Schema

## Overview
Room database for storing car data and high scores.

## Database Structure
```
+-----------------+--------------------+
|      CARS       |                    |
+-----------------+--------------------+
| string  id (PK) | Unique car ID      |
| string  brand   | Car brand name     |
| string  logoUrl | URL for car logo   |
+-----------------+--------------------+


+-------------------+--------------------+
|    HIGH_SCORES    |                    |
+-------------------+--------------------+
| integer id (PK)   | Unique high score ID |
| string  playerName| Player's name      |
| integer score     | Player's score     |
+-------------------+--------------------+
```

## Tables

### Cars Table
```kotlin
@Entity(tableName = "cars")
data class Car(
    @PrimaryKey val id: Int,
    val brand: String,
    val logoUrl: String
)
```

### High Scores Table
```kotlin
@Entity(tableName = "high_scores")
data class HighScore(
    @PrimaryKey(autoGenerate = true) val id: Int,
    val playerName: String,
    val score: Int
)
```

## SQL Schema
```sql
-- Cars Table
CREATE TABLE cars (
    id INTEGER PRIMARY KEY,
    brand TEXT NOT NULL,
    logo_url TEXT NOT NULL
);

-- High Scores Table
CREATE TABLE high_scores (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    player_name TEXT NOT NULL,
    score INTEGER NOT NULL
);
``` 