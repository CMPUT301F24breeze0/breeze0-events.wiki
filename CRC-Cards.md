# CRC Model for Event Lottery System

## Entrant

### EntrantEventActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display a list of events that the entrant can join via the waitlist | OverallDB |
| Allow entrant to browse events and select one to join the waitlist | OverallDB |
| Display event details when an event is selected | EntrantEventInfoActivity, OverallDB |
| Allow entrant to unjoin from a selected event | OverallDB |
| Provide a button for scanning QR code to view event details and join the waitlist | QRCodeScanner, OverallDB |

### EntrantMyListActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the list of events that the entrant has joined | EntrantDB, OverallDB |
| Show the status of each event (waiting, canceled, enrolled) | OverallDB |
| Allow the entrant to view more details about each selected event | Entrant, OverallDB |

### EntrantProfileActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display entrant's personal information (name, email, etc.) | EntrantDB |
| Allow entrant to update personal information through a profile editing interface | EntrantInfoEditActivity |
| Show entrant's profile picture | EntrantDB |
| Allow entrant to replace profile photo | EntrantDB |
| Allow entrant to delete profile photo | EntrantDB |
| Set default profile photo based on entrant's username if no photo is uploaded | EntrantDB |

### EntrantEventInfoActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display detailed information about a specific event | OverallDB |
| Provide options for joining or unjoining the event's waitlist | OverallDB |
| Update entrant's status for the event (joined or unjoined) | OverallDB |

### EntrantDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store the personal information of all entrants | Entrant |
| Store the list of events each entrant has selected | OverallDB |

### Entrant
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent the current entrant's personal information | EntrantDB |
| Track the events that the entrant has selected to join | OverallDB, EntrantDB |

---

## Organizer

### OrganizerEventActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Provide an interface for creating new events | OrganizerDB |
| Allow organizer to input event details (e.g., date, location) | OrganizerDB |
| Set a limit on the number of entrants who can join the waiting list | OrganizerDB, OverallDB |
| Save new events to the database | OrganizerDB, OverallDB |
| Generate and save corresponding QR code for the event | OrganizerDB |
| Upload or update event poster image | OrganizerDB |

### OrganizerMyListActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the list of events created by the organizer | OrganizerDB, OverallDB |
| Show the status of each event (e.g., open, closed) | OverallDB |
| Allow the organizer to view the names of all entrants in the waiting list (via event's ID) | OverallDB, EntrantDB |
| Show where each entrant joined the waiting list from | OverallDB, EntrantDB |
| Notify all selected entrants (find event in OverallDB and related entrants in EntrantDB) | OverallDB, EntrantDB |
| Allow the organizer to view more details about each event | Organizer, OverallDB |

### OrganizerProfileActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display the organizer's personal profile (name, contact information, etc.) | OrganizerDB |
| Allow the organizer to update personal profile details | OrganizerInfoEditActivity |

### OrganizerDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store the personal information of all organizers | Organizer |
| Store the details of events created by each organizer | OverallDB, Organizer |

### Organizer
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent the current organizer's personal information | OrganizerDB |
| Track the events created by the organizer | OverallDB, OrganizerDB |

---

## Admin

### AdminProfileActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display admin's profile information | AdminDB |
| Allow admin to update their profile details | AdminDB |

### AdminOperateActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Provide interface for admins to perform operations (e.g., removing events, users) | OverallDB, EntrantDB, OrganizerDB |
| Remove event from OverallDB, EntrantDB, and OrganizerDB | OverallDB, EntrantDB, OrganizerDB |
| Remove entrant profile from EntrantDB and remove entrant's ID from all related events in OverallDB | OverallDB, EntrantDB |
| Remove organizer profile from OrganizerDB, remove organizer's events from OverallDB, and delete the organizer's events from EntrantDB | OverallDB, OrganizerDB, EntrantDB |

### AdminDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store the personal information of all admins | Admin |
| Store admin actions and system operations performed by admins | Admin, OverallDB |

### Admin
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent the current admin's personal information | AdminDB |

---

## Overall

### OverallLoginPage
| Responsibilities | Collaborators |
|------------------|---------------|
| Allow users to select a role (entrant, organizer, or admin) | UserInfoController |
| Allow users to input username and password for login | UserInfoController |
| Redirect users to their respective home page upon successful login | EntrantDB, OrganizerDB, AdminDB |
| Automatically log in if the user has previously logged in on the same device | UserInfoController, LocalStorage |

### OverallDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store all event information (IDs of related entrants and organizers) | EntrantDB, OrganizerDB |
| Use IDs to link event data with corresponding entrants and organizers (does not store profile information) | EntrantDB, OrganizerDB |
