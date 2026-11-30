# FACE-ROO

## Project Overview

FACE-ROO is a Java-based desktop word-guessing game inspired by the classic Hangaroo game. Players must guess hidden phrases by selecting letters before reaching the maximum number of incorrect guesses.

The game combines traditional phrase-guessing mechanics with additional features such as Face Studio, Two-Player Mode, animated characters, sound effects, scoring, streaks, and bonus rounds.

Developed as a Java programming project, FACE-ROO demonstrates the use of Object-Oriented Programming, graphical user interface development, event handling, data structures, and multimedia integration.

## Project Objectives

- Develop an interactive desktop word-guessing game using Java.
- Apply Object-Oriented Programming concepts.
- Implement game mechanics, scoring, and progression.
- Use Java data structures to organize game information.
- Improve the gameplay experience through animations, audio, and customization.
- Develop practical skills in Java Swing and desktop application development.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java 25 | Main programming language |
| Java Swing | Graphical user interface |
| Java AWT | Graphics and event handling |
| Java2D | Custom graphics and animations |
| Java Sound API | Sound effects and background music |
| ImageIO | Image loading and processing |
| Maven | Project management and build automation |
| NetBeans | Primary development environment |

## Game Features

### 1. Phrase-Guessing Gameplay
- Guess hidden phrases by selecting letters from A to Z.
- Use keyboard input or onscreen alphabet buttons.
- Correct consonants earn points.
- Vowels are free to guess, but incorrect vowels deduct points.
- Players can make up to four incorrect guesses before losing.
- Successfully solving a phrase advances the game.

### 2. Multiple Phrase Categories

The game includes seven phrase categories:

- Animals
- Food & Drinks
- Movies & Entertainment
- Technology
- Countries & Places
- Sports
- Filipino Memes

Players can choose a category or use the Random category option.

### 3. Scoring and Streak System
- Correct consonants award 10 points.
- Incorrect vowels deduct 5 points.
- Hints cost 25 points.
- Consecutive victories increase the score multiplier.
- The multiplier can reach up to 4.0x.
- Completing a phrase gives an additional reward based on remaining strikes and the current multiplier.

### 4. Hint System

Players can spend 25 points to reveal an available letter when they need assistance solving a phrase.

### 5. Bonus Rounds

After completing five regular rounds, players enter Bonus Mode and can continue guessing phrases.

### 6. Two-Player Mode

Two-Player Mode allows two people to play on the same computer.

- Player 1 enters a custom secret phrase.
- Player 2 attempts to guess the hidden phrase.
- The regular guessing mechanics and strike rules apply.

This is a local two-player feature and does not require an internet connection.

### 7. Face Studio

Face Studio allows players to customize the kangaroo character using their own photos.

Features include:
- Importing JPG, JPEG, PNG, GIF, and BMP images.
- Manually tracing a face using mouse clicks.
- Undoing tracing points.
- Using an adjustable oval crop.
- Moving and resizing the crop area.
- Adjusting the image's scale and rotation.
- Previewing the customized face.

The customization applies during the current game session.

### 8. Animated Kangaroo Character

The kangaroo is the main character of FACE-ROO. It features:
- Animated movements and reactions.
- Different expressions depending on gameplay events.
- Speech bubbles and humorous messages.
- Visual effects during victories and defeats.
- Unlockable hats and character decorations.

### 9. Sound Effects and Background Music

The game uses the Java Sound API for audio features.

- Sound effects for clicks and gameplay interactions.
- Audio feedback for correct and incorrect guesses.
- Sounds for hints, victories, and defeats.
- Background music with a built-in chiptune fallback.
- Sound toggle using the M key.

An optional external `music.wav` file can be used for background music.

### 10. Pause and Game Options

The in-game popup menu provides access to:
- Face Studio
- New Game
- Two-Player Mode
- Phrase Categories
- Pause
- Sound and Music Settings
- How to Play
- Quit

## Game Controls

| Key / Input | Function |
|---|---|
| A–Z | Guess a letter |
| Mouse Click | Select onscreen letters and buttons |
| SPACE / ENTER | Continue after solving a phrase or restart after losing |
| ESC | Pause or resume |
| M | Toggle sound and music |
| CTRL + N | Start a new game |
| Left Mouse Click (Face Studio) | Add a tracing point |
| Right Mouse Click (Face Studio) | Undo a tracing point |
| BACKSPACE (Face Studio) | Undo a tracing point |

## Object-Oriented Programming Implementation

The project uses multiple classes to organize the game's functionality.

### Main Classes

| Class | Responsibility |
|---|---|
| `Hangaroo` | Main application class that initializes the game window. |
| `GamePanel` | Manages gameplay, scoring, user input, game progression, and rendering. |
| `SoundFX` | Handles gameplay sound effects. |
| `Music` | Manages background music playback. |
| `Phrases` | Organizes phrase categories and provides random phrases. |
| `Btn` | Represents interactive game buttons. |
| `Pop` | Handles floating visual effects and score indicators. |
| `Kangaroo` | Handles the character's appearance, animations, and reactions. |
| `HowToDialog` | Displays the instructions and game rules. |
| `RuleRow` | Represents individual instruction sections. |
| `FaceStudio` | Handles photo importing, face tracing, cropping, and customization. |
| `TracePanel` | Handles mouse interaction and face-tracing operations. |
| `FitPanel` | Displays and fits the customized face. |

### OOP Concepts Applied

**Encapsulation**

