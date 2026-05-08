# 📖 Complete Development Guide & Report
## Building the Nigerian Community Events Platform from Scratch

**A detailed step-by-step guide for developers to understand and rebuild the application**

---

## Table of Contents

1. [Introduction](#introduction)
2. [Prerequisites & What You Need](#prerequisites--what-you-need)
3. [Development Environment Setup](#development-environment-setup)
4. [Project Structure & Folder Organization](#project-structure--folder-organization)
5. [Step-by-Step Development Process](#step-by-step-development-process)
6. [Core Module Implementation](#core-module-implementation)
7. [Database Design & Data Architecture](#database-design--data-architecture)
8. [Pages Implementation Details](#pages-implementation-details)
9. [Authentication System](#authentication-system)
10. [Feature Implementation Guides](#feature-implementation-guides)
11. [API Integration](#api-integration)
12. [Testing & Debugging](#testing--debugging)
13. [Deployment](#deployment)

---

## Introduction

This document explains how the **Nigerian Community Events Platform** was built from the ground up. It's designed for developers who want to understand the architecture and reproduce the application.

**What the app does:** A web platform where Nigerian community members can post events (weddings, festivals, naming ceremonies), people can discover and RSVP to events, and admins manage the platform.

**Technology Stack:** HTML5, CSS3, Vanilla JavaScript, Firebase (Firestore + Auth), EmailJS

**Why these choices?** No database setup needed, no server to manage, instant deployment, scalable, and everything works from day one.

---

## Prerequisites & What You Need

Before starting, you'll need:

### Required Software
- **A text editor** (VS Code recommended, but Notepad++ works too)
- **A web browser** (Chrome, Firefox, Safari - any modern browser)
- **Git** (optional but recommended for version control)
- **A Firebase account** (free tier is fine)
- **An EmailJS account** (free tier available)

### Knowledge Requirements
- Basic HTML & CSS understanding
- Basic JavaScript (functions, async/await)
- Understanding of REST API basics
- Command line basics (very minimal)

### Accounts You Need to Create
1. **Google/Firebase Account** - for database and authentication
2. **EmailJS Account** - for sending emails
3. **GitHub Account** (optional) - for code repository

---

## Development Environment Setup

### Step 1: Create Your Project Folder

```bash
# Using Command Prompt or PowerShell
mkdir "ICT 303 PROJECT"
cd "ICT 303 PROJECT"
```

Or just create a folder manually wherever you want on your computer.

### Step 2: Set Up Firebase

1. Go to **firebase.google.com**
2. Click "Get Started"
3. Click "Create a project" or "Add project"
4. Name it something like `naija-events`
5. Accept the terms and create

### Step 3: Enable Services in Firebase

**For Firestore Database:**
1. In Firebase Console, go to **Build** → **Firestore Database**
2. Click **Create database**
3. Choose **Start in test mode** (for development)
4. Select your closest region
5. Done! Database is ready

**For Authentication:**
1. Go to **Build** → **Authentication**
2. Click **Get started**
3. Under **Sign-in method**, click **Email/Password**
4. Enable it
5. Done!

**For Cloud Storage (for images):**
1. Go to **Build** → **Storage**
2. Click **Get started**
3. Choose **Start in test mode**
4. Select your region
5. Done!

### Step 4: Get Your Firebase Configuration

1. In Firebase Console, click **Settings** (gear icon) → **Project settings**
2. Scroll to **Your apps** section
3. Click **Web** (the `</>` icon)
4. Follow the setup instructions
5. Copy the **config object** - you'll need this

Your config looks like:
```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "YOUR_ID",
  appId: "YOUR_APP_ID"
};
```

### Step 5: Set Up EmailJS

1. Go to **emailjs.com**
2. Sign up with Gmail (easiest)
3. Go to **Dashboard**
4. Click **Add New Service** → Choose **Gmail**
5. Name it `service_naija_events`
6. Click **Connect Account** and authenticate
7. Create a new template:
   - Go to **Email Templates**
   - Click **Create New Template**
   - Name: `template_rsvp_notification`
   - Subject: `New RSVP for {{event_name}}`
   - HTML:
     ```html
     <h2>New RSVP for {{event_name}}</h2>
     <p><strong>Attendee:</strong> {{attendee_name}}</p>
     <p><strong>Email:</strong> {{attendee_email}}</p>
     <p><strong>Phone:</strong> {{attendee_phone}}</p>
     <p>Date/Time: {{created_at}}</p>
     ```
8. Save and note down your **User ID** from Account settings

---

## Project Structure & Folder Organization

Here's exactly how to organize your files:

```
ICT 303 PROJECT/
│
├── index.html                              ← Home page (landing)
├── README.md                               ← Documentation
├── QUICKSTART.md                           ← Quick start guide
├── PROJECT_SUMMARY.md                      ← Project overview
├── DEVELOPMENT_GUIDE.md                    ← This file
│
├── assets/
│   ├── css/
│   │   ├── style.css                       ← All styling (main)
│   │   └── responsive.css                  ← Mobile responsive
│   │
│   ├── js/
│   │   ├── firebase-config.js              ← Firebase setup & credentials
│   │   ├── auth.js                         ← Login/signup system
│   │   ├── admin-auth.js                   ← Admin role checking
│   │   ├── app.js                          ← Global utilities & home page
│   │   ├── data.js                         ← Sample data for testing
│   │   ├── event-details.js                ← Single event display
│   │   ├── event-list.js                   ← Event browsing & filtering
│   │   ├── post-event.js                   ← Event creation logic
│   │   ├── rsvp.js                         ← RSVP & email notifications
│   │   ├── admin-new.js                    ← Admin dashboard
│   │   └── user-auth.js                    ← User authentication helpers
│   │
│   └── images/
│       └── (event images from uploads)
│
├── pages/
│   ├── event-details.html                  ← View single event + RSVP
│   ├── event-list.html                     ← Browse all events
│   ├── post-event.html                     ← Post new event form
│   ├── admin.html                          ← Admin dashboard
│   └── auth.html                           ← Login/signup (optional)
│
└── (future folders)
    ├── api/                                ← For backend if needed
    └── tests/                              ← For unit tests
```

**Key Principle:** Keep HTML, CSS, and JavaScript separate. One JS file per feature/responsibility.

---

## Step-by-Step Development Process

### Phase 1: Basics (Days 1-2)

**Day 1: Set up the foundation**

1. Create the folder structure above
2. Create `index.html` with basic HTML5 boilerplate
3. Create `assets/css/style.css` with basic styling
4. Create `assets/js/firebase-config.js` with your Firebase credentials
5. Test by opening `index.html` in browser - should show your home page

**Day 2: Add navigation**

1. Add header with navigation menu to `index.html`
2. Add footer with links
3. Style with CSS
4. Create other HTML pages (event-list.html, post-event.html, etc.)
5. Test navigation works (links between pages)

### Phase 2: Authentication (Days 3-4)

**Day 3: Firebase Auth setup**

1. Create `assets/js/firebase-config.js`:
```javascript
// Initialize Firebase
const firebaseConfig = {
  // Your config here
};

firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const db = firebase.firestore();

// Expose globally
window.firebaseAuth = auth;
window.firebaseDb = db;
```

2. Create `assets/js/auth.js`:
```javascript
// Handle sign up
async function signUp(email, password) {
  try {
    const result = await firebase.auth().createUserWithEmailAndPassword(email, password);
    return { success: true, user: result.user };
  } catch (error) {
    return { success: false, message: error.message };
  }
}

// Handle sign in
async function signIn(email, password) {
  try {
    const result = await firebase.auth().signInWithEmailAndPassword(email, password);
    return { success: true, user: result.user };
  } catch (error) {
    return { success: false, message: error.message };
  }
}

// Handle logout
function logOut() {
  return firebase.auth().signOut();
}
```

3. Add auth modal to `index.html`
4. Test sign up and sign in

**Day 4: Show user status**

1. Update `auth.js` to show/hide elements based on login status
2. Add event listener for auth state changes:
```javascript
firebase.auth().onAuthStateChanged(user => {
  if (user) {
    // User is logged in
    document.getElementById('userEmail').textContent = user.email;
    document.getElementById('authLoggedOut').style.display = 'none';
    document.getElementById('authLoggedIn').style.display = 'block';
  } else {
    // User is logged out
    document.getElementById('authLoggedOut').style.display = 'block';
    document.getElementById('authLoggedIn').style.display = 'none';
  }
});
```

### Phase 3: Events Display (Days 5-7)

**Day 5: Create events collection and sample data**

1. In Firebase Console, create `events` collection manually with a few test documents
2. Create `assets/js/data.js` with sample event data:
```javascript
const SAMPLE_EVENTS = [
  {
    name: "John's Wedding",
    date: "2024-03-20T14:00",
    location: "Lagos, Nigeria",
    category: "Wedding",
    description: "Join us for a beautiful wedding celebration...",
    organizerName: "Mrs. Okafor",
    organizerEmail: "okafor@email.com",
    status: "approved",
    attendeeCount: 0
  }
  // More events...
];
```

**Day 6: Display events list**

1. Create `pages/event-list.html`
2. Create `assets/js/event-list.js`:
```javascript
async function loadEvents() {
  const snapshot = await db.collection('events')
    .where('status', '==', 'approved')
    .orderBy('date')
    .get();
  
  const events = [];
  snapshot.forEach(doc => {
    events.push({ id: doc.id, ...doc.data() });
  });
  
  displayEvents(events);
}

function displayEvents(events) {
  const container = document.getElementById('eventsContainer');
  container.innerHTML = events.map(event => `
    <div class="event-card">
      <h3>${event.name}</h3>
      <p>${event.date}</p>
      <p>${event.location}</p>
      <button onclick="viewEvent('${event.id}')">View Details</button>
    </div>
  `).join('');
}

document.addEventListener('DOMContentLoaded', loadEvents);
```

3. Test: Should load events from Firebase
4. Add search and filter functionality

**Day 7: Event details page**

1. Create `pages/event-details.html`
2. Create `assets/js/event-details.js` to load and display single event
3. Add ability to view full event info when clicked from list

### Phase 4: RSVP System (Days 8-9)

**Day 8: Create RSVP collection and logic**

1. In Firebase, create `rsvps` collection
2. Create `assets/js/rsvp.js`:
```javascript
async function addRSVP(eventId, rsvpData) {
  try {
    // Check for duplicate
    const existing = await db.collection('rsvps')
      .where('eventId', '==', eventId)
      .where('email', '==', rsvpData.email)
      .get();
    
    if (!existing.empty) {
      return { success: false, message: 'You already RSVP\'d!' };
    }
    
    // Add RSVP
    await db.collection('rsvps').add({
      eventId: eventId,
      name: rsvpData.name,
      email: rsvpData.email,
      phone: rsvpData.phone || '',
      createdAt: new Date().toISOString(),
      status: 'attending'
    });
    
    // Update event attendee count
    const event = await db.collection('events').doc(eventId).get();
    const newCount = (event.data().attendeeCount || 0) + 1;
    await db.collection('events').doc(eventId).update({
      attendeeCount: newCount
    });
    
    return { success: true, message: 'RSVP confirmed!' };
  } catch (error) {
    return { success: false, message: error.message };
  }
}
```

3. Add RSVP form to `event-details.html`

**Day 9: Email notifications**

1. Add EmailJS SDK to `event-details.html`:
```html
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4.0.0/dist/index.min.js"></script>
```

2. Initialize in `firebase-config.js`:
```javascript
emailjs.init('YOUR_EMAILJS_USER_ID');
```

3. Add email function in `rsvp.js`:
```javascript
async function sendRSVPNotification(eventId, eventName, organizerEmail, attendeeData) {
  try {
    await emailjs.send('service_naija_events', 'template_rsvp_notification', {
      to_email: organizerEmail,
      event_name: eventName,
      attendee_name: attendeeData.name,
      attendee_email: attendeeData.email,
      attendee_phone: attendeeData.phone,
      created_at: new Date().toLocaleString()
    });
    console.log('Email sent successfully');
  } catch (error) {
    console.error('Email send failed:', error);
  }
}
```

4. Call this when RSVP is added

### Phase 5: Event Creation (Day 10)

1. Create `pages/post-event.html` with form
2. Create form submission handler in `pages/post-event.html`:
```javascript
document.getElementById('postEventForm').addEventListener('submit', async (e) => {
  e.preventDefault();
  
  const formData = {
    name: document.getElementById('eventTitle').value,
    date: document.getElementById('eventDate').value,
    location: document.getElementById('eventLocation').value,
    category: document.getElementById('eventCategory').value,
    description: document.getElementById('eventDescription').value,
    organizerName: document.getElementById('organizerName').value,
    organizerEmail: document.getElementById('organizerEmail').value,
    status: 'pending',
    attendeeCount: 0,
    createdAt: new Date().toISOString()
  };
  
  await db.collection('events').add(formData);
  alert('Event submitted for approval!');
});
```

### Phase 6: Admin Panel (Days 11-12)

**Day 11: Admin authentication**

1. Create `assets/js/admin-auth.js`:
```javascript
const ADMIN_EMAIL = 'admin@naija-events.ng';

function isUserAdmin(user) {
  return user && user.email === ADMIN_EMAIL;
}
```

2. Add admin check on page load

**Day 12: Admin dashboard**

1. Create `pages/admin.html` with tabs for:
   - Pending events (approve/reject)
   - Approved events (manage)
   - RSVP list (see attendees)

2. Create `assets/js/admin-new.js`:
```javascript
async function loadPendingEvents() {
  const snapshot = await db.collection('events')
    .where('status', '==', 'pending')
    .get();
  
  return snapshot.docs.map(doc => ({
    id: doc.id,
    ...doc.data()
  }));
}

async function approveEvent(eventId) {
  await db.collection('events').doc(eventId).update({
    status: 'approved'
  });
  alert('Event approved!');
}

async function loadRsvpList() {
  const snapshot = await db.collection('rsvps').get();
  return snapshot.docs.map(doc => ({
    id: doc.id,
    ...doc.data()
  }));
}
```

---

## Core Module Implementation

### Module 1: Firebase Configuration (`firebase-config.js`)

**What it does:** Initializes Firebase and exposes services globally

**How to build it:**
```javascript
// Your Firebase credentials
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef123456"
};

// Initialize Firebase
firebase.initializeApp(firebaseConfig);

// Get services
const auth = firebase.auth();
const db = firebase.firestore();
const storage = firebase.storage();

// Expose globally so other scripts can use them
window.firebaseAuth = auth;
window.firebaseDb = db;
window.firebaseStorage = storage;

console.log('✓ Firebase initialized successfully');
```

**Key points:**
- This runs first before any other scripts
- All other files use `window.firebaseDb` instead of importing
- If Firebase doesn't initialize, the whole app breaks
- Always add error handling

### Module 2: Authentication (`auth.js`)

**What it does:** Manages user login, signup, logout

**Functions you need:**
```javascript
function initializeAuthModule() {
  // Listen for auth state changes
  firebase.auth().onAuthStateChanged(handleAuthStateChange);
}

function handleAuthStateChange(user) {
  if (user) {
    // User logged in
    console.log('User logged in:', user.email);
    document.getElementById('userEmail').textContent = user.email;
    // Show/hide UI elements
  } else {
    // User logged out
    console.log('User logged out');
    // Update UI
  }
}

async function handleUserSignUp(email, password) {
  try {
    const result = await firebase.auth().createUserWithEmailAndPassword(email, password);
    console.log('✓ User created:', result.user.email);
    return { success: true };
  } catch (error) {
    console.error('✗ Sign up error:', error.message);
    return { success: false, message: error.message };
  }
}

async function handleUserLogIn(email, password) {
  try {
    const result = await firebase.auth().signInWithEmailAndPassword(email, password);
    console.log('✓ User logged in:', result.user.email);
    return { success: true };
  } catch (error) {
    console.error('✗ Login error:', error.message);
    return { success: false, message: error.message };
  }
}

async function handleUserLogOut() {
  try {
    await firebase.auth().signOut();
    console.log('✓ User logged out');
  } catch (error) {
    console.error('✗ Logout error:', error);
  }
}
```

**How HTML uses it:**
```html
<!-- Auth Modal -->
<div id="authModal">
  <form onsubmit="handleAuthSubmit(event)">
    <input type="email" id="authEmail">
    <input type="password" id="authPassword">
    <button type="submit">Sign In</button>
  </form>
</div>

<script>
function handleAuthSubmit(e) {
  e.preventDefault();
  const email = document.getElementById('authEmail').value;
  const password = document.getElementById('authPassword').value;
  handleUserLogIn(email, password);
}
</script>
```

### Module 3: Event List (`event-list.js`)

**What it does:** Displays all approved events with search & filter

**Step-by-step:**

1. Wait for Firebase to load:
```javascript
let attempts = 0;
while (!window.firebaseDb && attempts < 50) {
  await new Promise(resolve => setTimeout(resolve, 100));
  attempts++;
}
```

2. Load events from database:
```javascript
async function loadApprovedEvents() {
  const snapshot = await window.firebaseDb
    .collection('events')
    .where('status', '==', 'approved')
    .orderBy('date')
    .get();
  
  return snapshot.docs.map(doc => ({
    id: doc.id,
    ...doc.data()
  }));
}
```

3. Display in HTML:
```javascript
function displayEvents(events) {
  const container = document.getElementById('eventsContainer');
  
  const html = events.map(event => `
    <div class="event-card">
      <img src="${event.imageUrl}">
      <h3>${event.name}</h3>
      <p>📅 ${formatDate(event.date)}</p>
      <p>📍 ${event.location}</p>
      <p>👥 ${event.attendeeCount} attending</p>
      <button onclick="goToEvent('${event.id}')">View</button>
    </div>
  `).join('');
  
  container.innerHTML = html;
}
```

4. Add search functionality:
```javascript
function searchEvents(allEvents, searchTerm) {
  return allEvents.filter(event =>
    event.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
    event.location.toLowerCase().includes(searchTerm.toLowerCase())
  );
}

document.getElementById('searchBox').addEventListener('input', (e) => {
  const filtered = searchEvents(allEvents, e.target.value);
  displayEvents(filtered);
});
```

### Module 4: Event Details (`event-details.js`)

**What it does:** Show full event info and RSVP form

**Step-by-step:**

1. Get event ID from URL:
```javascript
const urlParams = new URLSearchParams(window.location.search);
const eventId = urlParams.get('id');
```

2. Load from Firebase:
```javascript
async function loadEventFromFirestore(eventId) {
  const doc = await window.firebaseDb.collection('events').doc(eventId).get();
  
  if (!doc.exists) {
    return null;
  }
  
  return { id: doc.id, ...doc.data() };
}
```

3. Display:
```javascript
function displayEventDetails(event) {
  const html = `
    <div class="event-detail">
      <img src="${event.imageUrl}">
      <h1>${event.name}</h1>
      <p>${event.description}</p>
      <p>📅 ${event.date}</p>
      <p>📍 ${event.location}</p>
      <p>👤 ${event.organizerName}</p>
      <p>📧 ${event.organizerEmail}</p>
    </div>
  `;
  
  document.getElementById('container').innerHTML = html;
}
```

4. Add RSVP form submission handling

### Module 5: RSVP System (`rsvp.js`)

**What it does:** Handle RSVP submissions and send emails

**Core functions:**

```javascript
// 1. Add RSVP to database
async function addRSVP(eventId, rsvpData) {
  // Check for duplicate
  const existing = await window.firebaseDb.collection('rsvps')
    .where('eventId', '==', eventId)
    .where('email', '==', rsvpData.email)
    .get();
  
  if (!existing.empty) {
    return { success: false, message: 'Already RSVP\'d' };
  }
  
  // Add RSVP record
  const rsvpRef = await window.firebaseDb.collection('rsvps').add({
    eventId: eventId,
    name: rsvpData.name,
    email: rsvpData.email,
    phone: rsvpData.phone || '',
    createdAt: new Date().toISOString(),
    status: 'attending'
  });
  
  // Update event count
  await updateEventAttendeeCount(eventId);
  
  return { success: true, message: 'RSVP confirmed!' };
}

// 2. Update event attendee count
async function updateEventAttendeeCount(eventId) {
  const rsvps = await window.firebaseDb.collection('rsvps')
    .where('eventId', '==', eventId)
    .get();
  
  const count = rsvps.size;
  
  await window.firebaseDb.collection('events').doc(eventId).update({
    attendeeCount: count
  });
}

// 3. Get RSVPs for an event
async function getEventRSVPs(eventId) {
  const snapshot = await window.firebaseDb.collection('rsvps')
    .where('eventId', '==', eventId)
    .get();
  
  return snapshot.docs.map(doc => ({
    id: doc.id,
    ...doc.data()
  }));
}

// 4. Send email notification
async function sendRSVPNotification(eventId, eventName, organizerEmail, attendeeData) {
  try {
    await emailjs.send('service_naija_events', 'template_rsvp_notification', {
      to_email: organizerEmail,
      event_name: eventName,
      attendee_name: attendeeData.name,
      attendee_email: attendeeData.email,
      attendee_phone: attendeeData.phone || 'Not provided',
      created_at: new Date().toLocaleString()
    });
    console.log('✓ Notification email sent');
  } catch (error) {
    console.error('✗ Email failed:', error);
  }
}
```

---

## Database Design & Data Architecture

### Events Collection Structure

**Collection name:** `events`

**Document structure:**
```
Document ID: auto-generated (abc123def...)
├── name: "John's Wedding" (string)
├── date: "2024-03-20T14:00" (ISO datetime)
├── time: "14:00" (string, for display)
├── location: "Eko Hotels, Lagos" (string)
├── category: "Wedding" (string enum: Wedding, Festival, Naming, etc.)
├── description: "A beautiful wedding..." (string, long)
├── organizerName: "Mrs. Okafor" (string)
├── organizerEmail: "okafor@email.com" (string, indexed)
├── organizerPhone: "+234812345678" (string, optional)
├── imageUrl: "https://storage.../image.jpg" (string, optional)
├── status: "approved" (string enum: pending, approved, rejected)
├── attendeeCount: 45 (number)
├── createdAt: "2024-03-01" (string date)
└── updatedAt: "2024-03-10" (string date)
```

**Indexes needed:**
- `status + createdAt` (for querying pending events)
- `organizerEmail` (for finding organizer's events)
- `date` (for sorting by date)

### RSVPs Collection Structure

**Collection name:** `rsvps`

**Document structure:**
```
Document ID: auto-generated
├── eventId: "abc123..." (string, foreign key to events)
├── userId: "user789..." (string, from Firebase Auth)
├── name: "Chima Eze" (string)
├── email: "chima@email.com" (string, indexed)
├── phone: "+234901234567" (string)
├── createdAt: "2024-03-05T10:30:00" (ISO datetime)
└── status: "confirmed" (string)
```

**Indexes needed:**
- `eventId + email` (to check for duplicate RSVPs)
- `eventId` (to get all RSVPs for event)

### How Data Flows

**Flow 1: User Posts Event**
```
User fills form → JavaScript collects data → 
  Validates locally → Sends to Firestore → 
  Document created with status='pending' → 
  Admin sees in pending list
```

**Flow 2: User RSVPs**
```
User clicks RSVP button → 
  Check: Is user logged in? (if not, show error) →
  Check: Has email already RSVP'd to this event? →
  Add document to rsvps collection →
  Get all RSVPs for this event →
  Count them → Update event's attendeeCount →
  Trigger email notification to organizer →
  Show success message
```

**Flow 3: Admin Approves Event**
```
Admin logs in → Firebase verifies email=admin@naija-events.ng →
  Query: all events where status='pending' →
  Display list →
  Admin clicks approve →
  Update event document: status='pending' → status='approved' →
  Firestore real-time listener on Browse Events page triggers →
  New event appears for users to see
```

---

## Pages Implementation Details

### Home Page (`index.html`)

**Purpose:** Landing page, intro to platform

**Structure:**
```html
1. Header with navigation
   - Logo
   - Links: Browse Events, Post Event, Admin
   - Sign In/Out button
   - Mobile menu toggle

2. Hero Section
   - Big title/tagline
   - Search box for quick search
   - Call-to-action buttons

3. Featured Events Section
   - Show 3-4 popular events
   - Quick view buttons

4. About Section
   - Explain what the platform does
   - Key features

5. Footer
   - Links
   - Contact info
   - Social media
```

**JavaScript needed:**
- Initialize auth module on load
- Load featured events
- Handle search on hero search box
- Mobile menu toggle

### Browse Events Page (`pages/event-list.html`)

**Purpose:** Show all events, search & filter

**Structure:**
```html
1. Sidebar (Left)
   - Search box
   - Category filter
   - Calendar date picker
   - Clear filters button

2. Main area (Right)
   - Event cards grid
   - Sort options
   - Results count

3. Each event card shows:
   - Image
   - Title
   - Date/time
   - Location
   - Category
   - Attendee count
   - "View" button
```

**JavaScript logic:**
```javascript
// On load:
1. Wait for Firebase
2. Query all events where status='approved'
3. Display in grid

// On search:
1. Filter loaded events by name/location (client-side)
2. Re-display

// On date filter:
1. Filter by selected date
2. Re-display

// On category filter:
1. Filter by category
2. Re-display
```

### Event Details Page (`pages/event-details.html`)

**Purpose:** Show full event info and RSVP form

**Structure:**
```html
1. Hero Image Section
   - Large event image
   - Status badge

2. Event Info Section
   - Title
   - Date/time with icons
   - Location
   - Category
   - Attendee count
   - Description

3. Organizer Card
   - Organizer name
   - Contact email
   - Contact phone
   - Maybe a "Message" button

4. RSVP Section
   - RSVP form with:
     - Name input
     - Email input
     - Phone input (optional)
     - Submit button
   - Success/error message area
   - Attendee list (show first 5 attendees)

5. Share Section
   - Share on Facebook
   - Share on Twitter
   - Copy link button
```

**JavaScript flow:**
```javascript
1. Extract event ID from URL
2. If event in session storage, use it (fast)
3. Otherwise query Firestore by ID
4. Display event info
5. Get RSVP count and display
6. Get RSVPs list and show attendees
7. When form submitted:
   - Check user is logged in (if not, show "please sign in")
   - Validate form fields
   - Call addRSVP()
   - If success: show message, reload page
   - If error: show error message
```

### Post Event Page (`pages/post-event.html`)

**Purpose:** Form to create new event

**Form fields:**
```
Event Details:
- Event Title * (required)
- Description * (required, min 10 chars)
- Category * (dropdown: Wedding, Festival, Naming, etc.)
- Event Image (file upload, optional)

Date & Time:
- Date * (date picker)
- Time * (time picker)

Location:
- Location/Venue * (text, required)

Organizer Info:
- Your Name * (required)
- Your Email * (required, validated)
- Your Phone (optional)

Terms:
- I agree checkbox * (required)
- Submit button
```

**JavaScript handling:**
```javascript
1. On form submit:
   - Extract all values
   - Validate:
     * Title length >= 3
     * Description length >= 10
     * Date is in future (optional)
     * Email has @
     * All required fields filled
   - If image uploaded:
     * Upload to Firebase Storage
     * Get URL
   - Create event object
   - Add to Firestore with status='pending'
   - Show success message
   - Redirect to events list

2. Image upload handling:
   - Show preview as user selects file
   - On submit, upload to storage
   - Handle progress/errors
   - Get download URL
```

### Admin Dashboard (`pages/admin.html`)

**Purpose:** Manage platform

**Sections:**

**1. Login (if not admin)**
```html
Email input
Password input
Sign In button
```

**2. Statistics Box (if admin)**
- Total events
- Pending events count
- Approved events count
- Total RSVPs

**3. Tabs:**

**Pending Events Tab:**
- List of events with status='pending'
- For each: title, date, organizer, description
- Approve button (status → pending to approved)
- Reject button (status → rejected)

**Approved Events Tab:**
- List of events with status='approved'
- For each: title, date, organizer, RSVP count
- Delete button

**RSVP List Tab:**
- Table showing all RSVPs
- Columns: Event Name, Attendee Name, Email (clickable), Phone, Date/Time
- Grouped by event
- Click email to open email client

**Post Event Tab:**
- Same form as post-event.html
- But when submitted, goes live immediately (no pending)

**JavaScript:**
```javascript
1. On load:
   - Check if user is admin (email == 'admin@naija-events.ng')
   - If not, show login form
   - If yes, show dashboard

2. Pending tab:
   - Query events where status='pending'
   - Display list
   - On approve: update status to 'approved'
   - On reject: update status to 'rejected'

3. RSVP tab:
   - Query all rsvps
   - Fetch associated event names
   - Display in table
   - Group by event

4. Post event tab:
   - Same as post-event.html but status='approved' directly
```

---

## Authentication System

### How Login Works

**Step 1: User clicks "Sign In"**
```javascript
// Open modal with login form
function openAuthModal() {
  document.getElementById('authModal').style.display = 'flex';
}
```

**Step 2: User enters email & password**
```html
<form onsubmit="handleAuthSubmit(event)">
  <input type="email" id="authEmail" placeholder="Email">
  <input type="password" id="authPassword" placeholder="Password">
  <button type="submit">Sign In</button>
</form>
```

**Step 3: JavaScript handles submission**
```javascript
async function handleAuthSubmit(event) {
  event.preventDefault();
  
  const email = document.getElementById('authEmail').value;
  const password = document.getElementById('authPassword').value;
  
  try {
    // Call Firebase to authenticate
    const result = await firebase.auth()
      .signInWithEmailAndPassword(email, password);
    
    console.log('✓ User logged in:', result.user.email);
    
    // Close modal
    closeAuthModal();
    
    // Firebase triggers onAuthStateChanged listener
    // Which updates UI automatically
    
  } catch (error) {
    console.error('✗ Login failed:', error.message);
    // Show error to user
    showAuthError(error.message);
  }
}
```

**Step 4: Firebase fires onAuthStateChanged**
```javascript
firebase.auth().onAuthStateChanged(function(user) {
  if (user) {
    // User is logged in
    console.log('User:', user.email);
    
    // Update UI
    document.getElementById('userEmail').textContent = user.email;
    document.getElementById('authLoggedOut').style.display = 'none';
    document.getElementById('authLoggedIn').style.display = 'block';
    
  } else {
    // User is logged out
    console.log('No user logged in');
    
    // Update UI
    document.getElementById('authLoggedOut').style.display = 'block';
    document.getElementById('authLoggedIn').style.display = 'none';
  }
});
```

### How Admin Access Works

**Check 1: Is user authenticated?**
```javascript
const user = firebase.auth().currentUser;
if (!user) {
  redirect to login;
}
```

**Check 2: Is user an admin?**
```javascript
const ADMIN_EMAIL = 'admin@naija-events.ng';
if (user.email !== ADMIN_EMAIL) {
  show error "Not authorized";
}
```

**Complete check:**
```javascript
function checkAdminAccess() {
  const user = firebase.auth().currentUser;
  
  if (!user) {
    document.getElementById('adminContent').innerHTML = '<p>Please log in</p>';
    return false;
  }
  
  if (user.email !== 'admin@naija-events.ng') {
    document.getElementById('adminContent').innerHTML = '<p>You are not authorized to access this page</p>';
    return false;
  }
  
  return true;
}
```

---

## Feature Implementation Guides

### Feature 1: Image Upload

**HTML:**
```html
<input type="file" id="eventImage" accept="image/*">
<div id="imagePreview"></div>
```

**JavaScript - Show preview:**
```javascript
document.getElementById('eventImage').addEventListener('change', (e) => {
  const file = e.target.files[0];
  if (file) {
    const reader = new FileReader();
    reader.onload = (event) => {
      document.getElementById('imagePreview').innerHTML =
        `<img src="${event.target.result}" style="max-width: 200px;">`;
    };
    reader.readAsDataURL(file);
  }
});
```

**JavaScript - Upload on form submit:**
```javascript
async function uploadImage(file) {
  if (!file) return null;
  
  const timestamp = Date.now();
  const fileName = `events/${timestamp}_${file.name}`;
  const storageRef = firebase.storage().ref(fileName);
  
  // Upload
  const snapshot = await storageRef.put(file);
  
  // Get URL
  const url = await storageRef.getDownloadURL();
  
  return url;
}

// In form submit:
const imageUrl = await uploadImage(imageFile);

// Then include in event data:
const eventData = {
  name: title,
  imageUrl: imageUrl,
  // ... other fields
};
```

### Feature 2: Email Notifications

**Setup (in firebase-config.js):**
```javascript
emailjs.init('YOUR_EMAILJS_USER_ID');
```

**Send email:**
```javascript
async function sendRSVPNotification(eventName, organizerEmail, attendee) {
  try {
    const response = await emailjs.send(
      'service_naija_events',          // Your service ID
      'template_rsvp_notification',    // Your template ID
      {
        to_email: organizerEmail,
        event_name: eventName,
        attendee_name: attendee.name,
        attendee_email: attendee.email,
        attendee_phone: attendee.phone
      }
    );
    
    console.log('✓ Email sent:', response.status);
    
  } catch (error) {
    console.error('✗ Email failed:', error);
    // Don't fail the whole RSVP if email fails
  }
}
```

### Feature 3: Real-time Updates

**Listen for changes to a collection:**
```javascript
// Everytime rsvps collection changes, callback is called
window.firebaseDb.collection('rsvps')
  .where('eventId', '==', eventId)
  .onSnapshot((snapshot) => {
    // Recalculate count
    const count = snapshot.size;
    
    // Update event's attendeeCount
    window.firebaseDb.collection('events')
      .doc(eventId)
      .update({ attendeeCount: count });
    
    // Update UI
    document.getElementById('attendeeCount').textContent = count;
  });
```

### Feature 4: Search Functionality

**Client-side search (fast):**
```javascript
function searchEvents(allEvents, query) {
  return allEvents.filter(event =>
    event.name.toLowerCase().includes(query.toLowerCase()) ||
    event.location.toLowerCase().includes(query.toLowerCase())
  );
}

// On input change:
document.getElementById('searchBox').addEventListener('input', (e) => {
  const filtered = searchEvents(allEvents, e.target.value);
  displayEvents(filtered);
});
```

### Feature 5: Filter by Category

**HTML:**
```html
<select id="categoryFilter">
  <option value="">All Categories</option>
  <option value="Wedding">Wedding</option>
  <option value="Festival">Festival</option>
  <option value="Naming">Naming Ceremony</option>
</select>
```

**JavaScript:**
```javascript
function filterByCategory(events, category) {
  if (!category) return events;
  return events.filter(e => e.category === category);
}

document.getElementById('categoryFilter').addEventListener('change', (e) => {
  const filtered = filterByCategory(allEvents, e.target.value);
  displayEvents(filtered);
});
```

---

## API Integration

### Firebase Firestore Queries

**Read (Get) Operations:**

```javascript
// Get single document
const doc = await db.collection('events').doc('eventId').get();
const event = doc.data();

// Get all documents in collection
const snapshot = await db.collection('events').get();
const events = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));

// Query with WHERE clause
const snapshot = await db.collection('events')
  .where('status', '==', 'approved')
  .get();

// Query with multiple conditions
const snapshot = await db.collection('rsvps')
  .where('eventId', '==', 'event123')
  .where('email', '==', 'user@email.com')
  .get();

// Order and limit
const snapshot = await db.collection('events')
  .where('status', '==', 'approved')
  .orderBy('date', 'desc')
  .limit(10)
  .get();
```

**Write (Add/Update) Operations:**

```javascript
// Add new document (auto-generated ID)
const ref = await db.collection('events').add({
  name: 'Event Name',
  date: '2024-03-20',
  status: 'pending'
});
const newId = ref.id;

// Set document (overwrites)
await db.collection('events').doc('eventId').set({
  name: 'Event Name',
  date: '2024-03-20'
});

// Update document (merges with existing)
await db.collection('events').doc('eventId').update({
  status: 'approved',
  updatedAt: new Date().toISOString()
});

// Delete document
await db.collection('events').doc('eventId').delete();

// Delete field
await db.collection('events').doc('eventId').update({
  imageUrl: firebase.firestore.FieldValue.delete()
});
```

### EmailJS API

**Send email:**
```javascript
emailjs.send(
  serviceID,      // 'service_naija_events'
  templateID,     // 'template_rsvp_notification'
  templateParams  // Object with {to_email, event_name, etc}
);
```

**Template variables:**
In your EmailJS template, use double braces:
```
Hello {{to_email}},

You have a new RSVP for {{event_name}}!

Attendee: {{attendee_name}}
Email: {{attendee_email}}
Phone: {{attendee_phone}}

Thanks!
```

---

## Testing & Debugging

### Common Issues & Solutions

**Issue 1: "Firebase not available"**
```
Cause: Firebase-config.js loaded after other scripts
Solution: Make sure firebase-config.js is loaded FIRST in HTML
Always add this polling in other scripts:
  let attempts = 0;
  while (!window.firebaseDb && attempts < 50) {
    await new Promise(resolve => setTimeout(resolve, 100));
    attempts++;
  }
```

**Issue 2: "RSVP not saving"**
```
Cause: User not logged in, or duplicate, or validation error
Debug: Check browser console for error message
Solution: Always check validation:
  - Is user logged in?
  - Has user already RSVP'd?
  - All required fields filled?
```

**Issue 3: "Email not sending"**
```
Cause: EmailJS not initialized, or wrong template ID, or rate limited
Debug: Check emailjs response in console
Solution: 
  - Verify emailjs.init() called with right user ID
  - Check template ID is correct
  - Wait 5 minutes if rate limited (free tier has limits)
```

**Issue 4: "Image not uploading"**
```
Cause: Storage rules blocking, or file too large
Debug: Check browser console for error
Solution:
  - Check Firebase Storage rules allow uploads
  - Compress image before uploading
  - Check file size < 10MB
```

### How to Debug

**1. Open Browser Console (F12)**
```
Console shows:
- ✓ messages (green checkmarks) = success
- ✗ messages (red X) = errors
- Click on them to see full error
```

**2. Check Network Tab**
```
Shows API calls to Firebase:
- Look for 201 (created), 200 (success)
- Look for 400 (bad request), 401 (auth error)
```

**3. Check Application Tab**
```
Shows stored data:
- Look for session storage
- Look for any cached data
- Check cookies
```

**4. Use console.log() to debug**
```javascript
// Before Firebase call:
console.log('About to save event:', eventData);

// After Firebase call:
console.log('Event saved with ID:', docRef.id);

// In error handler:
console.error('Full error:', error, error.stack);
```

---

## Deployment

### Deploy to Firebase Hosting

**Step 1: Set up Firebase CLI**
```bash
# Install Node.js first
# Then install Firebase CLI
npm install -g firebase-tools

# Login to Firebase
firebase login

# Initialize hosting
firebase init hosting
```

**Step 2: Configure firebase.json**
```json
{
  "hosting": {
    "public": ".",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "rewrites": [
      {
        "source": "/**",
        "destination": "/index.html"
      }
    ]
  }
}
```

**Step 3: Deploy**
```bash
firebase deploy

# Your site is now live at: https://yourproject.web.app
```

### Alternative: Deploy to GitHub Pages

**Step 1: Create GitHub repo**
- Create account on github.com
- Create new repository named `naija-events`

**Step 2: Push code**
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/naija-events.git
git push -u origin main
```

**Step 3: Enable GitHub Pages**
- Go to repo settings
- Scroll to "GitHub Pages"
- Choose "main branch"
- Site lives at: https://YOUR_USERNAME.github.io/naija-events

### Deploy to Netlify

**Step 1: Connect repo**
- Go to netlify.com
- Click "New site from Git"
- Choose your GitHub repo

**Step 2: Configure**
- Build command: (leave empty)
- Publish directory: `.`

**Step 3: Deploy**
- Click "Deploy site"
- Gets auto-deployed every time you push to GitHub

---

## Conclusion

This development guide covers the complete journey of building the Nigerian Community Events Platform from scratch. The key principles are:

1. **Start Simple:** Basic structure first, features later
2. **One Feature at a Time:** Complete RSVP before doing admin dashboard
3. **Test As You Build:** Don't wait until the end
4. **Keep Code Organized:** One file per responsibility
5. **Document Your Code:** Comments help future developers
6. **Handle Errors Gracefully:** Show helpful messages to users
7. **Think About Data First:** Good database structure = easier development

The platform demonstrates how to build a complete web application with:
- User authentication
- Real-time database
- Email notifications
- Image uploads
- Admin management
- Responsive design

**Total development time:** 2-3 weeks for an experienced developer, 4-6 weeks for beginners.

**Maintenance:** Updates mostly involve adding new features or fixing edge cases.

**Scaling:** As users grow, upgrade Firebase plan and optimize queries.

---

*Follow this guide step-by-step and you'll have a complete, working events platform in no time!*

**Happy coding! 🚀**
