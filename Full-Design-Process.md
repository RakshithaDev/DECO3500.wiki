# Full Design Process – Team 11 (2CoDeRs)

---

## Design Domain

<p float="left">
  <img src="https://raw.githubusercontent.com/RakshithaDev/DECO3500/main/Research/overview.png" alt="Research Overview" width="60%"/>
</p>

Our project focuses on **social mobile computing in modern art galleries**, aiming to create **on-site moments** that strengthen **social-emotional connections** between visitors, the artwork, and each other.  
We explore how subtle cues, co-creation, and multisensory interactions (AR / AI / Audio) can deepen engagement **without distracting from the art itself**.

---

## Literature Review & Context Observation

### Academic Research

| Story Inspiration Station | Being Encoded | AI Co-creation Music |
|---------------------------|----------------|----------------------|
| <img src="https://raw.githubusercontent.com/RakshithaDev/DECO3500/main/Research/AcademicResearchPapers/academic%20research.png" width="280"/> | <img src="https://raw.githubusercontent.com/RakshithaDev/DECO3500/main/Research/AcademicResearchPapers/academic%20research2.png" width="280"/> | <img src="https://raw.githubusercontent.com/RakshithaDev/DECO3500/main/Research/AcademicResearchPapers/academic%20research3.png" width="280"/> |

The literature review explored how digital tools mediate visitor engagement in galleries.  
Findings revealed that while many digital exhibits provide **informational value**, they often lack **emotional depth** and opportunities for **social reflection**.  
This reinforced the importance of designing experiences that foster emotional connection and shared meaning among visitors.

