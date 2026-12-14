# e-LABRENT: IoT SMART LOCKER AND PREDICTIVE MAINTENANCE SYSTEM FOR FSKTM LAB EQUIPMENT

### Chapter 9

### Module: verifyStudentEligibility (PDL)
```text
FUNCTION verifyStudentEligibility(studentID)
    Retrieve student record using studentID
    
    IF student record does not exist THEN
        RETURN False
    END IF
    IF enrollStatus is not "Active" THEN
        RETURN False
    END IF
    IF courseID is empty OR course registration is invalid THEN
        RETURN False
    END IF
    
    RETURN True
END FUNCTION