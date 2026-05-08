# Feature #5: Event Notifications - Specification

## 🎯 Feature Overview

Send automated notifications to users for event reminders, RSVP confirmations, and event updates. Users can manage their notification preferences.

**Status:** IN PROGRESS 🔄

---

## 📋 Feature Requirements

### Core Functionality

#### 1. **Notification Types**
- **RSVP Confirmation** - When user successfully RSVPs to an event
- **Event Reminder** - 1 day before event
- **Event Update** - When event organizer updates event details
- **Event Cancelled** - When event is cancelled
- **New Comments** - When someone replies to your comment (future)

#### 2. **Notification Channels**
- **In-App Notifications** - Bell icon with unread count in header
- **Browser Notifications** - Desktop push notifications (optional)
- **Email Notifications** - Email delivery to user's email address

#### 3. **Notification Preferences**
- Users can toggle notification types on/off
- Users can choose delivery method (in-app, email, both)
- Users can set reminder times (day before, 2 hours before)
- Users can mute notifications for specific events

#### 4. **Notification Management**
- View notification history
- Mark notifications as read/unread
- Delete notifications
- Clear all notifications

---

## 🏗️ Implementation Plan

### Step 1: Database Schema

**Firestore Collection: `notifications`**
```javascript
{
  notificationId: string (auto-generated)
  userId: string (recipient user ID)
  type: string (rsvp_confirmation, event_reminder, event_update, event_cancelled)
  eventId: string (reference to event)
  eventName: string (denormalized for display)
  organizerId: string (who triggered notification)
  title: string (notification title)
  message: string (notification message)
  createdAt: timestamp
  readAt: timestamp (null if unread)
  actionUrl: string (link to event)
  metadata: object (additional data)
}
```

**Firestore Collection: `notificationPreferences`**
```javascript
{
  userId: string (unique)
  emailNotifications: boolean (default: true)
  inAppNotifications: boolean (default: true)
  reminderTime: string (1day, 2hours, 30mins - default: 1day)
  mutedEvents: array of eventIds
  notificationTypes: {
    rsvpConfirmation: boolean
    eventReminder: boolean
    eventUpdate: boolean
    eventCancelled: boolean
  }
}
```

### Step 2: Frontend Components

**Notification Bell in Header**
- Show unread notification count
- Click to open notification panel
- Dropdown showing recent notifications

**Notification Panel**
- List of all notifications (paginated)
- Mark as read/unread
- Delete individual notifications
- View notification details

**Notification Settings Page**
- Toggle notification types
- Choose delivery methods
- Set reminder times
- Manage muted events

### Step 3: Backend Logic (Cloud Functions - Future)

When an event is created/updated:
- Check user preferences
- Queue notification to be sent
- Send at appropriate time

---

## 🎨 UI Components

### Notification Bell (Header)
```html
<div class="notification-bell">
  <button class="bell-icon" id="notificationBell">🔔</button>
  <span class="notification-count" id="notificationCount">3</span>
  
  <div class="notification-panel" id="notificationPanel" style="display: none;">
    <div class="panel-header">
      <h3>Notifications</h3>
      <button class="clear-all">Clear All</button>
    </div>
    <div class="notifications-list" id="notificationsList">
      <!-- Notifications here -->
    </div>
  </div>
</div>
```

### Notification Item
```html
<div class="notification-item unread">
  <div class="notification-icon">🎉</div>
  <div class="notification-content">
    <strong>Event RSVP Confirmed</strong>
    <p>Your RSVP to "Wedding Celebration" has been confirmed</p>
    <small>2 hours ago</small>
  </div>
  <button class="mark-read">✓</button>
  <button class="delete">×</button>
</div>
```

### Settings Page
```html
<div class="notification-settings">
  <h2>Notification Preferences</h2>
  
  <div class="settings-section">
    <h3>Delivery Method</h3>
    <label>
      <input type="checkbox" id="emailNotif" checked>
      Email Notifications
    </label>
    <label>
      <input type="checkbox" id="inAppNotif" checked>
      In-App Notifications
    </label>
  </div>
  
  <div class="settings-section">
    <h3>Reminder Timing</h3>
    <select id="reminderTime">
      <option value="30mins">30 minutes before</option>
      <option value="2hours">2 hours before</option>
      <option value="1day" selected>1 day before</option>
    </select>
  </div>
  
  <div class="settings-section">
    <h3>Notification Types</h3>
    <label>
      <input type="checkbox" id="rsvpNotif" checked>
      RSVP Confirmations
    </label>
    <label>
      <input type="checkbox" id="reminderNotif" checked>
      Event Reminders
    </label>
    <label>
      <input type="checkbox" id="updateNotif" checked>
      Event Updates
    </label>
    <label>
      <input type="checkbox" id="cancelNotif" checked>
      Event Cancellations
    </label>
  </div>
  
  <button class="btn btn-primary" onclick="savePreferences()">Save Preferences</button>
</div>
```

