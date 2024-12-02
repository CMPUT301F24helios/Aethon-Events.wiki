# **Event**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Maintain information about the event, ability to get and set the information | WaitingList, Entrant, Organizer, QRCodeScannerActivity, DisplayActivity, QRCodeActivity |

# **Entrant**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Maintain personal information, ability to join/unjoin waiting lists, update profile, receive notifications | Event, UserProfile,User |

# **UserProfile**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Store and manage entrant’s personal information (name, email, contact, profile picture) | Entrant |

# **OrganizerActivity**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Create and manage events, view waiting lists, send notifications, manage QR codes | Event, WaitingList |

# **mapActivity**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Create map and add markers for locations of Users in waitlist | Event, WaitingList |

#  **WaitingList**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Track users on the waiting list for an event, manage entrant selection | Entrant, Event |

# **QRCode**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Generate and store unique event QR codes, scan codes for event information | Event, Entrant |

# **DisplayActivity**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Handle display of each event and subscribes user to receive notification from organizer if they join the waitlist | Entrant, Organizer, Event |

# **AdminMainActivity**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Remove events | Event, AdminEventActivity, |
| Remove users | UserProfile, AdminUserActivity, UserAdapter, EventAdapter |
| Remove profile image and event images, browse events and profiles | UserProfile, Event, UserProfileActivity |


# **AdminFacilityActivity**
| Responsibilities  | Collaborators    |
|-------------------|------------------|
| Manage facilities and remove facilities violating app policy | AdminFacilityActivity, FacilityAdapter |
