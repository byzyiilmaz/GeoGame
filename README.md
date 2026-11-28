
# Race Against the Flames

### Wildfire Response in Türkiye

[**🔥 PLAY THE GAME – Race Against the Flames**](https://byzyiilmaz.github.io/GeoGame/)

## 1. Project Description

Race Against the Flames is an interactive Web GIS game developed to raise awareness about forest fires and the importance of protecting natural areas in Türkiye.

Players take on the role of a wildfire response coordinator and try to protect forests and national parks from spreading wildfires. The game combines geographic information systems, interactive maps, and JavaScript-based gameplay mechanics.

The project uses Leaflet for the mission and gameplay maps and OpenLayers for post-game spatial analysis. Players must use their limited resources effectively, manage time, and prevent the fire from reaching protected areas.

## 2. Game Requirements

- A total of six missions with different locations and difficulty levels.
- Each mission has a specific time limit and limited resources.
- Players must protect forests and national parks by controlling the spread of wildfires.
- Water intervention and firebreak tools are available to fight the fire.
- Players have three lives throughout the game.
- The interface supports both Turkish and English.

## 3. Game Progression and Missions

The game consists of six missions located in different parts of Türkiye. Each mission has its own geographic setting, difficulty level, and time limit.

| **Mission** | **Location** | **Protected Area** | **Difficulty** | **Duration** |
|---|---|---|---|---|
| 1 | Antalya | Güllük Dağı (Termessos) National Park | Easy | 125 seconds |
| 2 | Muğla | Marmaris National Park | Medium | 125 seconds |
| 3 | İzmir | Dilek Peninsula–Büyük Menderes Delta National Park | Medium | 125 seconds |
| 4 | Çanakkale | Kazdağı National Park | Hard | 120 seconds |
| 5 | Adana | Karatepe-Aslantaş National Park | Expert | 115 seconds |
| 6 | Ankara | Hacettepe Beytepe Campus | Bonus / Special Mission | 125 seconds |

Missions are unlocked progressively. Players must complete the previous mission to access the next one.

## 4. Tasks and Lives

The main objective is to prevent the wildfire from reaching the protected area.

Players have two main intervention tools:

- **Water Intervention:** Used to extinguish active fire cells.
- **Firebreak:** A line created by selecting two points on the map. It helps prevent the fire from spreading across the line.

Each mission provides a limited amount of water and two firebreaks. Players must decide when and where to use these resources.

Players start the game with three lives. Losing a mission or leaving an active mission results in losing one life.

## 5. How to Play

1. Open the game using the **PLAY THE GAME** link.
2. Enter the game and select an available mission from the Türkiye mission map.
3. Review the mission information, including the time limit, weather conditions, and available resources.
4. Start the mission and monitor the fire on the interactive map.
5. Select the water intervention tool to extinguish active fire cells.
6. Use the firebreak tool by selecting two points on the map to create a protective line.
7. Try to prevent the fire from reaching the protected area before time runs out.
8. Complete missions to unlock the next ones and improve your score.

The game also includes pause and resume controls.

## 6. Scoring and High Scores

The final score is calculated based on the player's performance during each mission.

The scoring system includes:

- **Game Score:** Points earned through in-game actions.
- **Remaining Time:** 12 points for each second remaining when the mission ends.
- **Mission Completion Bonus:** 500 points for successfully completing the mission.
- **Star Bonus:** 100 additional points for each star earned.

The star rating is determined by the remaining time and resource efficiency:

- **3 stars:** More than 45 seconds remaining and an efficiency value of at least 0.7.
- **2 stars:** More than 15 seconds remaining.
- **1 star:** Successful mission completion without meeting the higher star criteria.

The total mission score is calculated using the following formula:

`Total Score = Game Score + (Remaining Time × 12) + Completion Bonus + (Stars × 100)`

The completion bonus is 500 points for a successful mission and 0 otherwise.

## 7. High Score Mechanism

The game saves player progress using the browser's Local Storage.

The saved information includes:

- Player name
- Completed missions
- Unlocked missions
- Best score for each mission
- Remaining lives
- Total score information

The combined high score is calculated by adding the best scores achieved in each mission.

This allows players to return to the game without losing their saved progress.

## 8. Temporal Component and Fire Simulation

Time is an important part of the gameplay. Each mission has a specific time limit, ranging from 115 to 125 seconds.

The wildfire simulation updates every 1000 milliseconds (1 second). During the simulation, fire can spread from burning cells to neighboring forest cells.

Each mission defines a wind direction and speed. Wind direction is incorporated into the spread simulation, affecting the direction and probability of fire spreading to neighboring forest cells. Wind speed is displayed as an environmental indicator and used to classify the spread level in the HUD.

Players must monitor the fire continuously and use their resources before the fire reaches the protected area.

## 9. JavaScript Libraries and Technologies

The project was developed using the following technologies:

| **Technology** | **Purpose** |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling and visual design |
| JavaScript | Game logic and interactions |
| Leaflet 1.9.4 | Mission and gameplay maps |
| OpenLayers 10.6.1 | Post-game analysis map |
| Browser Local Storage | Saving player progress |

## 10. Geographic Data and Map Sources

The project uses interactive maps to represent mission locations, wildfire areas, and protected regions.

- **Esri Basemaps:** Used as the basemap source for the Leaflet mission and gameplay maps.
- **OpenStreetMap:** Used as the basemap source for the OpenLayers post-game analysis map.

The maps provide the geographic context needed to understand the mission areas and observe the effects of wildfire spread.

The wildfire spread and forest grid are generated procedurally using JavaScript for gameplay purposes. They do not represent real-time wildfire observations or an official forest inventory dataset.

## 11. Event Handlers

JavaScript event handlers are used to make the game interactive by responding to player actions on the maps.

### 1. Mission Marker Click Event

```javascript
m.marker.on("click", () => selectMission(m.id));
```

This event handler is attached to each mission marker on the Leaflet map. When the player clicks a marker, the `selectMission()` function is called with the corresponding mission ID. This allows the player to select a mission directly from the map.

### 2. Map Click Event

```javascript
gameMap.on("click", onMapClick);
```

This event handler listens for clicks on the game map and calls the `onMapClick()` function. Depending on the selected response tool, the player can use water to extinguish active fire cells or select two points to create a firebreak.

### 3. Map Mouse Movement Event

```javascript
gameMap.on("mousemove", onMapMove);
```

This event handler detects mouse movement over the game map and calls the `onMapMove()` function. When the water tool is selected, a circular preview follows the cursor to show the approximate intervention area before the player clicks the map.

These event handlers connect player actions to mission selection, firefighting operations, and visual feedback on the interactive map.

## 12. Closures

A closure occurs when an inner function remembers and accesses variables from its outer function's scope, even after the outer function has finished executing.

In this project, the `idx` function inside `startMission()` is an example of a closure:

```javascript
const N = 64;
const idx = (x, y) => y * N + x;
```

The `idx` function uses the variable `N`, which is declared in the surrounding `startMission()` function. Since the inner function retains access to this variable through its lexical scope, it demonstrates the closure concept.

The function converts two-dimensional grid coordinates `(x, y)` into a one-dimensional array index.

## 13. DOM Interaction

The Document Object Model (DOM) is used to dynamically update the game's interface.

JavaScript accesses and modifies HTML elements to display information such as:

- Remaining time
- Player score
- Available water resources
- Remaining firebreaks
- Number of lives
- Mission results and notifications

For example, the following function is used to access an HTML element by its ID:

```javascript
const $ = id => document.getElementById(id);
```

This makes it easier to update the interface during gameplay.

## 14. Project Structure

The project files are organized as follows:

```text
GeoGame/
│
├── index.html
├── style.css
├── script.js
├── logo.png
└── README.md
```

- `index.html`: Main structure of the game.
- `style.css`: Visual design and layout.
- `script.js`: Game mechanics, map interactions, and fire simulation.
- `logo.png`: Project logo.
- `README.md`: Project documentation.

## 15. Running Locally

To run the project locally:

1. Download or clone the project repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` using a local development server, such as the Live Server extension.
4. The game will open in your web browser.

An active internet connection is required to load the external map tiles and libraries.

## 16. Deployment

The project is hosted using GitHub Pages.

The repository is connected to GitHub Pages, allowing the game to be accessed directly through a web browser without requiring a local installation.

The published version is available through the **PLAY THE GAME** link at the top of this README.

## 17. Use of Artificial Intelligence

**ChatGPT** was used as an artificial intelligence tool during the development of this project. The idea, purpose, and game concept were determined by me, while AI was used as an assistant during coding, debugging, and learning JavaScript concepts.

### Support Received from AI

- Assistance with writing and organizing HTML, CSS, and JavaScript code.
- Help with integrating Leaflet and OpenLayers libraries into the project.
- Assistance with coding map interactions and the fire spread simulation.
- Identifying coding errors and evaluating possible solutions.
- Learning JavaScript concepts such as event handlers, closures, lexical scope, and DOM manipulation through examples.

### What I Learned

During this project, I learned how JavaScript event handlers connect user actions to game functions. I understood how Leaflet events, such as `click` and `mousemove`, allow users to interact with map elements. I also learned how closures work by accessing variables from their surrounding scope, and how DOM manipulation allows the game interface to be updated dynamically. These concepts helped me understand how interactive web applications work.

### My Contributions

- The main idea, purpose, and educational objective of the game (raising awareness about forest fires) were determined by me.
- The locations and difficulty order of the missions were selected.
- Game parameters such as wind, time limits, and resource quantities were adjusted, and the game balance was tested and improved.
- The scoring system, lives mechanism, and star criteria were designed.
- The game was tested, encountered errors were fixed, and the project was published on GitHub Pages.
- Code and suggestions provided by AI were evaluated and adapted according to the needs of the project.

## 18. Conclusion

Race Against the Flames combines Web GIS technologies with an interactive wildfire response game.

By using geographic information, fire spread simulation, and resource management mechanics, the project aims to raise awareness about the risks of forest fires and the importance of protecting natural areas.

The project demonstrates how web mapping technologies and JavaScript can be used to create an interactive and educational GIS application.
