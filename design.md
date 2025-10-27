Virtual Learning Objects (VLO) Library - Complete Design Document

Table of Contents

1. Overview
2. Core Principles
3. Architecture
4. Core Components Definition
5. SCORM/xAPI Integration
6. Enhanced HTML-First Approach
7. Implementation Examples
8. Technical Specifications

---

Overview

Purpose

A JavaScript library for creating reusable, interactive virtual learning objects with SCORM and xAPI support for educational applications.

Vision

To provide educators and developers with a comprehensive toolkit for building engaging, standards-compliant learning experiences that work across modern web platforms.

Core Principles
hi
Foundational Principles

· Accessibility First: WCAG 2.1 AA compliance by default
· Framework Agnostic: Works with React, Vue, Angular, or vanilla JS
· Standards Compliant: Full SCORM 1.2/2004 and xAPI support
· Modular & Composable: Independent, reusable components
· Progressive Enhancement: Core functionality without JavaScript
· Responsive Design: Mobile-first approach
· Type Safety: Full TypeScript support

Architecture

High-Level Architecture

```
┌─────────────────────────────────────────────────┐
│                 Host Application                │
│  (React/Vue/Angular/Vanilla JS)                │
└─────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────┐
│               VLO Core Library                  │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │
│  │  Activity   │ │ Presentation│ │  Utilities  │ │
│  │ Components  │ │ Components  │ │             │ │
│  └─────────────┘ └─────────────┘ └─────────────┘ │
└─────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────┐
│                 Core Services                   │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │
│  │   State     │ │   SCORM     │ │    xAPI     │ │
│  │  Manager    │ │   Adapter   │ │   Adapter   │ │
│  └─────────────┘ └─────────────┘ └─────────────┘ │
└─────────────────────────────────────────────────┘
```

Package Structure

```
vlo-library/
├── packages/
│   ├── core/                 # Core utilities and types
│   ├── activities/           # Interactive components
│   ├── presentation/         # Display components
│   ├── containers/           # Layout components
│   ├── scorm/               # SCORM adapter
│   ├── xapi/                # xAPI adapter
│   └── react/               # React bindings (optional)
├── examples/                 # Implementation examples
└── docs/                    # Documentation
```

Core Components Definition

Activity Components

Base Activity Interface

```typescript
interface BaseActivityProps {
  id: string;
  title: string;
  description?: string;
  onComplete?: (data: ActivityData) => void;
  onProgress?: (progress: number) => void;
  onError?: (error: Error) => void;
  config?: ActivityConfig;
}

interface ActivityData {
  score?: number;
  maxScore?: number;
  responses: any[];
  duration: number;
  completed: boolean;
}
```

Word Puzzle

```typescript
interface WordPuzzleProps extends BaseActivityProps {
  words: string[];
  hints?: string[];
  maxAttempts?: number;
  shuffle?: boolean;
}
```

Droppable

```typescript
interface DroppableProps extends BaseActivityProps {
  dropZones: DropZone[];
  draggableItems: DraggableItem[];
  feedback?: FeedbackConfig;
}

interface DropZone {
  id: string;
  label: string;
  accepts: string[];
  position: { x: number; y: number };
}
```

Sortable

```typescript
interface SortableProps extends BaseActivityProps {
  items: SortableItem[];
  correctOrder: string[];
  mode: 'vertical' | 'horizontal' | 'grid';
}

interface SortableItem {
  id: string;
  content: string | JSX.Element;
  disabled?: boolean;
}
```

Presentation Components

Conversation

```typescript
interface ConversationProps {
  dialogues: Dialogue[];
  avatar?: string | JSX.Element;
  autoAdvance?: boolean;
  delay?: number;
}

interface Dialogue {
  speaker: string;
  message: string;
  timestamp?: Date;
}
```

Notes

```typescript
interface NotesProps {
  content: string;
  editable?: boolean;
  onSave?: (content: string) => void;
  maxLength?: number;
  format?: 'markdown' | 'plaintext';
}
```

Container Components

Course Container

```typescript
interface CourseContainerProps {
  children: React.ReactNode;
  title: string;
  description?: string;
  metadata?: CourseMetadata;
  onProgressUpdate?: (progress: CourseProgress) => void;
}
```

SCORM/xAPI Integration

SCORM Adapter

```typescript
class SCORMAdapter {
  initialize(): boolean;
  terminate(): boolean;
  setValue(key: string, value: any): boolean;
  getValue(key: string): any;
  commit(): boolean;
  setCompletionStatus(status: 'completed' | 'incomplete' | 'not attempted' | 'unknown'): boolean;
  setScore(score: number, min: number, max: number): boolean;
}
```

