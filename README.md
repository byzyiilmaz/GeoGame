
<p align="center">
  <img src="logo.png" alt="Alevle Yarış Logo" width="180">
</p>

<p align="center">
  <a href="https://byzyiilmaz.github.io/GeoGame/">
    🔥 <strong>PLAY THE GAME – Race Against the Flames</strong>
  </a>
</p>

# 🔥 Race Against the Flames | Wildfire Response in Türkiye

## 1. Project Description

**Race Against the Flames** is an interactive web-based GeoGame that focuses on forest fires and wildfire response in Türkiye. The game aims to raise awareness about forest fires by allowing players to experience the challenges of controlling fire spread in different geographical locations.

Players take on the role of a wildfire response team and try to extinguish fires before they spread across protected natural areas. They must manage limited resources, consider wind conditions, and complete missions within a given time.

The game combines web mapping technologies with a grid-based fire simulation to create an educational and interactive experience.

## 2. Game Requirements

The main objective is to extinguish all active fires in each mission before the time runs out.

Players must:

- Monitor the fire spread on the map.
- Use limited water resources effectively.
- Create firebreaks to prevent the fire from spreading.
- Consider wind direction and speed.
- Complete missions within the given time.
- Achieve the highest possible score while preserving lives.

The game becomes more challenging as players progress through the missions.

## 3. Game Progression

The game consists of six missions located in different parts of Türkiye. Each mission has its own difficulty level, geographical setting, wind conditions, and fire spread parameters.

| Mission | Location | Difficulty |
|---|---|---|
| 1 | Antalya – Güllük Dağı (Termessos) National Park | Easy |
| 2 | Muğla – Marmaris National Park | Medium |
| 3 | İzmir – Dilek Peninsula–Büyük Menderes Delta National Park | Medium |
| 4 | Çanakkale – Kazdağı National Park | Hard |
| 5 | Adana – Karatepe-Aslantaş National Park | Expert |
| 6 | Ankara – Hacettepe Beytepe Campus | Bonus |

The missions are unlocked progressively. Completing a mission allows the player to advance to the next one.

## 4. Number of Tasks and Lives

The game contains **six missions** in total.

Players start with **three lives**. A life is lost when a mission fails or when the player leaves an active mission before completing it.

When all lives are lost, the player cannot continue playing with the same remaining lives.

## 5. How to Play

Players can use two main tools to control the fire:

- **Water:** Used to extinguish active fire areas. Water resources are limited in each mission.
- **Firebreak:** Creates a barrier on the map to prevent or reduce the spread of fire. Players can use a limited number of firebreaks.

Players must choose the right time and location to use these tools. Effective resource management is essential for completing missions successfully.

## 6. Scoring System

The score is calculated according to the player's performance during each mission.

The scoring system considers:

- Points earned during firefighting activities.
- Remaining time.
- Successful completion of the mission.
- Mission performance and efficiency.

A successful mission provides an additional **500-point bonus**. Remaining time also contributes to the final score.

The game rewards players who extinguish fires efficiently and complete missions quickly.

## 7. High-Score Mechanism

The game keeps track of the player's best score for each mission and the total accumulated score.

Player information and progress are stored using the browser's `localStorage`. This allows the game to remember the player's name, unlocked missions, completed missions, best scores, and total score between visits.

## 8. Star Rating System

At the end of a successful mission, players receive between one and three stars depending on their performance.

The star criteria are:

- **3 stars:** More than 45 seconds remaining and an efficiency rate above 70%.
- **2 stars:** More than 15 seconds remaining.
- **1 star:** Successful completion without meeting the higher star criteria.

Failed missions receive no stars.

## 9. Temporal Component

Time is an important part of the gameplay. Each mission has a countdown timer, and players must extinguish the fire before the time runs out.

Mission durations range from **115 to 125 seconds**, depending on the difficulty level.

Fire spread is updated periodically during the game. Wind speed, wind direction, and mission-specific spread parameters affect how quickly the fire expands.

These time-based and environmental conditions require players to make decisions quickly and manage their resources carefully.

## 10. JavaScript Libraries and Technologies

The project uses the following technologies:

- **HTML5:** Provides the structure of the game interface.
- **CSS3:** Handles the visual design, layout, and responsive styling.
- **JavaScript:** Controls the game logic, fire simulation, interactions, and scoring system.
- **Leaflet 1.9.4:** Used for interactive maps and gameplay map interactions.
- **OpenLayers 10.6.1:** Used for the analysis map displayed at the end of a mission.
- **localStorage:** Stores player information and game progress in the browser.

