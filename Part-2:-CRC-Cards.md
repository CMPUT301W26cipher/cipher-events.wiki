<h2>Logger</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Maintain notification log</li>
        <li>Maintain DBProxy log</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Notifier</li>
        <li>DBProxy</li>
      </ul>
    </td>
  </tr>
</table>

<h1>Notification System</h1>
<h2>Notifier (Publisher–Subscriber / Observer Pattern)</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Store list of entrants</li>
        <li>Add entrants</li>
        <li>Remove entrants</li>
        <li>Notify entrants with Message</li>
        <li>Log to Logger</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Logger</li>
        <li>Message</li>
      </ul>
    </td>
  </tr>
</table>

<h2>Message</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Store notification data
          <ul>
            <li>Content</li>
            <li>Date</li>
            <li>Organizer</li>
          </ul>
        </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Notifier</li>
      </ul>
    </td>
  </tr>
</table>

<h1>Database</h1>
<h2>DBProxy (Proxy Pattern)</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Authenticate requests</li>
        <li>Route requests to corresponding Firebase databases</li>
        <li>Log requests to Logger</li>
        <li>Optional: cache common queries</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>EventDB</li>
        <li>UserDB</li>
        <li>OrganizerDB</li>
        <li>AdminDB</li>
        <li>Logger</li>
        <li>Optional: AuthenticationService</li>
      </ul>
    </td>
  </tr>
</table>

<h2>EventDB</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Add events</li>
        <li>Get events</li>
        <li>Update events</li>
        <li>Delete events</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>DBProxy</li>
        <li>Event</li>
      </ul>
    </td>
  </tr>
</table>

<h2>Event</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Store event data
          <ul>
            <li>Name</li>
            <li>Description</li>
            <li>Time</li>
            <li>Place</li>
            <li>Image/Poster</li>
            <li>Organizer</li>
            <li>Entrants</li>
            <li>Attendees</li>
          </ul>
        </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>EventDB</li>
      </ul>
    </td>
  </tr>
</table>

<h2>UserDB</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Add events</li>
        <li>Get users</li>
        <li>Update users</li>
        <li>Delete users</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>DBProxy</li>
        <li>User</li>
      </ul>
    </td>
  </tr>
</table>

<h2>User</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Store personal info
          <ul>
            <li>Device ID</li>
            <li>Name</li>
            <li>Email</li>
            <li>Phone (optional)</li>
            <li>Profile picture (optional)</li>
          </ul>
        </li>
        <li>App behaviour</li>
        <ul>
          <li>Join/leave waiting lists</li>
          <li>Accept or decline invitations</li>
          <li>View event history</li>
          <li>Manage notification preferences</li>
        </ul>
      </ul>
    </td>
    <td>
      <ul>
        <li>UserDB</li>
        <li>Event</li>
        <li>Notifier</li>
      </ul>
    </td>
  </tr>
</table>

<h2>OrganizerDB</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Add organizers </li>
        <li>Get organizers </li>
        <li>Update organizers </li>
        <li>Delete organizers </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>DBProxy</li>
        <li>Organizer</li>
      </ul>
    </td>
  </tr>
</table>

<h2>Organizer</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Store organizer info
          <ul>
            <li>Device ID</li>
            <li>Name</li>
            <li>Email</li>
            <li>Phone (optional)</li>
            <li>Profile picture (optional)</li>
          </ul>
        </li>
        <li>App Behaviour</li>
        <ul>
          <li>Upload/update event posters</li>
          <li>Enable/disable geolocation requirement</li>
          <li>Trigger lottery draw</li>
          <li>View entrants and attendees</li>
          <li>Send notifications</li>
          <li>Export final attendee list</li>
        </ul>
      </ul>
    </td>
    <td>
      <ul>
        <li>OrganizerDB</li>
        <li>EventDB</li>
        <li>Notifier</li>
      </ul>
    </td>
  </tr>
</table>

<h2>AdminDB</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Add admins</li>
        <li>Get admins</li>
        <li>Update admins</li>
        <li>Delete admins</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>DBProxy</li>
        <li>Admin</li>
      </ul>
    </td>
  </tr>
</table>

<h2>Admin</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Store admin info
          <ul>
            <li>Device ID</li>
            <li>Name</li>
            <li>Email</li>
            <li>Phone (optional)</li>
            <li>Profile picture (optional)</li>
          </ul>
        </li>
        <li>App Behaviour
          <ul>
            <li>Remove events</li>
            <li>Remove users and organizers</li>
            <li>Remove uploaded images</li>
            <li>Browse events, profiles, images</li>
            <li>Review notification logs</li>
          </ul>
      </ul>
      </li>
    </td>
    <td>
      <ul>
        <li>AdminDB</li>
        <li>Logger</li>
        <li>EventDB</li>
        <li>UserDB</li>
      </ul>
    </td>
  </tr>
</table>

