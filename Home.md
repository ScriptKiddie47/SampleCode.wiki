Create a Java Pojo Class class 'Policy' for an Insurance Policy with a lot of attributes.
Create a class called  'AutoPolicyModifier' which create a policy object and based it based on a lot of conditions. The conditions must be nested with null checks as well.
Create a class called  'AutoPolicyModifierEasyRules' which utilizes the easy rules java library and does the same operation as AutoPolicyModifier using Easy Rules Expression Language


```java
package com.example.insurance;

import java.time.LocalDate;

public class Policy {
    private String policyNumber;
    private String policyHolderName;
    private int age;
    private String gender;
    private String vehicleType;
    private int vehicleYear;
    private String vehicleModel;
    private String coverageType;
    private double premiumAmount;
    private double deductibleAmount;
    private boolean hasAccidentHistory;
    private int numberOfAccidents;
    private boolean hasAntiTheftDevice;
    private String drivingRecord;
    private LocalDate policyStartDate;
    private LocalDate policyEndDate;
    private boolean roadsideAssistance;
    private boolean rentalCoverage;

    // Getters & Setters
    public String getPolicyNumber() { return policyNumber; }
    public void setPolicyNumber(String policyNumber) { this.policyNumber = policyNumber; }

    public String getPolicyHolderName() { return policyHolderName; }
    public void setPolicyHolderName(String policyHolderName) { this.policyHolderName = policyHolderName; }

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }

    public String getGender() { return gender; }
    public void setGender(String gender) { this.gender = gender; }

    public String getVehicleType() { return vehicleType; }
    public void setVehicleType(String vehicleType) { this.vehicleType = vehicleType; }

    public int getVehicleYear() { return vehicleYear; }
    public void setVehicleYear(int vehicleYear) { this.vehicleYear = vehicleYear; }

    public String getVehicleModel() { return vehicleModel; }
    public void setVehicleModel(String vehicleModel) { this.vehicleModel = vehicleModel; }

    public String getCoverageType() { return coverageType; }
    public void setCoverageType(String coverageType) { this.coverageType = coverageType; }

    public double getPremiumAmount() { return premiumAmount; }
    public void setPremiumAmount(double premiumAmount) { this.premiumAmount = premiumAmount; }

    public double getDeductibleAmount() { return deductibleAmount; }
    public void setDeductibleAmount(double deductibleAmount) { this.deductibleAmount = deductibleAmount; }

    public boolean isHasAccidentHistory() { return hasAccidentHistory; }
    public void setHasAccidentHistory(boolean hasAccidentHistory) { this.hasAccidentHistory = hasAccidentHistory; }

    public int getNumberOfAccidents() { return numberOfAccidents; }
    public void setNumberOfAccidents(int numberOfAccidents) { this.numberOfAccidents = numberOfAccidents; }

    public boolean isHasAntiTheftDevice() { return hasAntiTheftDevice; }
    public void setHasAntiTheftDevice(boolean hasAntiTheftDevice) { this.hasAntiTheftDevice = hasAntiTheftDevice; }

    public String getDrivingRecord() { return drivingRecord; }
    public void setDrivingRecord(String drivingRecord) { this.drivingRecord = drivingRecord; }

    public LocalDate getPolicyStartDate() { return policyStartDate; }
    public void setPolicyStartDate(LocalDate policyStartDate) { this.policyStartDate = policyStartDate; }

    public LocalDate getPolicyEndDate() { return policyEndDate; }
    public void setPolicyEndDate(LocalDate policyEndDate) { this.policyEndDate = policyEndDate; }

    public boolean isRoadsideAssistance() { return roadsideAssistance; }
    public void setRoadsideAssistance(boolean roadsideAssistance) { this.roadsideAssistance = roadsideAssistance; }

    public boolean isRentalCoverage() { return rentalCoverage; }
    public void setRentalCoverage(boolean rentalCoverage) { this.rentalCoverage = rentalCoverage; }
}
```

