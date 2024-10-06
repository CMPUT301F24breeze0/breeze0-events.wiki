# CRC Model for Event Lottery System

## Entrant

### EntrantEventActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display a list of events that the entrant can join via the waitlist | OverallDB |
| Allow entrant to browse events and select one to join the waitlist | OverallDB |
| Display event details when an event is selected | OverallDB |
| Allow entrant to unjoin from a selected event | OverallDB |
| Provide a button for scanning QR code to view event details and join the waitlist | OverallDB |
| Navigate to EntrantMyListActivity to view the entrant's selected events | EntrantMyListActivity |
| Navigate to EntrantProfileActivity to view or update profile information | EntrantProfileActivity |

### EntrantMyListActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the list of events that the entrant has joined | OverallDB |
| Show the status of each event (waiting, canceled, enrolled) | OverallDB |
| Navigate back to EntrantEventActivity to browse available events | EntrantEventActivity |
| Navigate to EntrantProfileActivity to view or update profile information | EntrantProfileActivity |

### EntrantProfileActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display entrant's personal information (name, email, etc.) | EntrantDB |
| Allow entrant to update personal information | EntrantDB |
| Show entrant's profile picture | EntrantDB |
| Allow entrant to replace or delete profile photo | EntrantDB |
| Set default profile photo based on entrant's username if no photo is uploaded | EntrantDB |
| Navigate back to EntrantEventActivity or EntrantMyListActivity after profile update | EntrantEventActivity, EntrantMyListActivity |

### EntrantDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store the personal information of all entrants | Entrant |
| Store the list of events each entrant has selected | OverallDB |

### Entrant
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent the current entrant's personal information | EntrantDB |
| Track the events that the entrant has selected to join | OverallDB |

---

## Organizer

### OrganizerEventActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Provide an interface for creating new events | OrganizerDB |
| Allow organizer to input event details (e.g., date, location) | OrganizerDB |
| Set a limit on the number of entrants who can join the waiting list | OrganizerDB, OverallDB |
| Save new events to the database | OverallDB |
| Generate and save corresponding QR code for the event | OrganizerDB |
| Upload or update event poster image | OrganizerDB |
| Navigate to OrganizerMyListActivity to manage created events | OrganizerMyListActivity |
| Navigate to OrganizerProfileActivity to view or update profile information | OrganizerProfileActivity |

### OrganizerMyListActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the list of events created by the organizer | OverallDB |
| Show the status of each event (e.g., open, closed) | OverallDB |
| Allow the organizer to view the names of all entrants in the waiting list (via event's ID) | OverallDB |
| Notify all selected entrants | OverallDB |
| Navigate back to OrganizerEventActivity to create or edit events | OrganizerEventActivity |
| Navigate to OrganizerProfileActivity to view or update profile information | OrganizerProfileActivity |

### OrganizerProfileActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the organizer's personal profile | OrganizerDB |
| Allow the organizer to update personal profile details | OrganizerDB |
| Navigate back to OrganizerEventActivity or OrganizerMyListActivity after profile update | OrganizerEventActivity, OrganizerMyListActivity |

### OrganizerDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store the personal information of all organizers | Organizer |
| Store the details of events created by each organizer | OverallDB |

### Organizer
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent the current organizer's personal information | OrganizerDB |
| Track the events created by the organizer | OverallDB |

---

## Admin

### AdminProfileActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display admin's profile information | AdminDB |

### AdminOperateActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Remove event from OverallDB, EntrantDB, and OrganizerDB | OverallDB, EntrantDB, OrganizerDB |
| Remove entrant profile and related event data | OverallDB, EntrantDB |
| Remove organizer profile and related event data | OverallDB, OrganizerDB, EntrantDB |
| Navigate to AdminProfileActivity after managing operations | AdminProfileActivity |

### AdminDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store the personal information of all admins | Admin |

---

## Overall

### OverallLoginPage
| Responsibilities | Collaborators |
|------------------|---------------|
| Allow users to select a role (entrant, organizer, or admin) and log in | OverallDB |
| Automatically log in if the user has previously logged in on the same device | LocalStorage |
| Redirect users to their respective home pages (EntrantEventActivity, OrganizerEventActivity, AdminProfileActivity) after login | EntrantEventActivity, OrganizerEventActivity, AdminProfileActivity |

### OverallDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store all event information (IDs of related entrants and organizers) | EntrantDB, OrganizerDB |
| Use IDs to link event data with corresponding entrants and organizers | EntrantDB, OrganizerDB |
