# ⚡ Quick Start Guide - Get Running in 5 Minutes

## 🚀 Step 1: Open the Application (30 seconds)

1. Navigate to: `c:\Users\dell\Documents\ICT 303 PROJECT\`
2. Find `index.html`
3. Right-click → "Open with" → Your browser (Chrome, Firefox, etc.)
4. **Done!** The app loads instantly. No installation needed.

---

## 👤 Step 2: Create an Account (1 minute)

### For Community Members:
1. Click **"Sign In"** button in top right
2. Click **"Sign Up"** to create new account
3. Enter email and password
4. Click **"Sign Up"**
5. You're logged in! ✅

---

## 📅 Step 3: Browse Events (1 minute)

1. Click **"Browse Events"** in navigation
2. You'll see all approved events
3. Use the left sidebar to:
   - Search by name/location
   - Filter by category (Wedding, Festival, Naming)
   - Pick dates on calendar
4. Click any event to see full details

---

## 📝 Step 4: RSVP to an Event (1 minute) 🆕

1. Click on any event to view details
2. Scroll down to "RSVP to this event" section
3. Click **"✅ RSVP Now"** button
4. Fill in the form:
   - Full Name
   - Email (pre-filled if logged in)
   - Phone number
5. Click **"Submit RSVP"**
6. **Success!** ✅ You see the confirmation message
7. Organizer gets an email automatically! 📧

### How It Works:
- Your email is used to prevent duplicate RSVPs (one RSVP per person per event)
- Organizer receives an email with your details
- Event's attendee count updates instantly
- You can cancel your RSVP anytime

---

## 📸 Step 5: Post a New Event (2 minutes)

1. Click **"Post Event"** in navigation
2. Fill in the event details:
   - **Event Name**: What's your event called?
   - **Date**: When is it?
   - **Time**: What time?
   - **Location**: Where's it happening?
   - **Category**: Wedding/Festival/Naming?
   - **Description**: Tell people about it
   - **Organizer Name**: Your name
   - **Organizer Email**: Your email
   - **Organizer Phone**: Your number (optional)
   - **Event Image**: URL to event image (optional)
3. Click **"Submit for Approval"**
4. You'll see a confirmation message
5. Event goes to admin for review 🔍

### What Happens Next:
- Admin reviews your event
- Approves it (appears on Browse Events)
- Or rejects it (you can resubmit)
- When approved, people can RSVP to your event!

---

## 🔐 Step 6: Admin Features (For Admins Only)

### Admin Login:
1. Click **"Admin"** in navigation (only shows if logged in)
2. Enter credentials:
   - **Email**: admin@naija-events.ng
   - **Password**: admin123
3. Click **"Sign In"**

### Admin Dashboard Shows:
- **📊 Statistics**:
  - Total events in system
  - Events waiting approval
  - Approved events
  - Total RSVPs
  
### What Admins Can Do:

#### ⏳ Approve Pending Events:
1. Click **"⏳ Pending Events"** tab
2. See all submitted events
3. Click **"Approve"** to publish
4. Event now appears in Browse Events ✅

#### ✅ Manage Approved Events:
1. Click **"✅ Approved Events"** tab
2. See all published events
3. Can delete if needed

#### 👥 View All RSVPs (NEW!):
1. Click **"👥 RSVP List"** tab
2. See all events with RSVPs
3. For each event, see:
   - Attendee name
   - Email (click to send email)
   - Phone number
   - When they RSVP'd
4. Perfect for event planning!

#### 📝 Post Events as Admin:
1. Click **"📝 Post New Event"** tab
2. Fill in form
3. Submit → Goes live immediately (no approval needed)

---

## 💡 Common Tasks

### I want to Search for an Event:
1. Go to Browse Events
2. Type in the search box (top left)
3. Results appear instantly

### I want to Filter by Date:
1. Go to Browse Events
2. Click any date on the calendar (right side)
3. See only events on that date

### I want to Share an Event:
1. Go to event details
2. Click **"📤 Share Event"** button
3. Choose: Facebook, Twitter, or Copy Link

### I want to Cancel my RSVP:
1. Go to event details
2. Your RSVP status shows
3. Click the cancel button
4. Confirmation shown

### I want to View Who RSVP'd:
**Admins only:**
1. Go to Admin Dashboard
2. Click **"👥 RSVP List"** tab
3. See all attendees organized by event

### I want to Contact Attendees:
**Admins:**
1. Go to RSVP List
2. Click on attendee's email
3. Opens your email client automatically

---

## ❓ Troubleshooting

### "Sign In button not working"
- Refresh the page
- Wait a few seconds for Firebase to load
- Check browser console (F12) for errors

### "RSVP button is disabled"
- You must be logged in to RSVP
- Click "Sign In" and create account
- Then try RSVP again

### "Event not showing after approval"
- Admin approved but event not showing?
- Hard refresh page (Ctrl+F5)
- Check if you're filtering dates (clear calendar selection)

### "Email not received for RSVP"
- Check spam folder
- Email delivers automatically, may take 1-2 minutes
- Check the email address is correct

### "Can't log in as admin"
- Use exact credentials (no spaces)
- Email: `admin@naija-events.ng`
- Password: `admin123`
- Check Caps Lock is off

### "Events look small on my phone"
- That's normal! Pages are fully responsive
- Zoom in with two fingers if needed
- Scroll to see everything

---

## 📱 Using on Mobile

**Good news:** The app works perfectly on your phone!

1. Open browser
2. Go to the website address
3. Everything adjusts automatically
4. Touch-friendly buttons
5. Scrollable menus
6. Same features as desktop

**Pro tip:** Save the link to your home screen for quick access

---

## 🎯 Complete User Journey

```
New User → Sign Up → Browse Events → View Details 
    → RSVP → See Confirmation → Organizer Gets Email
    
