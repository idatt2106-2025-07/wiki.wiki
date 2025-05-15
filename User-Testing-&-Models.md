## 🧪 User Testing

To validate the usability and logic of the system, informal **user testing** was conducted during the development process. The goal was to ensure that real users could intuitively navigate the application and complete key tasks such as **finding nearby shelters**, **registering as a user**, and **managing household emergency stock**.

Participants were presented with mockups, flowcharts, and early builds of the application. They were asked to perform essential tasks based on common use-case scenarios, while developers observed their interactions and noted points of confusion, friction, or inefficiency.

Takeaways from this testing included:

- Ensuring clear feedback and error messages in the **registration flow**
- Simplifying navigation to nearby shelters, especially under stress scenarios
- Improving the layout and categorization in the **stock management** interface

These insights directly influenced improvements in the UI and helped refine the user journey flows. The process emphasized **human-centered design** and helped align the system’s behavior with real-world expectations and needs.


## Manage Household Stock Flow
![ManageHouseholdStock drawio](https://github.com/user-attachments/assets/2661c527-e27e-42fe-992d-77138dc46ce7)

## Register Flow

![RegisterFlowDiagram drawio](https://github.com/user-attachments/assets/69b521f0-59b4-4718-a0ac-9a88cb0368d4)

## Find Shelter Flow

![ShelterLookupDiagram drawio](https://github.com/user-attachments/assets/bf54ba25-a7ae-42f0-80fb-8198333e8a6d)

## User Tests with PO
| **User Story**     | **PO Feedback**                                                                                                                                                     | **Status**                                                                                                            |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| Registrering       | + Krav til passordstyrke  
- Grå registreringsknapp når fylt ut                                                                                           | Gjorde registreringsknappen blå når skjemaet var utfylt                                                               |
| Kartikoner         | + Stilig filtrering, forskjellige farger, god løsning  
- Vil ha flere ringer for hendelser                                                                           | Hendelsene fikk 3 ringer med forskjellig farge for alvorlighetsgrad                                                  |
| Husholdning        | + Ser bra ut  
- Vanskelig å navigere til                                                                                                        | Husholdning ble flyttet til profilsiden                                                                               |
| Beredskapslager    | + Sortering, farger  
- Antall dager med beredskap igjen kun vist i sirkel med farger, vanskelig med popup for hvert element | La til skrift som viser antall dager igjen og laget egen side for å redigere lagerelementer                         |
