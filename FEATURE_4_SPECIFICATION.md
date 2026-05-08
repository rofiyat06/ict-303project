# Feature #4: Event Ratings & Reviews - Specification

## 🎯 Feature Overview

Allow users to rate and review events they've attended, with ratings displayed on event cards and detailed reviews shown on the event details page.

**Status:** IN PROGRESS 🔄

---

## 📋 Feature Requirements

### Core Functionality

#### 1. **Rating System**
- Star rating: 1-5 stars
- Each user can only rate an event once
- Average rating calculated and displayed on event cards
- Rating count shown (e.g., "4.5★ (23 ratings)")

#### 2. **Review Submission**
- Users can write a text review (optional, rating is required)
- Review character limit: 500 characters
- Reviews only visible after user has RSVP'd to the event
- Users can edit/delete their own reviews

#### 3. **Review Display**
- Show reviews on event details page
- Display reviewer name and rating with text
- Sort reviews: newest first, helpful first (future)
- Show review date/time

#### 4. **Rating Display**
- Event cards show average rating and count
- Event details show rating distribution (optional)
- Users see their own rating highlighted

---

## 🏗️ Implementation Plan

### Step 1: Database Schema
**Firestore Collection: `reviews`**
```javascript
{
  reviewId: string (auto-generated)
  eventId: string (reference to events collection)
  userId: string (reference to auth user)
  userName: string (display name of reviewer)
  userEmail: string (email of reviewer)
  rating: number (1-5)
  review: string (optional, max 500 chars)
  createdAt: timestamp
  updatedAt: timestamp
  helpful: number (count of helpful votes - future feature)
}
```

### Step 2: Event Details Page Updates
- Add rating form section
- Show existing reviews
- Display average rating
- Validate that user has RSVP'd before allowing review

### Step 3: JavaScript Implementation
- Create `reviews.js` module with:
  - `loadEventReviews(eventId)` - Fetch all reviews for an event
  - `submitReview(eventId, rating, review)` - Submit new review
  - `updateReview(reviewId, rating, review)` - Update existing review
  - `deleteReview(reviewId)` - Delete review
  - `calculateAverageRating(reviews)` - Calculate avg rating
  - `displayReviews(reviews)` - Render reviews on page

### Step 4: CSS Styling
- Star rating display styling
- Review card styling
- Form styling for review submission
- Responsive design for all breakpoints

### Step 5: Event Card Updates
- Display star rating on event cards
- Show rating count
- Average rating visual indicator

---

## 🎨 UI Components

### Rating Stars Component
```html
<div class="rating-stars">
  <span class="star" data-rating="1">⭐</span>
  <span class="star" data-rating="2">⭐</span>
  <span class="star" data-rating="3">⭐</span>
  <span class="star" data-rating="4">⭐</span>
  <span class="star" data-rating="5">⭐</span>
</div>
<div class="rating-display">4.5★ (127 ratings)</div>
```

### Review Form
```html
<form class="review-form">
  <div class="form-group">
    <label>Rating (required)</label>
    <div class="rating-input">
      <!-- Star selection -->
    </div>
  </div>
  
  <div class="form-group">
    <label>Your Review (optional)</label>
    <textarea placeholder="Share your experience..." maxlength="500"></textarea>
    <span class="char-count">0/500</span>
  </div>
  
  <button type="submit">Submit Review</button>
</form>
```

### Review Display
```html
<div class="review-card">
  <div class="review-header">
    <div class="reviewer-info">
      <strong>John Doe</strong>
      <span class="review-rating">⭐⭐⭐⭐⭐</span>
      <span class="review-date">2 days ago</span>
    </div>
  </div>
  
  <div class="review-body">
    <p>Great event! Had a wonderful time...</p>
  </div>
</div>
```

---

## 🔗 Integration Points

### Event Card Updates
- Modify `.event-card` to include rating display
- Add rating in event item list
- Update event-list.js to fetch and display ratings

### Event Details Page
- Add review form section
- Add reviews display section
- Load reviews on page load
- Handle review submission

### Profile Page
- Show user's reviews in a new tab (optional enhancement)
- Allow users to view their own reviews

---

## 🧪 Testing Scenarios

### Test Case 1: Submit Rating
1. Navigate to event details
2. User clicks star to rate
3. Rating submits to Firestore
4. Page updates with new rating

### Test Case 2: Add Review
1. User rates event (1-5 stars)
2. User writes review text
3. Click "Submit Review"
4. Review appears immediately
5. Average rating updates

### Test Case 3: View Reviews
1. Navigate to event details
2. See all reviews for that event
3. See average rating on card
4. Reviews sorted by newest first

### Test Case 4: Edit Review
1. User clicks "Edit" on their review
2. Modify rating/text
3. Click "Update"
4. Review updates immediately

### Test Case 5: Delete Review
1. User clicks "Delete" on their review
2. Confirm deletion
3. Review disappears
4. Average rating recalculates

---

## 📊 Firestore Queries

### Get reviews for an event
```javascript
db.collection('reviews')
  .where('eventId', '==', eventId)
  .orderBy('createdAt', 'desc')
  .get()
```

### Get user's review for an event
```javascript
db.collection('reviews')
  .where('eventId', '==', eventId)
  .where('userId', '==', currentUser.uid)
  .get()
```

### Get all reviews by user
```javascript
db.collection('reviews')
  .where('userId', '==', currentUser.uid)
  .get()
```

---

## 🎯 Success Criteria

✅ Users can submit ratings (1-5 stars)
✅ Users can write reviews (text)
✅ Reviews visible on event details page
✅ Average rating calculated and displayed
✅ Rating count displayed on event cards
✅ Users can edit their own reviews
✅ Users can delete their own reviews
✅ Validation: Only RSVP'd users can review
✅ Validation: One review per user per event
✅ Responsive design on all devices
✅ No console errors
✅ Proper error handling

---

## 📁 Files to Create/Modify

### New Files
- [ ] `assets/js/reviews.js` - Review functionality module

### Files to Modify
- [ ] `pages/event-details.html` - Add review form and display section
- [ ] `assets/js/event-details.js` - Load and handle reviews
- [ ] `assets/css/style.css` - Add review and rating styles
- [ ] `pages/event-list.html` - Update to show ratings on cards
- [ ] `assets/js/event-list.js` - Load ratings for cards (optional)

---

## 🚀 Implementation Order

1. **Step 1:** Create reviews.js module with core functions
2. **Step 2:** Add review form HTML to event-details.html
3. **Step 3:** Add CSS styling for reviews
4. **Step 4:** Implement review submission logic
5. **Step 5:** Implement review display logic
6. **Step 6:** Add rating display to event cards
7. **Step 7:** Test all functionality
8. **Step 8:** Documentation

---

## 💡 Future Enhancements

- Helpful vote system (mark review as helpful)
- Review moderation (admin approval)
- Review filtering (by rating)
- Rich text editor for reviews
- Photo uploads with reviews
- Verified purchase badge for reviewers
- Review analytics dashboard

---

**Estimated Implementation Time:** 2-3 hours
**Complexity Level:** Medium
**Priority:** High

Ready to implement? Let's start! 🚀
