import java.util.*;

public class Event {
    private int eventId;
    private String eventName;
    private String eventDate;
    private String eventTime;
    private String location;
    private int maxParticipants;
    private List<String> registeredParticipants;
    private Queue<String> waitlist;

    public Event(int eventId, String eventName, String eventDate, String eventTime,
                 String location, int maxParticipants) {
        this.eventId = eventId;
        this.eventName = eventName;
        this.eventDate = eventDate;
        this.eventTime = eventTime;
        this.location = location;
        this.maxParticipants = maxParticipants;
        this.registeredParticipants = new ArrayList<>();
        this.waitlist = new LinkedList<>();
    }

    // Getters
    public int getEventId() { return eventId; }
    public String getEventName() { return eventName; }
    public String getEventDate() { return eventDate; }
    public String getEventTime() { return eventTime; }
    public String getLocation() { return location; }
    public int getMaxParticipants() { return maxParticipants; }
    public List<String> getRegisteredParticipants() { return registeredParticipants; }
    public Queue<String> getWaitlist() { return waitlist; }

    // Event operations
    public boolean hasSpace() {
        return registeredParticipants.size() < maxParticipants;
    }

    public boolean registerStudent(String studentId) {
        if (hasSpace() && !registeredParticipants.contains(studentId)) {
            registeredParticipants.add(studentId);
            return true;
        }
        return false;
    }

    public void addToWaitlist(String studentId) {
        if (!waitlist.contains(studentId) && !registeredParticipants.contains(studentId)) {
            waitlist.offer(studentId);
        }
    }

    public String promoteFromWaitlist() {
        return waitlist.poll();
    }

    public boolean isStudentRegistered(String studentId) {
        return registeredParticipants.contains(studentId);
    }

    public boolean isStudentOnWaitlist(String studentId) {
        return waitlist.contains(studentId);
    }

    public void removeStudent(String studentId) {
        registeredParticipants.remove(studentId);
        waitlist.remove(studentId);
    }

    // Update methods
    public void setEventName(String eventName) {
        if (eventName != null && !eventName.trim().isEmpty()) {
            this.eventName = eventName;
        }
    }

    public void setEventTime(String eventTime) {
        if (eventTime != null && !eventTime.trim().isEmpty()) {
            this.eventTime = eventTime;
        }
    }

    public void setLocation(String location) {
        if (location != null && !location.trim().isEmpty()) {
            this.location = location;
        }
    }

    @Override
    public String toString() {
        return String.format(
                "ID: %d | %s | %s %s | %s | Capacity: %d/%d | Registered: %d | Waitlist: %d",
                eventId, eventName, eventDate, eventTime, location,
                registeredParticipants.size(), maxParticipants,
                registeredParticipants.size(), waitlist.size()
        );
    }
}
