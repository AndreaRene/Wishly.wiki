### **1. User Model**
- **Purpose**: Handles user authentication and stores basic user information.
- **Interactions**:
  - **Sign Up**: Users can create an account.
  - **Login**: Users can log in using JWT (JSON Web Tokens).
  - **Profile Management**: Users can view and update their profile information.
  - **Authentication**: Users must be authenticated to interact with most other models.
- **Permissions**: 
  - **Sign Up**: No authentication required.
  - **Profile Management**: Only the authenticated user can view or update their own profile.

### **2. Event Model**
- **Purpose**: Stores information about events created by users.
- **Interactions**:
  - **Create**: Users can create events.
  - **Read**: Users can view their own events.
  - **Update**: Users can update their own events.
  - **Delete**: Users can delete their own events.
  - **View Events of Friends**: If an event is marked as visible to friends, the user’s friends can view it.
- **Permissions**:
  - **Authenticated Users**: Can perform all operations on their own events.
  - **Friends**: Can view events if marked as visible to friends.
  
### **3. Wishlist Model**
- **Purpose**: Represents a user's wishlist, which contains wishlist items.
- **Interactions**:
  - **Create**: Users can create their own wishlist.
  - **Read**: Users can view their own wishlist.
  - **Update**: Users can update their own wishlist.
  - **Delete**: Users can delete their own wishlist.
  - **View Friends' Wishlists**: If a wishlist is marked as visible to friends, the user’s friends can view it.
- **Permissions**:
  - **Authenticated Users**: Can perform all operations on their own wishlists.
  - **Friends**: Can view wishlists if marked as visible to friends.

### **4. WishlistItem Model**
- **Purpose**: Represents items within a user's wishlist.
- **Interactions**:
  - **Create**: Users can add items to their own wishlist.
  - **Read**: Users can view items in their own wishlist.
  - **Update**: Users can update items in their own wishlist.
  - **Delete**: Users can remove items from their own wishlist.
- **Permissions**:
  - **Authenticated Users**: Can perform all operations on their own wishlist items.
  - **Friends**: Can view wishlist items if the wishlist is visible to friends.

### **5. Friendship Model**
- **Purpose**: Manages friendships between users.
- **Interactions**:
  - **Send Request**: Users can send a friend request to another user.
  - **Accept Request**: Users can accept a friend request.
  - **Remove Friend**: Users can remove a friend.
  - **View Friends**: Users can view their list of friends.
- **Permissions**:
  - **Authenticated Users**: Can send, accept, and remove friendships. Can view their own list of friends.

### **6. Notification Model**
- **Purpose**: Stores notifications for users.
- **Interactions**:
  - **Create**: The system automatically creates notifications.
  - **Read**: Users can view their notifications.
  - **Update**: Users can mark notifications as read.
  - **Delete**: Users can clear (delete) their notifications.
- **Permissions**:
  - **Authenticated Users**: Can perform all operations on their own notifications.

### **7. Category (Choices within WishlistItem)**
- **Purpose**: Represents predefined categories for wishlist items.
- **Interactions**:
  - **Assign**: Users can assign a category to a wishlist item when creating or updating it.
- **Permissions**:
  - **Authenticated Users**: Can select from predefined categories when managing wishlist items.

### **Authentication and Authorization Overview**:
- **JWT Authentication**: Users must be authenticated to interact with all models except for user registration.
- **Ownership**: Users can only interact with models they own (e.g., their own events, wishlists).
- **Friendship**: If a user has marked content as visible to friends, only their friends can access that content.
- **Admin**: The Django admin can access and manage all models.