---

## 🔗 Integration Points

### Header Update
- Add notification bell icon to main header
- Show unread count
- Open/close notification panel

### Pages to Modify
- Update header on all pages
- Add settings link to profile dropdown
- Add notification history page (optional)

### Event Details Page
- Show "Event Reminder will be sent" message
- Allow user to mute notifications for this event

### Post Event Page (Admin)
- Option to send notification to all RSVPs
- Message template for notifications

---

## 🧪 Testing Scenarios

### Test Case 1: RSVP Notification
1. User RSVPs to event
2. Notification appears immediately
3. Notification count increases
4. User sees notification in bell

### Test Case 2: Event Reminder
1. User RSVPs to event
2. Notification scheduled for reminder time
3. Notification appears at scheduled time
4. User sees notification with event details

### Test Case 3: Notification Settings
1. User goes to notification settings
2. Toggles notification types
3. Saves preferences
4. Future notifications follow preferences

### Test Case 4: Mark as Read
1. User has unread notification
2. Click notification
3. Notification marked as read
4. Count decreases

### Test Case 5: Clear Notifications
1. User has multiple notifications
2. Click "Clear All"
3. Confirm deletion
4. All notifications deleted

---

## 📊 Firestore Queries

### Get unread notifications
```javascript
db.collection('notifications')
  .where('userId', '==', currentUser.uid)
  .where('readAt', '==', null)
  .orderBy('createdAt', 'desc')
  .limit(10)
  .get()
```

### Get user preferences
```javascript
db.collection('notificationPreferences')
  .doc(currentUser.uid)
  .get()
```

### Get all notifications for user
```javascript
db.collection('notifications')
  .where('userId', '==', currentUser.uid)
  .orderBy('createdAt', 'desc')
  .limit(50)
  .get()
```

---

## 🎯 Success Criteria

✅ Notifications created on RSVP
✅ Notification bell shows unread count
✅ Users can view notifications in panel
✅ Users can mark notifications as read
✅ Users can delete notifications
✅ Users can manage notification preferences
✅ Preferences persist in Firestore
✅ Email notifications work (future with Cloud Functions)
✅ Reminders scheduled (future with Cloud Functions)
✅ Responsive design on all devices
✅ No console errors
✅ Proper error handling

---

## 📁 Files to Create/Modify

### New Files
- [ ] `assets/js/notifications.js` - Notification management module
- [ ] `pages/notification-settings.html` - Settings page (optional)

### Files to Modify
- [ ] `index.html` - Add notification bell to header
- [ ] `pages/*.html` - Add notification bell to all pages
- [ ] `assets/js/header.js` or similar - Header notification logic (new)
- [ ] `assets/css/style.css` - Add notification styles
- [ ] `assets/js/event-details.js` - Create notification on RSVP
- [ ] `assets/js/rsvp.js` - Create notification on RSVP

---

## 🚀 Implementation Order

1. **Step 1:** Create notifications.js module with core functions
2. **Step 2:** Add notification bell HTML to header
3. **Step 3:** Add CSS styling for notifications
4. **Step 4:** Implement notification creation on RSVP
5. **Step 5:** Implement notification panel/dropdown
6. **Step 6:** Implement mark as read/delete functionality
7. **Step 7:** Add notification settings (save preferences)
8. **Step 8:** Update all pages with notification bell
9. **Step 9:** Test all functionality

---

## 💡 Future Enhancements

- Cloud Functions for scheduled reminders
- Email notifications service
- Browser push notifications
- Notification analytics
- Notification templates
- Notification scheduling
- Rich notifications with images
- Notification batching
- SMS notifications (premium)
- Notification categories/filtering

---

## 📦 Dependencies

- Firebase Firestore (for storage)
- Firebase Auth (for user identification)
- Cloud Functions (for scheduled reminders - future)
- SendGrid/Gmail API (for email - future)

---

**Estimated Implementation Time:** 2-3 hours
**Complexity Level:** Medium
**Priority:** High

Ready to implement? Let's start! 🚀
