# Operating-Systems-SNHU

Client & Software Requirements  
Client: The Gaming Room. Goal: design for Draw It or Lose It, a multiplayer web game. Requirements: multiple teams/players, unique game/team names, single GameService instance, and extensibility toward a full web app.

What I did well  
Strong Domain Model and Evaluation. Clear Entity hierarchy, Singleton, composition, and Iterator, mapped against platform constraints.

What helped coding  
Completing the design document first locked in classes, relationships, and constraints, so the prototype stayed clean.

What I would revise  
Early Recommendations: make the tone more professional while keeping the technical judgment on Web 2 limits and the need for blockchain engineering plus stronger network security later.

Interpreting user needs  
Needs mapped directly to design choices:  
Multiple teams/players → composition + lists  
Unique names → Iterator checks  
Single GameService → Singleton  
Cross-platform → web/PWA + Linux server  

Meeting real user needs is essential; otherwise the design fails the client.

Design approach  
Business rules → OOP structures → platform evaluation → recommendations.  
Next time: add early architecture sketches and a short risk/trade-off table.
