# Deadline Pressure Visualizer - Specification

## Project Overview
- **Project Name**: Deadline Pressure Visualizer
- **Type**: Single-page web application (HTML/CSS/JS)
- **Core Functionality**: Real-time countdown timer that visualizes shrinking time before deadline, with sleep impact analysis
- **Target Users**: Students, professionals managing assignments with time pressure

## UI/UX Specification

### Layout Structure
- **Container**: Centered card (max-width: 600px), vertically centered on viewport
- **Sections**:
  1. Header with title
  2. Input form (deadline + hours required)
  3. Main visualizer area (time bar + status)
  4. Sleep impact panel
  5. Reset button

### Visual Design

#### Color Palette
- **Background**: #0d0d0d (near black)
- **Card Background**: #1a1a1a with subtle glow
- **Primary (Safe)**: #00ff88 (neon green)
- **Warning**: #ffaa00 (amber)
- **Danger (Critical)**: #ff3366 (hot pink/red)
- **Text Primary**: #ffffff
- **Text Secondary**: #888888

#### Typography
- **Font Family**: 'Orbitron' for headers (futuristic), 'Rajdhani' for body (technical)
- **Title**: 28px, bold
- **Timer Display**: 48px, bold, monospace feel
- **Labels**: 14px, uppercase, letter-spacing 2px

#### Spacing
- Card padding: 40px
- Section gaps: 30px
- Input spacing: 15px

#### Visual Effects
- Pulsing glow animation on critical time
- Smooth width transition on time bar (0.5s ease)
- Shaking animation when time is critical
- Gradient on time bar based on remaining %

### Components

#### Input Form
- Deadline datetime picker (styled dark)
- Estimated hours number input (step 0.5)
- "START" button (large, prominent)

#### Time Bar Visualizer
- Horizontal bar that shrinks from 100% to 0%
- Color transitions: green → amber → red
- Center text showing "X hours Y minutes remaining"
- Pulsing "🚨 YOU SHOULD BE WORKING NOW!" when < 20%

#### Sleep Impact Panel
- Shows current vs delayed scenario
- Displays: "If you delay 1 hour, you'll lose X hours of sleep"
- Visual bar comparison
- Appears after starting the timer

## Functionality Specification

### Core Features
1. **Timer Calculation**
   - Calculate total hours from now to deadline
   - Subtract estimated hours needed
   - Show actual available time vs needed time

2. **Real-time Visualization**
   - Update every second
   - Bar width = (remaining time / total time) * 100
   - Status text updates based on percentage

3. **Sleep Impact Calculator**
   - Assume 8 hours sleep needed per night
   - Calculate how much sleep is affected by 1-hour delay
   - Show cumulative effect over days if multiple hours delayed

4. **Alerts & Notifications**
   - Visual alert when time is critical (< 20%)
   - Text changes to urgent messaging
   - Pulsing/shaking effects

### User Interactions
- Enter deadline and hours → Click START → Visualizer begins
- Click RESET to start over
- Sleep panel auto-updates as time passes

### Edge Cases
- Deadline in past: Show "DEADLINE PASSED" message
- Not enough time: Show "IMPOSSIBLE" with red alert
- Zero or negative hours: Validation error

## Acceptance Criteria
1. ✅ User can input deadline and estimated hours
2. ✅ Time bar shrinks in real-time (updates every second)
3. ✅ "YOU SHOULD BE WORKING NOW" appears when < 20% time remains
4. ✅ Sleep impact shows when delay affects sleep schedule
5. ✅ Visual urgency increases (color + animation) as deadline approaches
6. ✅ Works as standalone HTML file (no build needed)

## Additional Features Added

### 7. Progress Tracker
- Slider input (0-100%) to mark actual work progress
- Visual percentage display with color-coded feedback
- Dynamic status messages based on progress level
- Automatically increments task count when reaching 100%

### 8. Work Session Timer
- "Start Working" / "Take Break" toggle button
- Real-time session timer showing current work duration
- Break timer tracking rest time
- Total work time accumulated today
- Persists data using localStorage

### 9. Milestone System
- Add custom milestones/sub-tasks with text input
- Checkbox list to mark milestones complete
- Progress display showing completed/total milestones
- Auto-increments task count when all milestones completed
- Delete functionality for each milestone
- Data persists using localStorage

### 10. Daily/Weekly Goals
- Configurable daily task goal (default: 3 tasks)
- Configurable weekly hours goal (default: 20 hours)
- Visual progress indicators for both goals
- Streak counter for consecutive productive days
- Auto-resets daily counts on new day
- Auto-resets weekly hours on new week
- All data persists using localStorage
