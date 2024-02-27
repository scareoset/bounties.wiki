# bounties Game Design Document

Document outline based on Michael Seller’s [Game Design Concept and Pitch Template document](https://drive.google.com/file/d/1-yiF2Pq-OgJaTXsMAQbIckoDzGINz26O/view) and [Detailed Game Design Documentation Template document](https://drive.google.com/file/d/17-51Uwxqle3DZVleir6OhDlWA_aerw5g/view).

## High Level Concept/Design

### Concept Statement

> The game in a tweet: one or two sentences at most that say what the game is and why it’s fun.

*bounties* is a daily game where players must complete a **bounty** in order to earn points. The longer bounties runs, the more complex the systems involved will get and the more lore will be revealed.

### Genre(s)

> Single genre is clearer but often less interesting. Genre combinations can be risky. Beware of ‘tired’ genres.

*bounties* fits into multiple existing game genres:
* Daily
  * *bounties* will have new content every day.
  * This content will be procedurally generated, not hard-coded.
* Simulation
  * *bounties* will be, at its core, a simulation of an economy.
  * The longer the game runs, the more complicated the economies and underlying systems will become.
* Interactive narrative
  * *bounties* is a narrative experience that demands user interaction.
  * The less engaged a player is, the less of the systems and narrative they see.
* Incremental
  * *bounties* will have an unfolding complexity.
  * Every two weeks, a new **season** will start.
    * Each season introduces a new rule, system,  or game mechanic. 
    * At the end of a season, players collectively vote on whether or not the new {rule|system|mechanic} will be permanently implemented.
  * Seasons will represent major narrative chunks.

### Target Audience

> Motivations and relevant interests; potentially age, gender, etc.; and the desired ESRB rating for the game

*bounties* aims to be a small daily game that people check in on as part of their routine. The ideal player is interested in casual play, is curious and enjoys learning more about niche topics, and will share their progress with their friends. As a web-based game, bounties does not have a desired ESRB rating (but would generally fit into the T rating, maybe M for language).

### Unique Selling Point

> Critically important. What makes your game stand out? How is it different from all other games?

*bounties* is Not Like Other Incremental Games because it’s a mutation of the genre—a fusion of daily games that encourage sharing (such as *Wordle*) and simulation games that involve player input in decisions about major mechanical changes (such as *Blaseball*).

## Product Design

### Player Experience and Game Point of View

> Who is the player? What is the setting? What is the fantasy the game grants the player? What emotions do you want the player to feel? What keeps the player engaged for the duration of their play?

The player is just Some Guy, trying to entertain themself in a world full of Dread and Work. bounties offers a temporary escape from the Horrors by giving them small quests. They complete these quests throughout the course of their day. 
Initially, players should feel a tiny burst of dopamine following the completion of a bounty. *Yay, I did a thing and got some points!* But as the game progresses, they should start to want to be actively involved in the game’s future through voting in referendums and manipulating the in-game economy. The reward will be a sense of agency over the future of the bounty and point system, satisfaction derived from learning more about the systems and lore of the game, and motivation to do things that they care about. Play sessions will generally be short—mostly checking the daily bounty list and their profile page. Some bounties and game features will ask players to be more involved, but these should always be optional.

### Visual Style

> What is the “look and feel” of the game? How does this support the desired player’s experience? What concept art or reference art can you show to give the feel of the game?

*bounties* will be played in the browser (initially on desktop, with dedicated mobile support as a stretch goal). It will look like a simple, readable website with modules and sub-pages. 

### Game World Fiction

> Briefly describe the game world and any narrative in player-relevant terms (as presented to the player).

In-fiction, this game is inspired by Jane McGonigal’s [Reality is Broken](https://www.amazon.com/Reality-Broken-Games-Better-Change/dp/0143120611/). The fictional development team wants to help fix the general sense of dread and exhaustion felt by people all over the world in the face of the horrors of capitalism economic crises and mass layoffs. They will start by turning self-care tasks into a sort of leveling system (but this will quickly be replaced with more interactive bounties). 

### Monetization

> How will the game make money? Premium purchase? F2P? How do you justify this within the design?

There are no current plans for monetization of *bounties*.

### Platforms, Technology, and Scope

> PC or mobile? Table or phone? 2D or 3D? Unity or Javascript? How long to make, and how big a team? How long to first-playable? How long to complete the game? Major risks?

*bounties* will be a website accessible on desktop and mobile devices. It will be developed using HTML, JavaScript (NodeJS, ReactJS), and CSS. All visual assets should be SVG files. Initial development of the beta will take place over the course of six months with a current team of three. The first publicly playable build aims to go live early Fall 2024. The initial development will focus on building the base systems, developing a pipeline for adding features, and setting up a testing version used as a sandbox for designing new features. 

## Detailed and Game Systems Design

### Core Loops

> How do game objects and the player’s actions form loops? Why is this engaging? How does this support player goals? What emergent results do you expect/hope to see? If F2P, where are the monetization points?

Players will initially be completing bounties and earning points by self-reporting (via clicking a button or a similar form of user input). As the game grows in complexity, the players will be doing more and more in order to complete each bounty. These will likely be puzzles or challenges that reward players with a secret word, which they submit through the daily bounty form.
In addition to the simple user interaction, players will be able to check their individual points account and, eventually, manage the points as though they were resources in an economy. There will be shops, points transfers, subscriptions, etc. All of this will involve in-game currency with no planned microtransactions. 

### Objectives and Progression

> How does the player move through the game, literally and figuratively, from tutorial to end? What are their short-term and long-term goals (explicit or implicit)? How do these support the game concept, style, and player-fantasy?

Aside from the system-defined daily objective, players will mainly be driven by self-defined goals. The game will be intentionally sparse of features (at least at first) in support of un-playing the game. They will be able to check their user information through their profile and will eventually earn awards and badges which will be viewable on this page. There will be a leveling system that will encourage players to consistently check in on the game, but players won’t be punished for not completing a day’s bounty. 

### Game Systems

> What systems are needed to make this game? Which ones are internal (simulation, etc.) and which does the player interact with?

*bounties* will need the following internal systems:
* Bounty-generating grammar
* User information storage

*bounties* will need the following player-facing systems:
* Points system
* User interaction and input

### Interactivity

> How are different kinds of interactivity used? (Action/Feedback, ST Cog, LT Cog, Emotional, Social, Cultural) What is the player doing moment-by-moment? How does the player move through the world? How does physics/combat/etc. work? A clear, professional-looking sketch of the primary game UX is helpful.

Players will primarily be checking the homepage for a daily bounty, interacting with the website using buttons and forms, and navigating through menus to manage their account.