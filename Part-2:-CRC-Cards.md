### User

| Responsibilities | Collaborators |
| --- | --- |
| Store user information (name, email, phone number) | Profile |
| Identify user by device ID without requiring username/password | FirebaseManager |
| Track user role (entrant, organizer, administrator) | |
| Manage notification preferences (opt in/opt out) | Notification |

### Entrant

| Responsibilities | Collaborators |
| --- | --- |
| Join the waiting list for a specific event | WaitingList |
| Leave the waiting list for a specific event | WaitingList |
| View a list of available events to join | Event |
| Filter events based on interests and availability | Event |
| Accept an invitation to register when chosen by lottery | LotterySystem |
| Decline an invitation when chosen to participate | LotterySystem |
| View event history (registered events and selection status) | Event |
| Receive notifications for lottery win, loss, and general updates | Notification |
| Provide personal information (name, email, optional phone) | Profile |
| View how many total entrants are on the waiting list | WaitingList |
| Be informed about lottery selection criteria and guidelines | Event |

### Organizer

| Responsibilities | Collaborators |
| --- | --- |
| Create a new event with details (title, description, date, location, capacity, price) | Event |
| Generate a unique promotional QR code linked to the event | QRCode |
| Set a registration period (open and close dates) for the event | Event |
| Upload and update an event poster image | Image |
| View the list of entrants on the event waiting list | WaitingList |
| View a map of where entrants joined the waiting list from | Geolocation |
| Enable or disable geolocation requirement for an event | Geolocation |
| Optionally limit the number of entrants who can join the waiting list | WaitingList |
| Set the number of attendees to sample from the waiting list | LotterySystem |
| Draw entrants from the waiting list using the lottery system | LotterySystem |
| Draw a replacement applicant when a selected entrant declines or cancels | LotterySystem |
| Send notifications to chosen entrants, waiting list entrants, and cancelled entrants | Notification |
| View lists of chosen, cancelled, and enrolled entrants | WaitingList |
| Cancel entrants that did not sign up after being selected | WaitingList |
| Export a final list of enrolled entrants in CSV format | Event |

### Administrator

| Responsibilities | Collaborators |
| --- | --- |
| Remove events that violate app policy | Event |
| Remove user profiles | User |
| Remove uploaded images | Image |
| Browse all events in the system | Event |
| Browse all user profiles in the system | User |
| Browse all uploaded images | Image |
| Remove organizers that violate app policy | Organizer |
| Review logs of all notifications sent by organizers to entrants | Notification |

### Event

| Responsibilities | Collaborators |
| --- | --- |
| Store event details (name, description, date, time, location, price) | |
| Store organizer information for the event | Organizer |
| Manage registration period (start date and end date) | |
| Track event capacity (maximum number of attendees) | |
| Store reference to the event poster image | Image |
| Store reference to the generated QR code | QRCode |
| Track event status (open, closed, completed) | |
| Maintain lists of entrants by status (waiting, selected, cancelled, enrolled) | WaitingList |
| Optionally enforce a geolocation requirement | Geolocation |

### WaitingList

| Responsibilities | Collaborators |
| --- | --- |
| Store list of entrants interested in a specific event | Entrant |
| Track each entrant's status (waiting, selected, accepted, cancelled) | Entrant |
| Add entrants to the waiting list | Entrant |
| Remove entrants from the waiting list | Entrant |
| Enforce optional limit on number of entrants | Event |
| Provide the pool of entrants for the lottery draw | LotterySystem |
| Report total number of entrants on the list | |
| Maintain list of cancelled entrants | Entrant |
| Maintain final list of enrolled entrants | Entrant |

### LotterySystem

| Responsibilities | Collaborators |
| --- | --- |
| Randomly sample a specified number of entrants from the waiting list | WaitingList |
| Notify selected entrants of their lottery win | Notification |
| Notify non-selected entrants of their lottery loss | Notification |
| Handle replacement draws when a selected entrant declines or cancels | WaitingList |
| Ensure fair random selection from the entrant pool | |
| Track which entrants have been selected across draws | Entrant |

