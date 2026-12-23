package com.civicconnect;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;
import org.springframework.stereotype.Service;
import org.springframework.data.jpa.repository.JpaRepository;
import jakarta.persistence.*;
import java.time.LocalDateTime;
import java.util.*;

@SpringBootApplication
public class CivicConnectApplication {

    public static void main(String[] args) {
        SpringApplication.run(CivicConnectApplication.class, args);
    }
}

// ================= COMPLAINT MODEL =================

@Entity
class Complaint {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String complaintId;
    private String userEmail;
    private String description;
    private String category;
    private String location;
    private String department;
    private String imageUrl;
    private String status;
    private boolean duplicateFlag;
    private LocalDateTime createdDate;

    public Complaint() {}

    @PrePersist
    public void setDate() {
        createdDate = LocalDateTime.now();
    }

    public Long getId() { return id; }

    public String getComplaintId() { return complaintId; }
    public void setComplaintId(String v) { complaintId = v; }

    public String getUserEmail() { return userEmail; }
    public void setUserEmail(String v) { userEmail = v; }

    public String getDescription() { return description; }
    public void setDescription(String v) { description = v; }

    public String getCategory() { return category; }
    public void setCategory(String v) { category = v; }

    public String getLocation() { return location; }
    public void setLocation(String v) { location = v; }

    public String getDepartment() { return department; }
    public void setDepartment(String v) { department = v; }

    public String getImageUrl() { return imageUrl; }
    public void setImageUrl(String v) { imageUrl = v; }

    public String getStatus() { return status; }
    public void setStatus(String v) { status = v; }

    public boolean isDuplicateFlag() { return duplicateFlag; }
    public void setDuplicateFlag(boolean v) { duplicateFlag = v; }

    public LocalDateTime getCreatedDate() { return createdDate; }
}

// ================= DATABASE =================

interface ComplaintRepository
        extends JpaRepository<Complaint, Long> {

    Optional<Complaint> findByComplaintId(String id);

    List<Complaint> findByUserEmail(String email);

    List<Complaint> findByCategoryAndLocation(
        String category, String location);
}

// ================= SERVICE =================

@Service
class ComplaintService {

    private final ComplaintRepository repository;

    ComplaintService(ComplaintRepository repository) {
        this.repository = repository;
    }

    public Complaint submit(Complaint c) {

        c.setComplaintId("CC-" +
            UUID.randomUUID().toString()
                .substring(0, 8).toUpperCase());

        c.setStatus("Pending");

        c.setDepartment(getDepartment(c.getCategory()));

        List<Complaint> similar =
            repository.findByCategoryAndLocation(
                c.getCategory(), c.getLocation());

        c.setDuplicateFlag(!similar.isEmpty());

        return repository.save(c);
    }

    private String getDepartment(String category) {

        switch (category) {
            case "Garbage Management":
                return "Municipal Sanitation Department";

            case "Water Supply":
                return "Water Works Department";

            case "Road Maintenance":
                return "Roads and Engineering Department";

            case "Street Lighting":
                return "Electrical Maintenance Department";

            case "Drainage":
                return "Drainage and Sanitation Department";

            default:
                return "General Municipal Grievance Department";
        }
    }

    public Complaint track(String id) {
        return repository.findByComplaintId(id)
            .orElseThrow(() ->
                new RuntimeException("Complaint not found"));
    }

    public List<Complaint> myComplaints(String email) {
        return repository.findByUserEmail(email);
    }

    public Complaint updateStatus(String id, String status) {

        Complaint c = track(id);
        c.setStatus(status);

        return repository.save(c);
    }
}

// ================= CONTROLLER =================

@RestController
@RequestMapping("/api/complaints")
@CrossOrigin
class ComplaintController {

    private final ComplaintService service;

    ComplaintController(ComplaintService service) {
        this.service = service;
    }

    @PostMapping("/submit")
    public Complaint submit(@RequestBody Complaint c) {
        return service.submit(c);
    }

    @GetMapping("/track/{id}")
    public Complaint track(@PathVariable String id) {
        return service.track(id);
    }

    @GetMapping("/my/{email}")
    public List<Complaint> myComplaints(
            @PathVariable String email) {
        return service.myComplaints(email);
    }

    @PutMapping("/admin/update/{id}")
    public Complaint update(
            @PathVariable String id,
            @RequestParam String status) {
        return service.updateStatus(id, status);
    }
}