<h1>UI & Controller</h1>
<h2>MainActivity</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Handle navigation between fragments</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>SignInFragment</li>
        <li>HomeFragment</li>
        <li>ProfileFragment</li>
        <li>SettingsFragment</li>
        <li>EventCreationFragment</li>
        <li>EventDetailsFragment</li>
        <li>NotificationsFragment</li>
        <li>MapFragment</li>
        <li>QRScanFragment</li>
        <li>AdminDashboardFragment</li>
      </ul>
    </td>
  </tr>
</table>

<h2>SignInFragment</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Display sign in page</li>
        <li>Might not be needed but we could do it anyway [See US 01.07.01]</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>MainActivity</li>
        <li>SignInController</li>
      </ul>
    </td>
  </tr>
</table>

<h2>SignInController</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Handle state</li>
        <li>Authenticate user</li>
        <li>Interact with database</li>
        <li>Optional: Single Sign-On with Google account</li>
        <li>Might not be needed but we could do it anyway [See US 01.07.01]</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>SignInFragment</li>
        <li>DBProxy</li>
        <li>User</li>
        <li>Organizer</li>
        <li>Admin</li>
      </ul>
    </td>
  </tr>
</table>

<h2>HomeFragment</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Display event listings</li>
        <li>Display event filters (interest, availability)</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>MainActivity</li>
        <li>HomeController</li>
      </ul>
    </td>
  </tr>
</table>

<h2>HomeController</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Fetch events</li>
        <li>Apply filters</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>HomeFragment</li>
        <li>DBProxy</li>
        <li>Event</li>
      </ul>
    </td>
  </tr>
</table>

<h2>ProfileFragment</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Display user profile</li>
        <li>Display event history</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>MainActivity</li>
        <li>ProfileController</li>
      </ul>
    </td>
  </tr>
</table>

<h2>ProfileController</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Fetch user profile</li>
        <li>Update user profile</li>
        <li>Delete user profile</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>ProfileFragment</li>
        <li>DBProxy</li>
        <li>User</li>
      </ul>
    </td>
  </tr>
</table>

<h2>SettingsFragment</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Display app and notification settings</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>MainActivity</li>
        <li>SettingsController</li>
      </ul>
    </td>
  </tr>
</table>

<h2>SettingsController</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Update user preferences</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>SettingsFragment</li>
        <li>DBProxy</li>
        <li>User</li>
      </ul>
    </td>
  </tr>
</table>

<h2>EventCreationFragment</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Display form for collecting event details</li>
        <li>Display button to upload poster</li>
        <li>Display button to create event</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>MainActivity</li>
        <li>EventCreationController</li>
      </ul>
    </td>
  </tr>
</table>

<h2>EventCreationController</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Create Event</li>
        <li>Store event in DB</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>EventCreationFragment</li>
        <li>DBProxy</li>
        <li>Event</li>
      </ul>
    </td>
  </tr>
</table>

<h2>EventDetailsFragment</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Display event details</li>
        <li>Allow waiting list registration</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>MainActivity</li>
        <li>EventDetailsController</li>
      </ul>
    </td>
  </tr>
</table>

<h2>EventDetailsController</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Fetch event details</li>
        <li>Handle join/leave waiting list</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>EventDetailsFragment</li>
        <li>DBProxy</li>
        <li>Event</li>
      </ul>
    </td>
  </tr>
</table>

<h2>NotificationsFragment</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Display notifications</li>
        <li>Mark notifications as read</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>MainActivity</li>
        <li>NotificationsController</li>
      </ul>
    </td>
  </tr>
</table>

<h2>NotificationsController</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Fetch notification history</li>
        <li>Mark notifications as read</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>NotificationsFragment</li>
        <li>Notifier</li>
        <li>Message</li>
      </ul>
    </td>
  </tr>
</table>

<h2>MapFragment</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Display entrant locations for a specific event</li>
        <li>Handle map UI interactions (zoom, pan, markers)</li>
        <li>Implement Google Maps API</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>MainActivity</li>
        <li>DBProxy</li>
        <li>Event</li>
        <li>User</li>
      </ul>
    </td>
  </tr>
</table>

<h2>QRScanFragment</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Prompt user for QR code from camera</li>
        <li>Scan QR code</li>
        <li>Navigate to event details</li>
        <li>Join waiting list</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>MainActivity</li>
        <li>DBProxy</li>
        <li>Event</li>
        <li>User</li>
      </ul>
    </td>
  </tr>
</table>

<h2>AdminDashboardFragment</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Display notification log</li>
        <li>Display lists of:
          <ul>
            <li>Events</li>
            <li>Profiles</li>
            <li>Organisers</li>
          </ul>
        </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>MainActivity</li>
        <li>AdminDashboardController</li>
      </ul>
    </td>
  </tr>
</table>

<h2>AdminDashboardController</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Remove events, profiles, organisers</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>AdminDashboardFragment</li>
        <li>DBProxy</li>
        <li>Event</li>
        <li>User</li>
        <li>Organizer</li>
      </ul>
    </td>
  </tr>
</table>