Classes organize related data and methods. Private fields and methods help control access to internal information.

**Inheritance**

The project uses inheritance through Java Swing components. Examples include:

- `Hangaroo` extends `JFrame`.
- `GamePanel` extends `JPanel`.
- `HowToDialog` extends `JDialog`.
- `FaceStudio` extends `JDialog`.
- `RuleRow` extends `JPanel`.

**Polymorphism**

Method overriding is used in Swing components, particularly through methods such as `paintComponent()` for custom graphics rendering.

**Abstraction**

Different classes handle specific responsibilities, including audio management, phrase selection, character rendering, and gameplay.

## Data Structures Used

The project uses Java collections and arrays to organize game information.

| Data Structure | Purpose |
|---|---|
| `ArrayList` | Stores dynamic collections such as visual effects, phrase lists, and tracing points. |
| `HashSet` | Tracks guessed letters and prevents duplicate guesses. |
| `LinkedHashMap` | Organizes phrase categories and their corresponding phrase arrays. |
| Arrays | Store phrase collections and other fixed-size information. |
| `List` | Provides list-based access to collections. |
| `Map` | Manages category-to-phrase relationships. |
| `Set` | Manages unique guessed letters. |

## File Handling and Resource Management

The current project uses file-related functionality for loading external resources.

### Image Handling
- `JFileChooser` allows players to select an image from their computer.
- `ImageIO` reads supported image files.
- `BufferedImage` processes and stores image data.
- `ImageIcon` provides an alternative image-loading method.

### Background Music
- The application checks for an optional `music.wav` file.
- If the external music file is unavailable, the game uses its built-in chiptune music.

**Implementation Note:** The current source code supports loading images and music files. It does not yet implement persistent saving and loading of player scores, high scores, or game progress.

## Game States and Gameplay Flow

The game includes the following gameplay conditions:

- **Instructions:** Displays the How to Play dialog when the application starts.
- **Playing:** Allows players to guess letters and solve phrases.
- **Paused:** Temporarily pauses gameplay and displays available options.
- **Solved:** Displays the result after successfully completing a phrase.
- **Game Over:** Displays the result after reaching four incorrect guesses.

The application opens directly into the gameplay interface with the How to Play dialog displayed first. Additional options are accessible through the in-game popup menu.

## Installation and Execution

### Requirements

- Java Development Kit (JDK) 25 or a compatible runtime.
- Apache Maven for building the source project.
- NetBeans IDE or Visual Studio Code.

### Option 1: Run Using NetBeans

1. Open NetBeans.
2. Select **File → Open Project**.
3. Locate and open the FACE-ROO project folder.
4. Wait for Maven to load the project.
5. Right-click the project and select **Run**.

### Option 2: Run Using Visual Studio Code

1. Open Visual Studio Code.
2. Select **File → Open Folder**.
3. Open the FACE-ROO project folder.
4. Make sure the Java extensions are installed.
5. Open `Hangaroo.java`.
6. Run the application using the Run option above the `main()` method.

### Option 3: Build and Run Using Maven

Open the terminal in the project directory.

Build the project:

```bash
mvn clean package
```

Run the generated JAR:

```bash
java -jar target/hangaroo-1.0-SNAPSHOT.jar
```

### Option 4: Run the Submitted JAR

If you already have the compiled `Hangaroo.jar`, open its folder in the terminal and execute:

```bash
java -jar Hangaroo.jar
```

A compatible Java runtime must be installed.

## Testing and Debugging

The following areas should be checked during testing:

- Letter guessing and phrase completion.
- Correct and incorrect guess handling.
- Score calculation and multiplier progression.
- Hint usage and point deduction.
- Four-strike Game Over condition.
- Bonus round progression.
- Two-Player Mode.
- Face Studio image importing and tracing.
- Sound effects and background music.
- Pause, resume, and new game controls.

## Known Limitations

- Player scores and game progress are not permanently saved between sessions.
- Face Studio customization is temporary and applies to the current game session.
- Two-Player Mode requires both players to use the same computer.
- The application does not have a separate full-screen main menu state.
- Background music can use an optional external `music.wav` file or the built-in chiptune fallback.

## Team Members and Contributions

### Member 1: Rodelito Linatoc Jr.

- Developed the main game mechanics and gameplay logic.
- Implemented the scoring system, streaks, multipliers, strikes, and bonus rounds.
- Developed the game interface and visual effects.
- Implemented keyboard and mouse controls.
- Integrated sound effects and background music.
- Implemented game states such as gameplay, pause, and game over.

### Member 2: Gabriel Monterozo

- Developed additional game features, including Two-Player Mode and Face Studio.
- Implemented phrase categories, hints, and game customization.
- Assisted with the graphical interface and character animations.
- Tested gameplay mechanics and identified bugs.
- Assisted in debugging, improving usability, and polishing the game.
- Prepared project documentation and presentation materials.

### Collaborative Contributions

Both members contributed to the planning, development, testing, and improvement of FACE-ROO. They collaborated on feature ideas, programming improvements, troubleshooting, and preparation of the final project presentation.

## Conclusion

FACE-ROO demonstrates the application of Java programming concepts through an interactive desktop word-guessing game. By combining classic phrase-guessing mechanics with additional features such as Face Studio, Two-Player Mode, animated characters, sound effects, and bonus rounds, the project provides a more engaging gaming experience.

The development of this project also provides practical experience in Object-Oriented Programming, graphical user interface development, event handling, Java data structures, and multimedia integration.

---
