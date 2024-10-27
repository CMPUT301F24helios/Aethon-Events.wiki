# **Event**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Maintain information about the event, ability to get and set the information | WaitingList, Entrant, Organizer, QRCode |

# **Entrant**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Maintain personal information, ability to join/unjoin waiting lists, update profile, receive notifications | Event, UserProfile, NotificationManager |

# **UserProfile**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Store and manage entrant’s personal information (name, email, contact, profile picture) | Entrant, MediaManager |

# **Organizer**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Create and manage events, view waiting lists, send notifications, manage QR codes | Event, WaitingList, NotificationManager |

#  **WaitingList**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Track users on the waiting list for an event, manage entrant selection | Entrant, Event |

# **QRCode**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Generate and store unique event QR codes, scan codes for event information | Event, Entrant |

# **NotificationManager**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Handle notification sending and settings for users and organizers | Entrant, Organizer, Event |

# **InvitationManager**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Handle sending and managing event invitations | Entrant, WaitingList, Event |

# **Admin**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Remove events | Event |
| Remove profiles and images, browse events and profiles | UserProfile, MediaManager |

# **MediaManager**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Handle uploading and removing media like profile pictures and event posters | UserProfile, Event, Organizer |

# **Facility**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Manage facilities and remove facilities violating app policy | Admin |

# **WaitingListMapFeature**
| Responsibilities                                                     | Collaborators       |
|----------------------------------------------------------------------|---------------------|
| Display a map with locations of entrants on the waiting list         | EventManager        |
| Retrieve and manage entrant location data                            | MapService          |
| Optionally verify entrant’s location with device geolocation         | GeolocationService  |
| Dynamically update the map as new entrants join                      | MapService          |

# **MapService**
| Responsibilities                                       | Collaborators       |
|--------------------------------------------------------|---------------------|
| Render the map with markers                            | WaitingListMapFeature|
| Fetch locations based on entrant data                  | Entrant             |
| Add and manage markers on the map                      | WaitingListMapFeature|
*/

/*
# **GeolocationService**
| Responsibilities                                         | Collaborators       |
|----------------------------------------------------------|---------------------|
| Access device-provided location data                    | WaitingListMapFeature|
| Provide geolocation verification support                 | WaitingListMapFeature|
*/