xAPI Adapter

```typescript
class xAPIAdapter {
  initialize(endpoint: string, auth: string): Promise<void>;
  sendStatement(statement: xAPIStatement): Promise<void>;
  sendActivityStatement(verb: string, activity: ActivityData): Promise<void>;
}

interface xAPIStatement {
  actor: xAPIActor;
  verb: xAPIVerb;
  object: xAPIObject;
  result?: xAPIResult;
  context?: xAPIContext;
}
```

Enhanced HTML-First Approach

HTML-First Philosophy

· Content as HTML: Developers provide their own HTML structure
· Progressive Enhancement: Components enhance existing HTML
· Unobtrusive JavaScript: Behavior separated from presentation
· Attribute-Driven Configuration: Use data-* attributes for configuration

Enhanced Architecture

```
┌─────────────────────────────────────────────────┐
│              Developer HTML                     │
│  ┌─────────────────────────────────────────────┐ │
│  │ <div data-vlo-droppable>                   │ │
│  │   <div data-vlo-draggable>Custom HTML</div>│ │
│  │   <div data-vlo-dropzone>Area</div>        │ │
│  │ </div>                                     │ │
│  └─────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────┐
│              VLO Enhancer Engine                │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │
│  │  Attribute  │ │   Event     │ │   State     │ │
│  │  Parser     │ │  Handler    │ │  Manager    │ │
│  └─────────────┘ └─────────────┘ └─────────────┘ │
└─────────────────────────────────────────────────┘
```

Sortable Component Example

HTML Structure

```html
<div data-vlo-sortable="lesson-1"
     data-vlo-correct-order="item-3,item-1,item-2"
     data-vlo-mode="vertical"
     data-vlo-on-complete="handleSortComplete">
  
  <div class="custom-sort-item" data-vlo-sortable-id="item-1">
    <img src="/images/first.jpg" alt="First step">
    <h3>Custom Title 1</h3>
    <p>Custom description content</p>
  </div>
  
  <div class="custom-sort-item" data-vlo-sortable-id="item-2">
    <img src="/images/second.jpg" alt="Second step">
    <h3>Custom Title 2</h3>
    <p>Custom description content</p>
  </div>
  
  <div class="custom-sort-item" data-vlo-sortable-id="item-3">
    <img src="/images/third.jpg" alt="Third step">
    <h3>Custom Title 3</h3>
    <p>Custom description content</p>
  </div>
</div>
```

JavaScript Enhancement

```typescript
class SortableEnhancer {
  static init() {
    VLOEnhancer.enhance({
      selector: '[data-vlo-sortable]',
      init: (element, config) => {
        const sortableId = element.getAttribute('data-vlo-sortable');
        const correctOrder = element.getAttribute('data-vlo-correct-order')?.split(',') || [];
        const mode = element.getAttribute('data-vlo-mode') || 'vertical';
        
        this.initializeSortable(element, sortableId, correctOrder, mode);
      }
    });
  }
}
```

Droppable Component Example

HTML Structure

```html
<div data-vlo-droppable="drag-exercise-1"
     data-vlo-accepts="concept,definition"
     data-vlo-validation="exact"
     data-vlo-feedback="immediate">
  
  <!-- Draggable Items - Custom HTML -->
  <div class="custom-draggable-card" 
       data-vlo-draggable 
       data-vlo-type="concept"
       data-vlo-id="drag-1">
    <div class="card-header">
      <span class="drag-handle">☰</span>
      <h4>Photosynthesis</h4>
    </div>
    <div class="card-content">
      <p>The process plants use to make food</p>
    </div>
  </div>

  <!-- Drop Zones - Custom HTML -->
  <div class="custom-drop-zone" 
       data-vlo-dropzone 
       data-vlo-zone-id="zone-1"
       data-vlo-accepts="concept">
    <div class="zone-label">Concepts</div>
    <div class="zone-content"></div>
  </div>
</div>
```

Enhanced Configuration System

Attribute-Based Configuration Schema

```typescript
interface AttributeConfig {
  // Activity Identification
  'data-vlo-activity'?: string;
  'data-vlo-id'?: string;
  
  // Behavior Configuration
  'data-vlo-mode'?: 'vertical' | 'horizontal' | 'grid';
  'data-vlo-validation'?: 'exact' | 'partial' | 'custom';
  'data-vlo-max-attempts'?: string;
  
  // Content Configuration
  'data-vlo-correct-order'?: string;
  'data-vlo-accepts'?: string;
  'data-vlo-words'?: string;
  
  // Event Handlers
  'data-vlo-on-complete'?: string;
  'data-vlo-on-progress'?: string;
}
```