```java
package com.example.insurance;

public class AutoPolicyModifier {

    public Policy modifyPolicy(Policy policy) {
        if (policy != null) {
            if (policy.getAge() > 0) {
                if (policy.getAge() < 25) {
                    policy.setPremiumAmount(policy.getPremiumAmount() + 200);
                } else if (policy.getAge() > 60) {
                    policy.setPremiumAmount(policy.getPremiumAmount() + 150);
                }
            }

            if (policy.getVehicleType() != null) {
                if (policy.getVehicleType().equalsIgnoreCase("sports")) {
                    policy.setPremiumAmount(policy.getPremiumAmount() + 300);
                } else if (policy.getVehicleType().equalsIgnoreCase("sedan")) {
                    policy.setPremiumAmount(policy.getPremiumAmount() + 100);
                }
            }

            if (policy.getVehicleYear() > 0) {
                if (policy.getVehicleYear() < 2010) {
                    policy.setPremiumAmount(policy.getPremiumAmount() + 100);
                } else if (policy.getVehicleYear() > 2020) {
                    policy.setPremiumAmount(policy.getPremiumAmount() - 50);
                }
            }

            if (policy.isHasAccidentHistory()) {
                if (policy.getNumberOfAccidents() > 0) {
                    policy.setPremiumAmount(policy.getPremiumAmount() + policy.getNumberOfAccidents() * 100);
                }
            } else {
                if (policy.getDrivingRecord() != null && policy.getDrivingRecord().equalsIgnoreCase("excellent")) {
                    policy.setPremiumAmount(policy.getPremiumAmount() - 100);
                }
            }

            if (policy.isHasAntiTheftDevice()) {
                policy.setPremiumAmount(policy.getPremiumAmount() - 50);
            }
        }
        return policy;
    }
}

```


```java
package com.example.insurance;

import org.jeasy.rules.api.Facts;
import org.jeasy.rules.api.Rules;
import org.jeasy.rules.api.RulesEngine;
import org.jeasy.rules.core.DefaultRulesEngine;
import org.jeasy.rules.mvel.MVELRule;

public class AutoPolicyModifierEasyRules {

    public Policy modifyPolicy(Policy policy) {
        if (policy == null) return null;

        Facts facts = new Facts();
        facts.put("policy", policy);

        Rules rules = new Rules();

        rules.register(new MVELRule()
                .name("Young driver surcharge")
                .when("policy.age < 25")
                .then("policy.premiumAmount += 200;"));

        rules.register(new MVELRule()
                .name("Senior driver surcharge")
                .when("policy.age > 60")
                .then("policy.premiumAmount += 150;"));

        rules.register(new MVELRule()
                .name("Sports car surcharge")
                .when("policy.vehicleType != null && policy.vehicleType.toLowerCase() == 'sports'")
                .then("policy.premiumAmount += 300;"));

        rules.register(new MVELRule()
                .name("Old car surcharge")
                .when("policy.vehicleYear < 2010")
                .then("policy.premiumAmount += 100;"));

        rules.register(new MVELRule()
                .name("New car discount")
                .when("policy.vehicleYear > 2020")
                .then("policy.premiumAmount -= 50;"));

        rules.register(new MVELRule()
                .name("Accident penalty")
                .when("policy.hasAccidentHistory && policy.numberOfAccidents > 0")
                .then("policy.premiumAmount += policy.numberOfAccidents * 100;"));

        rules.register(new MVELRule()
                .name("Excellent driver discount")
                .when("!policy.hasAccidentHistory && policy.drivingRecord != null && policy.drivingRecord.toLowerCase() == 'excellent'")
                .then("policy.premiumAmount -= 100;"));

        rules.register(new MVELRule()
                .name("Anti-theft discount")
                .when("policy.hasAntiTheftDevice")
                .then("policy.premiumAmount -= 50;"));

        RulesEngine rulesEngine = new DefaultRulesEngine();
        rulesEngine.fire(rules, facts);

        return policy;
    }
}
```