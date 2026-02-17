<h1>Event Lottery System – CRC Cards</h1>

<h2>Logger</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Maintain log of notifications</li>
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

<h2>Notifier (Publisher–Subscriber / Observer Pattern)</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Store subscribers</li>
        <li>Add subscribers</li>
        <li>Remove subscribers</li>
        <li>Notify subscribers with Message</li>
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
        <li>Store events</li>
        <li>Add events</li>
        <li>Read events</li>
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
            <li>Poster</li>
            <li>Organizer</li>
            <li>Entrants</li>
            <li>Attendees</li>
            <li>Image</li>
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
        <li>Store user profiles</li>
        <li>Update profile information</li>
        <li>Delete profiles</li>
        <li>Fetch user history</li>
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
        <li>Device ID</li>
        <li>Store personal info (name, email, phone)</li>
        <li>Join/leave waiting lists</li>
        <li>Accept or decline invitations</li>
        <li>View event history</li>
        <li>Manage notification preferences</li>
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
        <li>Store organizer accounts</li>
        <li>Retrieve organizer events</li>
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
        <li>Upload/update event posters</li>
        <li>Enable/disable geolocation requirement</li>
        <li>Trigger lottery draw</li>
        <li>View entrants and attendees</li>
        <li>Send notifications</li>
        <li>Export final attendee list</li>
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
        <li>Store admin accounts</li>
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
        <li>Remove events</li>
        <li>Remove users and organizers</li>
        <li>Remove uploaded images</li>
        <li>Browse events, profiles, images</li>
        <li>Review notification logs</li>
      </ul>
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

<h1>UI & Controller CRC Cards</h1>

<h2>SignInFragment</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Render UI on state change</li>
        <li>Pass user input to SignInController</li>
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
        <li>Support filters (interest, availability)</li>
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
        <li>Update UI state</li>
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
        <li>Display and edit user profile</li>
        <li>Show event history</li>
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
        <li>Load/update user profile</li>
        <li>Delete profile</li>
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
        <li>Collect event details</li>
        <li>Upload poster</li>
        <li>Submit event creation</li>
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
        <li>Load event details</li>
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
        <li>Get notification history</li>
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
      </ul>
    </td>
    <td>
      <ul>
        <li>MainActivity</li>
        <li>MapController</li>
      </ul>
    </td>
  </tr>
</table>

<h2>MapController</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Display entrant join locations</li>
        <li>Implement Google Maps API</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>MapFragment</li>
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
        <li>Fetch geolocation data</li>
        <li>Provide map markers</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>MainActivity</li>
        <li>QRScanController</li>
      </ul>
    </td>
  </tr>
</table>

<h2>QRScanController</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>
  <tr>
    <td>
      <ul>
        <li>Scan QR codes</li>
        <li>Navigate to event details</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>QRScanFragment</li>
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
        <li>Display notification logs</li>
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
        <li>Display admin tools</li>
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




