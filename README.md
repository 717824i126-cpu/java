import java.util.*;
import java.time.*;

// User class
class User {
    private String userId;
    private String name;
    private String email;
    private String role;

    public User(String userId, String name, String email, String role) {
        this.userId = userId;
        this.name = name;
        this.email = email;
        this.role = role;
    }

    // Getters
    public String getUserId() { return userId; }
    public String getName() { return name; }
    public String getEmail() { return email; }
    public String getRole() { return role; }

    // Setters
    public void setName(String name) { this.name = name; }
    public void setEmail(String email) { this.email = email; }
    public void setRole(String role) { this.role = role; }

    public void displayUser() {
        System.out.println("User: " + name + " (" + email + ")");
    }
}

// Base Room class
abstract class Room {
    protected String roomId;
    protected String name;
    protected int capacity;
    protected List<String> equipment;
    protected List<Meeting> bookings = new ArrayList<>();

    public Room(String roomId, String name, int capacity, List<String> equipment) {
        this.roomId = roomId;
        this.name = name;
        this.capacity = capacity;
        this.equipment = equipment;
    }

    public String getRoomId() { return roomId; }
    public String getName() { return name; }
    public int getCapacity() { return capacity; }
    public List<String> getEquipment() { return equipment; }
    public List<Meeting> getBookings() { return bookings; }

    public abstract boolean conflictPolicy(LocalDateTime start, LocalDateTime end);

    public abstract void display();

    public void addBooking(Meeting meeting) {
        bookings.add(meeting);
    }

    public void removeBooking(Meeting meeting) {
        bookings.remove(meeting);
    }
}

// Subclass ConferenceRoom
class ConferenceRoom extends Room {
    private double pricing;

    public ConferenceRoom(String roomId, String name, int capacity, List<String> equipment, double pricing) {
        super(roomId, name, capacity, equipment);
        this.pricing = pricing;
    }

    @Override
    public boolean conflictPolicy(LocalDateTime start, LocalDateTime end) {
        for (Meeting m : bookings) {
            if (start.isBefore(m.getEnd()) && end.isAfter(m.getStart())) {
                return false;
            }
        }
        return true;
    }

    @Override
    public void display() {
        System.out.println("Conference Room: " + name + " | Capacity: " + capacity + " | Pricing: " + pricing);
    }
}

// Subclass TrainingRoom
class TrainingRoom extends Room {
    private boolean hasProjector;

    public TrainingRoom(String roomId, String name, int capacity, List<String> equipment, boolean hasProjector) {
        super(roomId, name, capacity, equipment);
        this.hasProjector = hasProjector;
    }

    @Override
    public boolean conflictPolicy(LocalDateTime start, LocalDateTime end) {
        for (Meeting m : bookings) {
            if (start.isBefore(m.getEnd()) && end.isAfter(m.getStart())) {
                return false;
            }
        }
        return true;
    }

    @Override
    public void display() {
        System.out.println("Training Room: " + name + " | Capacity: " + capacity + " | Projector: " + hasProjector);
    }
}

// Meeting class
class Meeting {
    private String meetId;
    private String title;
    private User organizer;
    private List<User> attendees;
    private Room room;
    private LocalDateTime start;
    private LocalDateTime end;
    private String status;

    public Meeting(String meetId, String title, User organizer, List<User> attendees, Room room, LocalDateTime start, LocalDateTime end) {
        this.meetId = meetId;
        this.title = title;
        this.organizer = organizer;
        this.attendees = attendees;
        this.room = room;
        this.start = start;
        this.end = end;
        this.status = "Scheduled";
    }

    public String getMeetId() { return meetId; }
    public String getTitle() { return title; }
    public User getOrganizer() { return organizer; }
    public List<User> getAttendees() { return attendees; }
    public Room getRoom() { return room; }
    public LocalDateTime getStart() { return start; }
    public LocalDateTime getEnd() { return end; }
    public String getStatus() { return status; }

    public void setStart(LocalDateTime start) { this.start = start; }
    public void setEnd(LocalDateTime end) { this.end = end; }
    public void setStatus(String status) { this.status = status; }

    public void display() {
        System.out.println("Meeting [" + title + "] in " + room.getName() + " from " + start + " to " + end + " | Status: " + status);
    }
}