Programmatic API

```typescript
class VLO {
  // Auto-initialize all components
  static autoInit(): void;
  
  // Manual enhancement
  static enhance(selector: string, config?: EnhanceOptions): void;
  static enhanceElement(element: HTMLElement, config?: EnhanceOptions): void;
  
  // State management
  static getState(activityId: string): ActivityState | null;
  static setState(activityId: string, state: ActivityState): void;
}
```

CSS Customization

CSS Variables

```css
:root {
  /* Colors */
  --vlo-primary-color: #0066cc;
  --vlo-success-color: #28a745;
  --vlo-error-color: #dc3545;
  --vlo-warning-color: #ffc107;
  
  /* Spacing */
  --vlo-spacing-xs: 0.25rem;
  --vlo-spacing-sm: 0.5rem;
  --vlo-spacing-md: 1rem;
  --vlo-spacing-lg: 1.5rem;
  
  /* Animation */
  --vlo-transition-duration: 0.3s;
  --vlo-transition-timing: ease-in-out;
}

/* Base enhancement styles */
.vlo-sortable-item {
  transition: transform var(--vlo-transition-duration) var(--vlo-transition-timing);
}

.vlo-sortable-item.dragging {
  opacity: 0.5;
  transform: scale(1.05);
}
```

Implementation Examples

Vanilla JavaScript Implementation

```html
<!DOCTYPE html>
<html>
<head>
    <title>VLO Library Example</title>
    <style>
        .custom-sort-item {
            border: 1px solid #ccc;
            padding: 1rem;
            margin: 0.5rem 0;
            border-radius: 8px;
            background: white;
            cursor: move;
        }
        
        .custom-drop-zone {
            border: 2px dashed #ccc;
            padding: 2rem;
            margin: 1rem 0;
            border-radius: 8px;
            background: #f9f9f9;
            min-height: 100px;
        }
        
        .custom-drop-zone.active {
            border-color: #0066cc;
            background: #e6f2ff;
        }
    </style>
</head>
<body>
    <h1>Interactive Learning Activities</h1>
    
    <!-- Sortable Activity -->
    <section>
        <h2>Sequence the Steps</h2>
        <div data-vlo-sortable="process-steps"
             data-vlo-correct-order="step-1,step-2,step-3,step-4"
             data-vlo-mode="vertical"
             data-vlo-on-complete="handleSequenceComplete">
            
            <div class="custom-sort-item" data-vlo-sortable-id="step-2">
                <h3>Prepare Ingredients</h3>
                <p>Gather all necessary ingredients and tools</p>
            </div>
            
            <div class="custom-sort-item" data-vlo-sortable-id="step-4">
                <h3>Serve Immediately</h3>
                <p>Plate the dish and serve while hot</p>
            </div>
            
            <div class="custom-sort-item" data-vlo-sortable-id="step-1">
                <h3>Read Recipe</h3>
                <p>Carefully read through the entire recipe</p>
            </div>
            
            <div class="custom-sort-item" data-vlo-sortable-id="step-3">
                <h3>Cook According to Instructions</h3>
                <p>Follow the cooking times and temperatures</p>
            </div>
        </div>
    </section>
    
    <!-- Droppable Activity -->
    <section>
        <h2>Match Concepts with Definitions</h2>
        <div data-vlo-droppable="vocab-match"
             data-vlo-accepts="term,definition"
             data-vlo-validation="exact"
             data-vlo-on-complete="handleMatchComplete">
            
            <!-- Draggable Terms -->
            <div class="custom-draggable-card" data-vlo-draggable data-vlo-type="term" data-vlo-id="term-1">
                <div class="card-header">
                    <span class="drag-handle">☰</span>
                    <h4>Photosynthesis</h4>
                </div>
            </div>
            
            <div class="custom-draggable-card" data-vlo-draggable data-vlo-type="term" data-vlo-id="term-2">
                <div class="card-header">
                    <span class="drag-handle">☰</span>
                    <h4>Chlorophyll</h4>
                </div>
            </div>
            
            <!-- Drop Zones for Definitions -->
            <div class="custom-drop-zone" data-vlo-dropzone data-vlo-zone-id="def-1" data-vlo-accepts="term">
                <div class="zone-label">Green pigment in plants</div>
            </div>
            
            <div class="custom-drop-zone" data-vlo-dropzone data-vlo-zone-id="def-2" data-vlo-accepts="term">
                <div class="zone-label">Process plants use to make food</div>
            </div>
        </div>
    </section>

    <script src="vlo-library.js"></script>
    <script>
        // Initialize all VLO components
        VLO.autoInit();
        
        // Event handlers
        function handleSequenceComplete(event) {
            const { activityId, data } = event.detail;
            console.log(`Sequence ${activityId} completed!`, data);
            alert('Great job! You sequenced the steps correctly.');
            
            // Track completion
            VLO.tracking.trackCompletion(activityId, data);
        }
        
        function handleMatchComplete(event) {
            const { activityId, data } = event.detail;
            console.log(`Matching activity ${activityId} completed!`, data);
            
            if (data.score === 100) {
                alert('Perfect! All matches are correct.');
            } else {
                alert(`Good effort! You got ${data.score}% correct.`);
            }
        }
    </script>
</body>
</html>
```

