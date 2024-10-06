# CRC Model for Event Lottery System

## Entrant

### EntrantEventActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display events that entrant can join via the waitlist | EntrantDB |
| Allow entrant to join or unjoin event waitlist | EntrantEventInfoActivity, EventView |

### EntrantMyListActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Show the list of events selected by the entrant and their status | EntrantDB, Entrant |

### EntrantProfileActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display entrant's profile information | EntrantDB, EntrantInfoEditActivity |

### EntrantEventInfoActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display detailed information for a selected event | EntrantEventActivity, EntrantDB |

### EntrantDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store all entrants' profile information and the events they have selected | Entrant |

### Entrant
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent current entrant's profile and the events they selected | EntrantDB |

---

## Organizer

### OrganizerEventActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Allow organizer to create new events | OrganizerDB, EventView |

### OrganizerMyListActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Show the list of events created by the organizer | OrganizerDB, Organizer |

### OrganizerProfileActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display organizer's profile information | OrganizerDB, OrganizerInfoEditActivity |

### OrganizerDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store all organizers' profile information and the events they have created | Organizer |

### Organizer
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent current organizer's profile and the events they created | OrganizerDB |

---

## Admin

### AdminProfileActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display admin's profile information | AdminDB |

### AdminOperateActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Provide interface for admin operations, such as removing events or users | AdminDB |

### AdminDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store all admin profile information | Admin |

### Admin
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent current admin's profile information | AdminDB |

---

## Overall

### OverallLoginPage
| Responsibilities | Collaborators |
|------------------|---------------|
| Allow users to select identity (entrant, organizer, admin) and log in | UserInfoController, EntrantDB, OrganizerDB, AdminDB |

### OverallDB
| Responsibilities | Collaborators |
|------------------|---------------|
| Store all event information, with links to organizer and entrant IDs | EntrantDB, OrganizerDB |