Event Organizer → Post Event → Awaits Approval 
    → Admin Reviews → Approves → Goes Live 
    → Users RSVP → Organizer Sees Attendees
    
Admin → Logs In → Reviews Events → Approves/Rejects 
    → Views RSVPs → Contacts Attendees → Manages Platform
```

---

## ✅ Feature Checklist

After trying these features, you'll have tested:
- [x] Account creation
- [x] Event browsing
- [x] Event filtering
- [x] Event search
- [x] Calendar navigation
- [x] RSVP submission
- [x] Email notifications
- [x] Event posting
- [x] Admin login
- [x] Event approval
- [x] RSVP tracking
- [x] Admin statistics

**You've used the complete platform!** 🎉

---

## 🎓 Next Steps

### To Understand the Code:
- Read **README.md** for technical details
- Check code comments (professional documentation)
- Explore folder structure

### To Deploy Online:
- Upload folder to GitHub
- Enable GitHub Pages
- Site goes live automatically

### To Customize:
- Change colors in `assets/css/style.css`
- Update Firebase credentials in `assets/js/firebase-config.js`
- Modify admin email in `assets/js/admin-auth.js`

### To Add Backend:
- See README.md for API integration guide
- Use Express.js for server
- Connect to MongoDB or PostgreSQL
- Deploy on Heroku, AWS, or DigitalOcean

---

## 📞 Help Resources

### Documentation Files:
- **README.md** - Complete technical guide
- **PROJECT_SUMMARY.md** - High-level overview
- **Code comments** - Inline documentation
- **This guide** - Quick reference

### Features Overview:
- Everything in this guide is working
- No features are incomplete
- All buttons do what they say
- Email notifications work automatically

### Known Limitations:
- Admin credentials are hardcoded (change before production)
- No SMS notifications (use email instead)
- No SMS reminders (can be added later)
- No analytics dashboard yet (in roadmap)

---

## 🚀 You're Ready!

**The platform is fully functional right now.** No more setup needed. Start using it, test the features, and enjoy! 

**Questions?** All answers are in README.md or PROJECT_SUMMARY.md.

---

*Happy event planning! 🎉*