React Integration Example

```jsx
import React, { useEffect, useRef } from 'react';
import { VLO } from 'vlo-library';

const InteractiveLesson = ({ lessonId, onActivityComplete }) => {
    const activityContainer = useRef();

    useEffect(() => {
        // Enhance the container with VLO
        VLO.enhanceElement(activityContainer.current, {
            onComplete: onActivityComplete
        });

        return () => {
            VLO.destroyElement(activityContainer.current);
        };
    }, [onActivityComplete]);

    return (
        <div className="lesson-container">
            <h2>Interactive Science Lesson</h2>
            
            <div ref={activityContainer}>
                {/* Sortable Water Cycle */}
                <div data-vlo-sortable="water-cycle"
                     data-vlo-correct-order="evaporation,condensation,precipitation,collection"
                     data-vlo-mode="vertical">
                    
                    <div className="cycle-step" data-vlo-sortable-id="condensation">
                        <h3>Condensation</h3>
                        <p>Water vapor cools and forms clouds</p>
                        <img src="/images/condensation.jpg" alt="Condensation" />
                    </div>
                    
                    <div className="cycle-step" data-vlo-sortable-id="precipitation">
                        <h3>Precipitation</h3>
                        <p>Water falls from clouds as rain, snow, or hail</p>
                        <img src="/images/precipitation.jpg" alt="Precipitation" />
                    </div>
                    
                    <div className="cycle-step" data-vlo-sortable-id="evaporation">
                        <h3>Evaporation</h3>
                        <p>Sun heats water, turning it into vapor</p>
                        <img src="/images/evaporation.jpg" alt="Evaporation" />
                    </div>
                    
                    <div className="cycle-step" data-vlo-sortable-id="collection">
                        <h3>Collection</h3>
                        <p>Water collects in oceans, lakes, and rivers</p>
                        <img src="/images/collection.jpg" alt="Collection" />
                    </div>
                </div>

                {/* Droppable Ecosystem */}
                <div data-vlo-droppable="ecosystem"
                     data-vlo-accepts="producer,consumer,decomposer"
                     data-vlo-validation="exact">
                    
                    <div className="organism-card" data-vlo-draggable data-vlo-type="producer" data-vlo-id="tree">
                        <h4>Oak Tree</h4>
                        <p>Makes its own food through photosynthesis</p>
                    </div>
                    
                    <div className="organism-card" data-vlo-draggable data-vlo-type="consumer" data-vlo-id="deer">
                        <h4>Deer</h4>
                        <p>Eats plants for energy</p>
                    </div>
                    
                    <div className="organism-card" data-vlo-draggable data-vlo-type="decomposer" data-vlo-id="mushroom">
                        <h4>Mushroom</h4>
                        <p>Breaks down dead material</p>
                    </div>

                    <div className="ecosystem-zone" data-vlo-dropzone data-vlo-zone-id="producers" data-vlo-accepts="producer">
                        <h5>Producers</h5>
                        <p>Organisms that make their own food</p>
                    </div>
                    
                    <div className="ecosystem-zone" data-vlo-dropzone data-vlo-zone-id="consumers" data-vlo-accepts="consumer">
                        <h5>Consumers</h5>
                        <p>Organisms that eat other organisms</p>
                    </div>
                    
                    <div className="ecosystem-zone" data-vlo-dropzone data-vlo-zone-id="decomposers" data-vlo-accepts="decomposer">
                        <h5>Decomposers</h5>
                        <p>Organisms that break down dead material</p>
                    </div>
                </div>
            </div>
        </div>
    );
};

export default InteractiveLesson;
```

Vue Integration Example