// Scheduler Service
class SchedulerService {
    private List<Room> rooms = new ArrayList<>();
    private List<User> users = new ArrayList<>();
    private List<Meeting> meetings = new ArrayList<>();

    public void addRoom(Room room) {
        rooms.add(room);
    }

    public void addUser(User user) {
        users.add(user);
    }

    // Overloaded booking methods
    public boolean book(String meetId, String title, User organizer, List<User> attendees, Room room, LocalDateTime start, LocalDateTime end) {
        if (!room.conflictPolicy(start, end)) {
            System.out.println("Conflict detected. Cannot book.");
            return false;
        }

        Meeting meeting = new Meeting(meetId, title, organizer, attendees, room, start, end);
        room.addBooking(meeting);
        meetings.add(meeting);
        System.out.println("Meeting booked successfully.");
        return true;
    }

    public boolean book(String meetId, String title, User organizer, List<User> attendees, Duration duration) {
        for (Room room : rooms) {
            LocalDateTime now = LocalDateTime.now();
            LocalDateTime end = now.plus(duration);
            if (room.conflictPolicy(now, end)) {
                return book(meetId, title, organizer, attendees, room, now, end);
            }
        }
        System.out.println("No available room for the requested duration.");
        return false;
    }

    public boolean reschedule(String meetId, LocalDateTime newStart, LocalDateTime newEnd) {
        for (Meeting m : meetings) {
            if (m.getMeetId().equals(meetId)) {
                Room room = m.getRoom();
                room.removeBooking(m);
                if (!room.conflictPolicy(newStart, newEnd)) {
                    System.out.println("New time conflicts. Reschedule failed.");
                    room.addBooking(m); // Revert
                    return false;
                }
                m.setStart(newStart);
                m.setEnd(newEnd);
                room.addBooking(m);
                System.out.println("Meeting rescheduled.");
                return true;
            }
        }
        System.out.println("Meeting not found.");
        return false;
    }

    public boolean cancel(String meetId) {
        Iterator<Meeting> it = meetings.iterator();
        while (it.hasNext()) {
            Meeting m = it.next();
            if (m.getMeetId().equals(meetId)) {
                m.getRoom().removeBooking(m);
                m.setStatus("Cancelled");
                it.remove();
                System.out.println("Meeting cancelled.");
                return true;
            }
        }
        return false;
    }

    public void listByUser(String userId) {
        for (Meeting m : meetings) {
            if (m.getOrganizer().getUserId().equals(userId) || 
                m.getAttendees().stream().anyMatch(u -> u.getUserId().equals(userId))) {
                m.display();
            }
        }
    }

    public void printRoomUtilization(LocalDate date) {
        System.out.println("Room Utilization for " + date + ":");
        for (Room room : rooms) {
            System.out.println("Room: " + room.getName());
            for (Meeting m : room.getBookings()) {
                if (m.getStart().toLocalDate().equals(date)) {
                    m.display();
                }
            }
        }
    }
}

// Main class
public class SchedulerAppMain {
    public static void main(String[] args) {
        SchedulerService scheduler = new SchedulerService();

        // Users
        User u1 = new User("U1", "Alice", "alice@example.com", "Manager");
        User u2 = new User("U2", "Bob", "bob@example.com", "Developer");
        scheduler.addUser(u1);
        scheduler.addUser(u2);

        // Rooms
        Room r1 = new ConferenceRoom("R1", "Conf-A", 10, Arrays.asList("TV", "Whiteboard"), 100.0);
        Room r2 = new TrainingRoom("R2", "Train-B", 20, Arrays.asList("Projector", "Mic"), true);
        scheduler.addRoom(r1);
        scheduler.addRoom(r2);

        // Booking
        List<User> attendees = Arrays.asList(u1, u2);
        scheduler.book("M1", "Design Review", u1, attendees, r1, LocalDateTime.of(2025, 9, 9, 10, 0), LocalDateTime.of(2025, 9, 9, 11, 0));
        scheduler.book("M2", "Training", u2, attendees, Duration.ofHours(2));

        // Reschedule
        scheduler.reschedule("M1", LocalDateTime.of(2025, 9, 9, 11, 0), LocalDateTime.of(2025, 9, 9, 12, 0));

        // Print agenda
        scheduler.listByUser("U1");

        // Utilization
        scheduler.printRoomUtilization(LocalDate.of(2025, 9, 9));
    }
}