### Notification

| Responsibilities | Collaborators |
| --- | --- |
| Store notification content and type (win, loss, general, cancellation) | |
| Deliver notification to target user(s) | User |
| Track which event the notification is associated with | Event |
| Track which organizer sent the notification | Organizer |
| Respect user opt-out preferences | User |
| Log notification for administrator review | Administrator |

### QRCode

| Responsibilities | Collaborators |
| --- | --- |
| Generate a unique QR code for a specific event | Event |
| Link the QR code to the event details page in the app | Event |
| Allow scanning to navigate to the event detail view | EventDetailActivity |
| Store the QR code image data | FirebaseManager |

### Image

| Responsibilities | Collaborators |
| --- | --- |
| Store image data for event posters | Event |
| Handle image upload from organizer | Organizer |
| Handle image update and replacement | Organizer |
| Allow removal of image by administrator | Administrator |
| Store image reference in Firebase | FirebaseManager |

### Profile

| Responsibilities | Collaborators |
| --- | --- |
| Store personal information (name, email, optional phone number) | User |
| Allow updating of personal information | User |
| Allow deletion of the profile | User |
| Display event history with registration and selection status | Event |
| Auto-fill registration forms with stored profile data | |

### Geolocation

| Responsibilities | Collaborators |
| --- | --- |
| Capture device location when an entrant joins a waiting list | Entrant |
| Store location data associated with waiting list entries | WaitingList |
| Verify entrant location against event geolocation requirement | Event |
| Provide location data for map visualization | Organizer |
| Allow organizer to enable or disable geolocation requirement | Event |

## Activity Classes

### LoginActivity

| Responsibilities | Collaborators |
| --- | --- |
| Display login form with username and password fields | |
| Authenticate user credentials against Firebase | FirebaseManager |
| Navigate to ProfileActivity on successful login | ProfileActivity |
| Provide option to navigate to RegisterActivity for new users | RegisterActivity |
| Provide option to scan a QR code without logging in | QRScannerActivity |

### RegisterActivity

| Responsibilities | Collaborators |
| --- | --- |
| Display registration form (name, email, password) | |
| Allow user to select organizer role via checkbox | |
| Validate registration input fields | |
| Create new user account in Firebase | FirebaseManager |
| Create a new profile for the registered user | Profile |
| Navigate to ProfileActivity on successful registration | ProfileActivity |

### ProfileActivity

| Responsibilities | Collaborators |
| --- | --- |
| Display user profile information (name, number, email) | Profile |
| Allow user to edit profile information | Profile |
| Display list of user's events with status (pending, confirmed, not selected) | Event |
| Allow user to cancel event registrations | WaitingList |
| Provide navigation to QR scanner | QRScannerActivity |
| Provide navigation to event list | EventListActivity |
| Show "Add Event" button for organizer users | CreateEventActivity |
| Allow user to delete their profile | Profile |

### EventListActivity

| Responsibilities | Collaborators |
| --- | --- |
| Display a scrollable list of all available events | Event |
| Show a register button for each event | |
| Allow filtering of events by interest and availability | Event |
| Navigate to EventDetailActivity when an event is selected | EventDetailActivity |
| Provide bottom navigation bar (Events, Home, Profile) | ProfileActivity |

### EventDetailActivity

| Responsibilities | Collaborators |
| --- | --- |
| Display event details (title, description, date, location, capacity, poster) | Event |
| Show number of days before registration closes | Event |
| Display total number of entrants on the waiting list | WaitingList |
| Show lottery selection criteria and guidelines | Event |
| Allow entrant to join the waiting list via register button | WaitingList |
| Allow entrant to leave the waiting list | WaitingList |
| Auto-fill registration with profile information | Profile |
| Display event poster image | Image |

### CreateEventActivity

| Responsibilities | Collaborators |
| --- | --- |
| Display event creation form (title, description, available seats, location) | |
| Allow organizer to set a location restriction | Geolocation |
| Allow organizer to upload an event poster | Image |
| Validate event creation input fields | |
| Generate a QR code upon event creation | QRCode |
| Save new event to Firebase | FirebaseManager |
| Navigate back to organizer profile on successful creation | ProfileActivity |