```vue
<template>
    <div class="learning-module">
        <h1>{{ moduleTitle }}</h1>
        
        <div ref="vloContainer"
             data-vlo-on-complete="handleModuleComplete">
            
            <!-- Word Puzzle -->
            <div data-vlo-word-puzzle="vocab-puzzle"
                 :data-vlo-words="wordList"
                 data-vlo-max-attempts="3">
                
                <div class="puzzle-container">
                    <div class="word-display" data-vlo-word-display></div>
                    <div class="letter-bank" data-vlo-letter-bank></div>
                    
                    <div class="puzzle-controls">
                        <button data-vlo-action="hint" class="btn-hint">Get Hint</button>
                        <button data-vlo-action="check" class="btn-check">Check Answer</button>
                    </div>
                    
                    <div class="feedback" data-vlo-feedback></div>
                </div>
            </div>

            <!-- Conversation Component -->
            <div data-vlo-conversation="lesson-dialogue"
                 :data-vlo-dialogues="JSON.stringify(dialogues)"
                 data-vlo-auto-advance="true"
                 data-vlo-delay="2000">
                
                <div class="conversation-container">
                    <div class="avatar" data-vlo-avatar>
                        <img :src="teacherAvatar" alt="Teacher" />
                    </div>
                    <div class="messages" data-vlo-messages></div>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
import { VLO } from 'vlo-library';

export default {
    name: 'LearningModule',
    data() {
        return {
            moduleTitle: 'Vocabulary Builder',
            wordList: 'javascript,framework,component,library,interface',
            teacherAvatar: '/images/teacher-avatar.png',
            dialogues: [
                {
                    speaker: 'Teacher',
                    message: 'Welcome to today\'s vocabulary lesson!'
                },
                {
                    speaker: 'Teacher',
                    message: 'Let\'s start with some key programming terms.'
                },
                {
                    speaker: 'Student',
                    message: 'I\'m ready to learn!'
                }
            ]
        };
    },
    mounted() {
        // Enhance the container with VLO
        VLO.enhanceElement(this.$refs.vloContainer, {
            onComplete: this.handleModuleComplete
        });
    },
    beforeUnmount() {
        VLO.destroyElement(this.$refs.vloContainer);
    },
    methods: {
        handleModuleComplete(event) {
            const { activityId, data } = event.detail;
            this.$emit('module-completed', {
                moduleId: this.moduleTitle,
                activityId,
                score: data.score,
                completed: data.completed
            });
            
            // Send to SCORM/xAPI
            VLO.tracking.trackActivity(activityId, data);
        }
    }
};
</script>

<style scoped>
.puzzle-container {
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    padding: 1rem;
    margin: 1rem 0;
}

.conversation-container {
    display: flex;
    gap: 1rem;
    margin: 1rem 0;
}

.avatar img {
    width: 50px;
    height: 50px;
    border-radius: 50%;
}

.messages {
    flex: 1;
    min-height: 100px;
}
</style>
```

Technical Specifications

Development Requirements

· Language: TypeScript 4.5+
· Build Tool: Rollup with tree-shaking
· Testing: Jest + Testing Library
· Linting: ESLint + Prettier
· Documentation: Storybook + TypeDoc

Browser Support

· Chrome 90+
· Firefox 88+
· Safari 14+
· Edge 90+

Package Distribution

```json
{
  "main": "dist/index.js",
  "module": "dist/index.esm.js",
  "types": "dist/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.esm.js",
      "require": "./dist/index.js"
    },
    "./activities": {
      "import": "./dist/activities.esm.js",
      "require": "./dist/activities.js"
    }
  }
}
```

Installation and Usage

```bash
# Install via npm
npm install vlo-library

# Or install specific components
npm install @vlo-library/activities
npm install @vlo-library/scorm
```

```javascript
// Full library
import { VLO } from 'vlo-library';
VLO.autoInit();

// Or individual components
import { SortableEnhancer, DroppableEnhancer } from 'vlo-library/activities';
import { SCORMAdapter } from 'vlo-library/scorm';

SortableEnhancer.init();
DroppableEnhancer.init();
```

Conclusion

This design provides a comprehensive foundation for building flexible, interactive virtual learning objects that give course builders complete control over HTML structure and styling while providing powerful interactive behavior through simple attribute-based configuration.

The library supports:

· ✅ Flexible HTML-first approach
· ✅ SCORM and xAPI compliance
· ✅ Framework agnostic (React, Vue, Angular, Vanilla JS)
· ✅ Accessibility by default
· ✅ Progressive enhancement
· ✅ TypeScript support
· ✅ Modular architecture

---

This document provides complete specifications for implementing the Virtual Learning Objects library. The design emphasizes flexibility, standards compliance, and ease of use for educational content creators.
