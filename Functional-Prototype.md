# Prototype Sketch

![Prototype Sketch](https://github.com/codecodingcodecode/teamwork-collaboration/blob/6efe3596b958ca36cf5501ae4132473a8d896a2b/assets/Prototype_Sketch.jpeg)

The sketch shows the basic setup of the augmented canvas system.
- On the **left side**, there is a surface with several **sticky notes** drawn as small flower icons.  
  These represent the brainstorming notes placed by participants.  
- A **camera** is positioned above, pointing at the surface.  
  It captures the arrangement of notes in real time.  
- On the **right side**, a **screen** displays the processed output.  
  The sketch shows **larger, more prominent flowers** appearing on the screen.  
  These flowers represent clusters of notes, growing bigger when more notes are grouped together.  
- **Orange arrows** indicate the flow of information:  
  the camera scans the sticky notes, and the clustering visualization is projected onto the screen.  

## Key Idea
The sketch illustrates how the prototype **translates physical sticky notes into a live digital visualization**.  
Instead of just seeing individual notes, the screen highlights where ideas cluster, turning them into flower-like shapes.  
This makes **“hot topics” in group discussions immediately visible** to all participants.

# Functional Specification: Augmented Canvas Clustering System

## Overview
The system enhances group brainstorming sessions by **capturing sticky notes** placed on a surface and translating them into a **real-time visualization**.  
Clusters of ideas are emphasized through larger, flower-like symbols, making areas of shared focus immediately visible to all participants.

---

## Core Functions

### 1. Input Capture
- A **camera** observes the physical workspace where participants place sticky notes.  
- The system continuously scans the surface to detect the position of each note.  

### 2. Clustering & Interpretation
- The system identifies when notes are close together and treats them as a **cluster**.  
- Clusters represent topics that attract more contributions from participants.  
- Single or isolated notes remain small, showing less emphasis.  

### 3. Visual Transformation
- Each note is represented by a **flower symbol** on a digital canvas.  
- **Flower size** grows when more notes are nearby, making clusters appear larger and more noticeable.  
- Lines may connect related notes, visually showing relationships between ideas.  

### 4. Real-Time Display
- The visualization is projected onto a **screen next to the workspace**.  
- Participants can see both their physical notes and the live digital overlay.  
- As more notes are added or moved, the visualization **updates instantly**.  

---

## Intended Outcome
- **Highlight hot topics:** Larger flowers mark areas of strong group interest.  
- **Guide discussion:** Teams can quickly identify which themes are emerging.  
- **Encourage participation:** Even quiet or isolated contributions remain visible in the system.  
- **Bridge physical and digital:** Keeps the tangible feel of sticky-note brainstorming while adding a layer of augmented feedback.  