### QRScannerActivity

| Responsibilities | Collaborators |
| --- | --- |
| Activate device camera for QR code scanning | |
| Decode scanned QR code to retrieve event reference | QRCode |
| Navigate to EventDetailActivity for the scanned event | EventDetailActivity |

### AdminDashboardActivity

| Responsibilities | Collaborators |
| --- | --- |
| Display browsable list of all events | Event |
| Display browsable list of all user profiles | User |
| Display browsable list of all uploaded images | Image |
| Allow administrator to remove events | Event |
| Allow administrator to remove profiles | User |
| Allow administrator to remove images | Image |
| Allow administrator to remove violating organizers | Organizer |
| Display logs of notifications sent by organizers | Notification |

### MapActivity

| Responsibilities | Collaborators |
| --- | --- |
| Display a map showing entrant join locations for an event | Geolocation |
| Plot markers for each entrant's location on the map | Entrant |
| Allow organizer to view geographic distribution of entrants | Organizer |

### NotificationActivity

| Responsibilities | Collaborators |
| --- | --- |
| Display list of notifications for the current user | Notification |
| Show notification details (type, content, associated event) | Event |
| Allow entrant to accept or decline an invitation from a notification | LotterySystem |
| Allow user to opt out of receiving notifications | User |

### WaitingListActivity

| Responsibilities | Collaborators |
| --- | --- |
| Display list of entrants on the waiting list for an event | WaitingList |
| Show entrant status (waiting, selected, cancelled, enrolled) | Entrant |
| Allow organizer to cancel entrants that did not sign up | WaitingList |
| Provide option to draw lottery from the waiting list | LotterySystem |
| Provide option to draw replacement applicant | LotterySystem |
| Allow organizer to export enrolled entrants as CSV | Event |

## Controller Classes

### FirebaseManager

| Responsibilities | Collaborators |
| --- | --- |
| Connect to Firebase backend | |
| Store and retrieve event data | Event |
| Store and retrieve user and profile data | User |
| Store and retrieve waiting list data | WaitingList |
| Store and retrieve notification data | Notification |
| Store and retrieve image data | Image |
| Handle real-time data synchronization and updates | |
| Manage device-based user identification | User |

### EventController

| Responsibilities | Collaborators |
| --- | --- |
| Create, update, and delete events | Event |
| Retrieve event lists for display | FirebaseManager |
| Manage event lifecycle (open registration, close registration, complete) | Event |
| Generate QR code when a new event is created | QRCode |
| Handle event poster upload and update | Image |
| Export final entrant list as CSV | WaitingList |

### UserController

| Responsibilities | Collaborators |
| --- | --- |
| Create and delete user accounts | User |
| Update user profile information | Profile |
| Retrieve user data from Firebase | FirebaseManager |
| Manage user roles (entrant, organizer, administrator) | User |
| Handle device-based identification | FirebaseManager |

### NotificationController

| Responsibilities | Collaborators |
| --- | --- |
| Create and send notifications to targeted users | Notification |
| Send notifications to all entrants on a waiting list | WaitingList |
| Send notifications to all selected entrants | WaitingList |
| Send notifications to all cancelled entrants | WaitingList |
| Log all notifications for administrator review | FirebaseManager |
| Manage user notification preferences (opt in/opt out) | User |

### LotteryController

| Responsibilities | Collaborators |
| --- | --- |
| Execute the lottery draw for a specified number of entrants | LotterySystem |
| Trigger notifications for selected and non-selected entrants | NotificationController |
| Handle replacement draws when entrants decline or cancel | LotterySystem |
| Update entrant statuses in the waiting list after draw | WaitingList |

### ImageController

| Responsibilities | Collaborators |
| --- | --- |
| Handle image upload to Firebase storage | FirebaseManager |
| Handle image retrieval for display | Image |
| Handle image update and replacement | Image |
| Handle image removal by administrator | Image |
