# Elemental Dungeon Combat System

## Overview
Elemental Dungeon features a **fast-paced, isometric combat system** inspired by games like *Hades* and *Dead Cells*. Players utilize elemental-infused melee and ranged attacks, fluid movement mechanics, and an adaptive enemy AI system that encourages strategic play.

## Core Combat Mechanics

### 1. Movement & Dodging
- **Four-directional movement** in an isometric space.
- **Dash/Dodge mechanic** with stamina constraints for avoiding attacks.
- **Smooth traversal** of terrain, including elemental-based obstacles (e.g., freezing water to cross gaps, burning obstacles with fire).

### 2. Attack System
- **Element-infused melee and ranged combat**.
- **Combo system** that rewards chaining attacks.
- **Attack speed and damage** vary based on chosen element and weapon type.
- **Cancel windows** allow dodging or switching attacks mid-animation.
- **Hit detection** through accurate hitbox/hurtbox interactions.

### 3. Elemental System
- Players wield elemental abilities (Fire, Water, Earth, Air).
- **Elemental fusion mechanics** allow hybrid attacks (e.g., Steam = Water + Fire, Lava = Fire + Earth).
- **Environment interacts with elements** (e.g., setting fire to wooden bridges, freezing water to traverse gaps).
- **Enemies have elemental weaknesses and resistances**, encouraging adaptive strategies.

### 4. Adaptive Enemies & AI
- **Enemies dynamically react** to the player’s elemental choices.
- **Hybrid enemies** appear when elements fuse (e.g., Lava Golems, Storm Wraiths).
- **AI adapts to player behavior**, countering frequent attack patterns.
- **Boss fights** involve advanced elemental counterplay mechanics.

### 5. Combat Progression & Customization
- **Elemental mastery system** allows upgrades and evolution of abilities.
- **Unlockable relics and artifacts** modify elemental effects and provide passive bonuses.
- **Multiple character builds**, enabling specialization in specific elements.
- **Limited resource management**, forcing strategic decision-making on ability selection.

## Technical Aspects

### 1. Input Responsiveness
- **Input buffering and queuing** ensure smooth attack chains.
- **Low latency commands** reduce response time between input and action.
- **Precise animation timing** for attack startup, active frames, and recovery.

### 2. Collision & Hit Detection
- **Multi-stage hitboxes**: startup, active, and recovery phases.
- **Layered collision system** separates movement physics from combat collisions.
- **Predictable physics** ensuring smooth character movement and attack registration.

### 3. Feedback & Visual Cues
- **Screen shake, sparks, and elemental effects** on successful hits.
- **Audio cues** tied to attack swings, enemy hits, and elemental effects.
- **Enemies stagger or react** based on attack impact strength.

### 4. AI & Enemy Behavior
- **Finite State Machine (FSM) AI** with Idle, Chase, Attack, and React states.
- **Pathfinding system** ensures enemies navigate terrain effectively.
- **AI scales in difficulty**, adjusting aggression and attack frequency based on player progress.

## Development Roadmap

1. **Prototype Phase**
   - Basic movement and attack animations.
   - Placeholder enemies with simple AI.
   - Implement elemental attacks and environmental interactions.

2. **Core Combat System Implementation**
   - Refined hit detection and attack transitions.
   - AI behavior expansion for adaptive responses.
   - Dynamic elemental fusions and synergies.

3. **Polishing & Playtesting**
   - Fine-tuning responsiveness and frame timing.
   - Balancing elemental strengths and weaknesses.
   - Implementing feedback mechanisms (visual, audio, UI cues).

4. **Finalization & Iteration**
   - Expanding enemy variety and boss mechanics.
   - Adding unique relics and customization options.
   - Final performance optimizations.

## Conclusion
The combat system in *Elemental Dungeon* is designed to be **fluid, strategic, and deeply intertwined with the elemental system**. By combining responsive combat, elemental interactions, and adaptive AI, the game creates a dynamic and engaging combat experience that evolves based on player choices.

