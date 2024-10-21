# CRC Model for Event Lottery System

## Entrant

### EntrantEventActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display a list of events that the entrant can join via the waitlist | OverallStorageController |
| Allow entrant to browse events and select one to join the waitlist | OverallStorageController |
| Display event details when an event is selected | Entrant |
| Allow entrant to unjoin from a selected event | OverallStorageController, Entrant |
| Provide a button for scanning QR code to view event details and join the waitlist | OverallStorageController |
| Display notification from organizer on whether the entrant was selected | Organizer |
| Allow entrant to accept or decline an event if selected | Organizer, OverallStorageController |
| Allow entrant to reapply for the lottery if not selected | Organizer, OverallStorageController |
| Navigate to EntrantMyListActivity to view the entrant's selected events | EntrantMyListActivity |
| Navigate to EntrantProfileActivity to view or update profile information | EntrantProfileActivity |

### EntrantMyListActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the list of events that the entrant has joined | OverallStorageController |
| Show the status of each event (waiting, canceled, enrolled) | OverallStorageController, Entrant |
| Navigate back to EntrantEventActivity to browse available events | EntrantEventActivity |
| Navigate to EntrantProfileActivity to view or update profile information | EntrantProfileActivity |
| Block messages from specific organizers | OverallStorageController, Organizer |

### EntrantProfileActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display entrant's personal information (name, email, etc.) | OverallStorageController, Entrant |
| Allow entrant to update personal information | OverallStorageController, Entrant |
| Show entrant's profile picture | OverallStorageController, Entrant |
| Allow entrant to replace or delete profile photo | OverallStorageController, Entrant |
| Set default profile photo based on entrant's username if no photo is uploaded | OverallStorageController, Entrant |
| Navigate back to EntrantEventActivity or EntrantMyListActivity after profile update | EntrantEventActivity, EntrantMyListActivity |

### Entrant
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent the current entrant's personal information | OverallStorageController |
| Track the events that the entrant has selected to join | OverallStorageController |

### EntrantDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store the personal information of all entrants | OverallStorageController |
| Store the list of events each entrant has selected | OverallStorageController |

---

## Organizer

### OrganizerEventActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Provide an interface for creating new events |  |
| Allow organizer to input event details (e.g., date, location) |  |
| Set a limit on the number of entrants who can join the waiting list |  |
| Save new events to the database | OverallStorageController, Organizer |
| Generate and save corresponding QR code for the event | OverallStorageController, Organizer |
| Upload or update event poster image | OverallStorageController, Organizer |
| Navigate to OrganizerMyListActivity to manage created events | OrganizerMyListActivity |
| Navigate to OrganizerProfileActivity to view or update profile information | OrganizerProfileActivity |
| Navigate to OrganizerFacilityActivity to manage and view facilities | OrganizerFacilityActivity |

### OrganizerMylistActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the list of events created by the organizer | OverallStorageController, Organizer |
| Show the status of each event (e.g., open, closed) | OverallStorageController, Organizer |
| Allow the organizer to view the names of all entrants in the waiting list (via event's ID) | OverallStorageController, Organizer |
| Send the notification to chosen, cancelled, selected entrants or waiting entrants  | OverallStorageController, Organizer, Entrant |
| Sample a specified number of entrants to sign up | OverallStorageController, Entrant |
| View the list of cancelled or chosen entrants | OverallStorageController, Entrant |
| View the final list of selected entrants | OverallStorageController, Entrant |
| Navigate back to OrganizerEventActivity to create or edit events | OrganizerEventActivity |
| Navigate to OrganizerProfileActivity to view or update profile information | OrganizerProfileActivity |
| Navigate to OrganizerFacilityActivity to manage and view facilities | OrganizerFacilityActivity |

### OrganizerProfileActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the organizer's personal profile | OverallStorageController, Organizer |
| Allow the organizer to update personal profile details | OverallStorageController, Organizer |
| Navigate back to OrganizerEventActivity or OrganizerMyListActivity after profile update | OrganizerEventActivity, OrganizerMyListActivity |
| Navigate to OrganizerFacilityActivity to manage and view facilities | OrganizerFacilityActivity |

### OrganizerFacilityActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display and manage the list of all facilities | OverallStorageController |
| Allow the organizer to update facility information | OverallStorageController |
| Navigate to OrganizerEventActivity | OrganizerEventActivity |
| Navigate to OrganizerMyListActivity | OrganizerMyListActivity |
| Navigate to OrganizerProfileActivity | OrganizerProfileActivity |

### Organizer
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent the current organizer's personal information | OverallStorageController |
| Track the events created by the organizer | OverallStorageController |

### FacilityDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store the details of all facilities | OverallStorageController |

### OrganizerDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store the personal information of all organizers | OverallStorageController |
| Store the details of events created by each organizer | OverallStorageController |

---

## Admin

### AdminProfileActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display admin's profile information | OverallStorageController |
| Navigate to another page for managing operations | AdminOperateActivity |

### AdminOperateActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Remove event from OverallStorageController | OverallStorageController |
| Remove entrant profile and related event data | OverallStorageController |
| Remove organizer profile and related event data | OverallStorageController |
| Remove hashed QR code data | OverallStorageController |
| Remove images | OverallStorageController |
| Remove facilities that violate app policy | OverallStorageController |
| Navigate to AdminProfileActivity after managing operations | AdminProfileActivity |

### AdminDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store the personal information of all admins | OverallStorageController |

### Admin
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent the current admin's personal information | OverallStorageController |

---

## Overall

### OverallLoginPage
| Responsibilities | Collaborators |
|------------------|---------------|
| Allow users to select a role (entrant, organizer, or admin) and log in | OverallStorageController |
| Automatically log in if the user has previously logged in on the same device | LocalStorage |
| Redirect users to their respective home pages (EntrantEventActivity, OrganizerEventActivity, AdminOperateActivity) after login | EntrantEventActivity, OrganizerEventActivity, AdminOperateActivity |

### OverallDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store all event information (IDs of related entrants and organizers) | OverallStorageController |
| Use IDs to link event data with corresponding entrants and organizers | OverallStorageController |

### OverallStorageController
| Responsibilities | Collaborators |
|------------------|---------------|
| Manage and retrieve data from EntrantDB, OrganizerDB, AdminDB, FacilityDB, and OverallDB | Entrant, Organizer, Admin, OverallLoginPage |
| Function to access EntrantDB | EntrantDB |
| Function to access OrganizerDB | OrganizerDB |
| Function to access AdminDB | AdminDB |
| Function to access FacilityDB | FacilityDB |
| Function to access OverallDB | OverallDB |