**Full Research Summary:**  
[📄 View PDF – Research Summary (Fay)](https://github.com/RakshithaDev/DECO3500/blob/main/Research/AcademicResearchPapers/Research%20Summary-fay.pdf)

---

### Context Observation

| Gallery Observation |
|----------------------|
| <img src="https://raw.githubusercontent.com/RakshithaDev/DECO3500/main/Research/overview3.jpg" width="300"/> |

Through on-site observations, we found that most **interactive exhibits targeted children**, leaving adults seeking deeper cultural and social experiences.  
This highlighted a key **gap** — the need for **adult-friendly, emotionally engaging, and socially connected** gallery interactions.

---

## User Research – Interviews

To move from insights to design direction, we conducted **10 in-depth interviews**.

- **Transcripts:** [Interview Transcripts](https://github.com/RakshithaDev/DECO3500/tree/main/Research/UserResearch/InterviewTranscripts)  
- **Analysis:** [Interview Analysis](https://github.com/RakshithaDev/DECO3500/tree/main/Research/UserResearch/InterviewAnalysis)

**Focus Areas:**
- Emotional connection moments in galleries  
- Best and worst social experiences with art  
- How people share and interpret others’ opinions  
- Imaginative ways to emotionally connect with others in galleries  

**Key Findings:**
- A desire for a **social layer** during or after visits  
- The importance of **human context** connecting visitors and artists  
- The value of **conversation, stories, and music** for empathy and reflection  

---

## Defining the Concept

Integrating findings from the literature review, context observation, and user interviews, we defined our concept as:  
Designing **brief, on-site micro-interactions** using **AR / AI / Audio** to **strengthen emotional connection** between visitors, the artwork, and each other — while keeping art at the center of the experience.

---

## User Analysis Results

From our **10 participant interviews**, clear patterns emerged:

- Many wanted to **see and read others’ reflections** and **share their own thoughts**.  
- Some preferred quiet observation and valued the **artist’s voice** or intent.  
- Both groups desired **emotional engagement** and **interactive co-creation**.

Two early concept directions were formed:
- **AI Music Collaboration** – visitors co-create soundscapes.  
- **AR Reflections** – visitors view and add comments in augmented reality.

**Low-Fidelity Testing (7 participants)**  
- The **AR concept** was easier to follow and more relevant to context.  
- The **AI Music idea** was interesting but abstract and less intuitive.  
→ We advanced with the **AR reflection** concept.

**Mid-Fidelity Testing (4 participants)**  
- The flow was clear and intuitive.  
- Feedback focused on adding visualisation for comment volume and trends.  
- Users wanted to like, sort, and revisit comments or artworks.  

This confirmed the value of **AR comment visualisation** and inspired richer social connection features.

---

## Design Requirements

Initial design requirements focused on enabling **quiet, adult-friendly reflection**, supporting **anonymity**, and connecting emotions across visitors.  
After testing, refinements included:
- Clearer onboarding  
- Smoother flow from writing to viewing reflections  
- Subtle cues for social awareness without disrupting gallery quietude  

---

## Iteration 1: Low-Fidelity Prototype & Testing

Built using paper sketches and user flows, our first prototype tested two core ideas — **AR Reflection** and **AI Music Generation**.  
Quick think-aloud sessions (4 participants) revealed confusion around input-to-submission flow and unclear interaction cues.

**Sketch Samples:**

<p float="left">
  <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Prototypes/Materials/prototype1/bf3bc00c38df47993759632514899eb6.jpg" width="300"/>
  <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Prototypes/Materials/prototype1/IMG_7863.jpg" width="300"/>
  <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Prototypes/Materials/prototype1/sketch%20prototype.jpg" width="300"/>
</p>

### Prototype Photos <p float="left"> <img src="https://raw.githubusercontent.com/RakshithaDev/DECO3500/main/Prototypes/Materials/prototype1/IMG_8057.JPG" alt="Prototype 1 - IMG_8057" width="300"/> <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Prototypes/Materials/prototype1/IMG_8051.JPG" alt="Prototype 1 - IMG_8057" width="300"/> <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Prototypes/Materials/prototype1/IMG_8060.JPG" alt="Prototype 1 - IMG_8057" width="300"/> <img src="https://raw.githubusercontent.com/RakshithaDev/DECO3500/main/Prototypes/Materials/prototype1/IMG_8064.JPG" alt="Prototype 1 - IMG_8064" width="300"/> </p>

**Related Files:**  
- [Prototype Photos](https://github.com/RakshithaDev/DECO3500/tree/main/Prototypes/Materials/prototype1)  
- [Testing Notes (Users 1–6)](https://github.com/RakshithaDev/DECO3500/blob/main/Prototypes/data/Lo-Fi%20Prototype%20Testing%201%20-%206%20users.md)

**Testing Insights:**
<p float="left">
  <img src="https://raw.githubusercontent.com/RakshithaDev/DECO3500/main/Prototypes/Analysis/AR.jpg" width="300"/>
  <img src="https://raw.githubusercontent.com/RakshithaDev/DECO3500/main/Prototypes/Analysis/MUSIC.jpg" width="300"/>
</p>

Participants appreciated seeing others’ reflections but found transitions between writing and viewing confusing.  
This feedback shaped clearer user flows for the next iteration.

---

## Early Technical Research

We initially explored developing a standalone AR app with **Unity and AR Foundation** for image recognition and comment overlays.  
However, this approach was **too complex for the project scope** due to app deployment, cross-platform issues, and long build cycles.  

We pivoted toward a **WebAR solution** using **MindAR**, an open-source browser-based AR library.  
This shift enabled a **lightweight, installation-free experience** accessed via **QR codes**, aligning better with our goal of seamless, on-site interaction.

This decision balanced technical feasibility with the user experience goals of immediacy and accessibility.

---

## Iteration 2: Mid-Fidelity Prototype & Testing

We refined the Figma prototype to improve usability and interaction flow.  
Participants evaluated clarity, navigation, and comprehension.

**Resources:**  
- [Testing Notes](https://github.com/RakshithaDev/DECO3500/blob/main/Prototypes/data/Mid-Fi%20Figma%20Prototype%20Testing%20Notes.md)  
- [Storyboard (PDF)](https://github.com/RakshithaDev/DECO3500/blob/main/Prototypes/Design%20Files/Storyboard.pdf)  
- [Workflow (JPG)](https://github.com/RakshithaDev/DECO3500/blob/main/Prototypes/Design%20Files/workflow.JPG)

**Workflow & Storyboard**

<p float="left">
  <img src="https://raw.githubusercontent.com/RakshithaDev/DECO3500/main/Prototypes/Design%20Files/workflow.JPG" width="60%"/>
</p>

**Interactive Figma Prototype:**  
[Open Figma Prototype](https://www.figma.com/proto/Q3GDKbPVb6btDj67H2erFc/So-Mo?node-id=29-843&t=q1XB9jqwsnaxf2b3-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=29%3A843)

<p>
  <img src="https://raw.githubusercontent.com/RakshithaDev/DECO3500/main/Prototypes/Materials/Images/figma-prototype2.png" width="700"/>
</p>

---

## Iteration 3: Technical Implementation Plan

**Overview:**  
Visitors point their phones at a physical artwork to see live AR reflections and contribute their own.  
The system uses **HTML, CSS, JavaScript, and Google Apps Script** for a lightweight, browser-based experience.

- **Frontend:** Manages UI and AR scene interaction.  
- **Backend:** Google Apps Script connects to Google Sheets for comment storage.  
- **Database:** Google Sheets stores artwork ID, user input, timestamp.  
- **Hosting:** GitHub Pages or Netlify provides HTTPS for camera access.  
- **Access:** QR codes placed beside artworks launch the experience instantly.

<p float="left">
  <img src="https://raw.githubusercontent.com/RakshithaDev/DECO3500/main/Prototypes/Materials/Images/codersworking.jpg" width="30%"/>
</p>

### Technical Pivot

**Stage 1 – Backend Setup**  
Established a live comment system using Google Sheets and Apps Script.  
[Implementation Log](https://github.com/RakshithaDev/DECO3500/issues/39#issuecomment-3380923311)

**Stage 2 – WebAR with MindAR**  
Developed browser-based AR overlays and hosted on GitHub Pages.  
[Implementation Log](https://github.com/RakshithaDev/DECO3500/issues/40#issuecomment-3423981985)

**Stage 3 – Replit Iteration & Testing**  
Enhanced features: back camera support, like/comment/share buttons, AI-suggested reflections, emoji reactions, and anonymous posting.  
[Live Prototype on Replit](https://figma-ar-studio-kwatraprisha49.replit.app/)

---

## Iteration 4: Real-Context Testing & Tradeshow

In this final phase, we refined design features through **real-context testing** at the UQ Art Museum.  
These sessions allowed us to observe how visitors interacted with the AR prototype in a gallery environment and to evaluate usability, visibility, and emotional engagement.  
Each iteration of testing helped us finalise and stabilise different versions of the prototype — full details are recorded in the [Weekly Logs](https://github.com/RakshithaDev/DECO3500/blob/main/Weekly_Logs.md).

### Context Testing

| Observation 1 | Observation 2 |
|---------------|---------------|
| <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Media%20-%20Images/contexttesting1.png" width="350"/> | <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Media%20-%20Images/contexttesting2.png" width="350"/> |

Key insights from these contextual tests included:
- The importance of **clear visual feedback** when reflections appear in AR.  
- Simplifying the **comment submission process** to make participation feel effortless.  
- Ensuring that the interface remains **subtle and non-intrusive** to respect the gallery’s quiet setting.  

---

### Preparation

<p float="left">
  <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Media%20-%20Images/prepare-poster.jpeg" width="300"/>
  <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Media%20-%20Images/prepare-tradeshow2.jpeg" width="300"/>
</p>

The team prepared promotional materials and refined the prototype display for the upcoming **DECO3500 Tradeshow**, ensuring the installation communicated both the concept and interaction flow effectively.

---

### Tradeshow Setup

<p float="left">
  <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Media%20-%20Images/finalset.jpg" width="300"/>
  <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Media%20-%20Images/finalset2.jpg" width="300"/>
  <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Media%20-%20Images/gallerysetting-tradeshow.jpg" width="300"/>
</p>

At the Tradeshow, **BeyondARt** was presented as an interactive AR experience for gallery visitors.  
Attendees could scan the artwork markers, read reflections left by others, and post their own thoughts anonymously or under their names.  
Live feedback collected during the event highlighted the system’s ability to encourage **emotional expression, curiosity, and shared presence** among visitors.

---

### Team Wrap-up

<p>
  <img src="https://github.com/RakshithaDev/DECO3500/blob/main/Media%20-%20Images/end-picture.jpg" width="400"/>
</p>

The project concluded successfully with positive feedback from both tutors and participants.  
The Tradeshow demonstrated that BeyondARt can enrich gallery experiences by creating **quiet yet meaningful social connections** through technology.