## 11. Event Handlers

Three different JavaScript event handlers are implemented in the project:

**1. Click Event**

```javascript
m.marker.on("click", () => selectMission(m.id));
```

This event allows the player to select a mission by clicking on its map marker.

**2. Mousemove Event**

```javascript
gameMap.on("mousemove", onMapMove);
```

This event detects mouse movement over the game map. It is used to update the water tool preview according to the cursor position.

**3. Keydown Event**

```javascript
$("playerNameInput").addEventListener("keydown", e => {
    if (e.key === "Enter") savePlayerName();
    if (e.key === "Escape") {
        // Close the name dialog
    }
});
```

This event allows the player to use the Enter and Escape keys while interacting with the player name dialog.

## 12. Use of Closures

Closures are used in the project through JavaScript's lexical scope mechanism.

For example, inside the `startMission()` function, the grid size is defined as:

```javascript
const N = 64;
const idx = (x, y) => y * N + x;
```

The `idx` function accesses the variable `N` from its outer lexical scope. This is an example of a closure because the inner function retains access to variables defined in its surrounding scope.

This approach is used to convert two-dimensional grid coordinates into a one-dimensional array index.

## 13. DOM Interaction

The Document Object Model (DOM) is used to update the game interface dynamically.

A helper function is defined to access HTML elements:

```javascript
const $ = id => document.getElementById(id);
```

For example, the score display can be updated with:

```javascript
$("score").textContent = game.score;
```

The project also uses DOM methods such as `classList`, `innerHTML`, and `addEventListener` to update interface elements, display notifications, manage overlays, and respond to player actions.

## 14. Open Data and Geographic Sources

The project uses publicly available map services to provide geographical context.

- **Esri World Imagery:** Used as the satellite imagery basemap in the Leaflet maps.
- **OpenStreetMap (OSM):** Used as the basemap for the OpenLayers analysis map.

The geographical locations and mission parameters are defined within the project code. The fire spread itself is simulated for gameplay purposes and does not represent real-time wildfire monitoring.

## 15. Project File Structure

The project consists of the following files:

```text
GeoGame/
│
├── index.html
├── style.css
├── script.js
├── logo.png
└── README.md
```

- **index.html:** Contains the HTML structure of the game interface.
- **style.css:** Contains the visual design and responsive page layout.
- **script.js:** Contains the game logic, map interactions, fire simulation, and scoring system.
- **logo.png:** Contains the project logo.
- **README.md:** Provides information and documentation about the project.

## 16. How to Run the Project Locally

To run the project on your computer:

1. Clone or download the GitHub repository.
2. Open the project folder.
3. Open the `index.html` file in a web browser.
4. Make sure you have an internet connection because map libraries and map tiles are loaded from external sources.

The project does not require a separate backend server.

## 17. Deployment

The project is published as a web application using **GitHub Pages**.

GitHub Pages hosts the project directly from the repository, allowing users to access and play the game through a web browser without installing additional software.

**Live Game:**

https://byzyiilmaz.github.io/GeoGame/

## 18. Use of Artificial Intelligence

**ChatGPT** was used as an artificial intelligence tool during the development of this project. The idea, purpose, and game concept were determined by me, while AI was used as an assistant during coding, debugging, and learning JavaScript concepts.

### Support Received from AI

- Assistance with writing and organizing HTML, CSS, and JavaScript code.
- Help with integrating Leaflet and OpenLayers libraries into the project.
- Assistance with coding map interactions and the fire spread simulation.
- Identifying coding errors and evaluating possible solutions.
- Learning JavaScript concepts such as event handlers, closures, lexical scope, and DOM manipulation through examples.

### My Contributions

- The main idea, purpose, and educational objective of the game (raising awareness about forest fires) were determined by me.
- The locations and difficulty order of the missions were selected.
- Game parameters such as wind, time limits, and resource quantities were adjusted, and the game balance was tested and improved.
- The scoring system, lives mechanism, and star criteria were designed.
- The game was tested, encountered errors were fixed, and the project was published on GitHub Pages.
- Code and suggestions provided by AI were evaluated and adapted according to the needs of the project.

## 19. Conclusion

Race Against the Flames combines web mapping technologies and game mechanics to create an interactive experience about wildfire response.

The project provides an opportunity to explore how geographical information, environmental conditions, and limited resources can influence wildfire management decisions.

Through this project, practical experience was gained in web development, JavaScript programming, interactive mapping, and the use of Leaflet and OpenLayers.
