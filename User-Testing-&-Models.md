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
### Sprint 1
| **User Story**     | **PO Feedback**                                                                                                                                                     | **Status**                                                                                                            |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| Registration       | Gray registration button when filled in                                                                                           | Made the registration button blue when the form was completed                                                              |
| Login | | Looks good |
| Map icons/Affected areas         | Want more rings for affected areas                                                                           | The affected areas were given 3 rings with different colors for severity.                                                 |
| Update map (Admin) | | Looks good |
| Household        | Difficult to navigate to                                                                                                        | Household was moved to the profile page                                                                               |
| Emergency storage    | Number of days of preparedness only shown in circle with colors, difficult with popup for each item | Added text that shows number of days left and created separate page to edit inventory items                         |

#### PO feedback on Wireframe:
| **PO Feedback**                                                   | **Løsning**                                                                                 |
|-------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| Inconsistent with round and pointed corners                     | All corners were rounded                                                                   |
| Strange with border on buttons                                  | Give the buttons a shadow instead                                                    |
| Different font sizes on different pages                         | Ensured that font sizes were consistent across all pages                              |
| The page titles were a bit unclear                              | Page titles were made more visible                                                                   |
| Position of buttons on admin page                               | Placed the buttons more user-friendly                                                       |
| No option to search for an area on the map                      | Added search bar to the map                                                                   |

### Sprint 2
| **User Story**     | **PO Feedback**                                                                                                                                     | **Status**                                                                                                                                                      |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Registration        | Password requirement is desirable, unclear that email must be verified through email                                                                        | A strong password requirement was added when registrating, and users are now clearly informed that their email must be verified via email before being redirected to login. |
| Login               | | Looks good |
| Homepage | | Looks good |
| Map                | The map is not centered around home                                                                                                                | When the user now opens the map, their home (if shared) will be centered on the map                                                                                   |
| Emergency storage    | Colors on shared/private, unclear that you are adding a new type of item, not a storage item                                                               | More appropriate colors were chosen, the addition of a new type of item was made clear                                                                            |
| General info | | Looks good |
| News | | Looks good |
| Profile/Household settings | | Looks good |
| Adminpage          | Before you can open a new box to perform admin tasks, you must manually close the one that is open before you can open a new one.                             | All boxes that perform admin tasks can now be opened independently of each other                                                                                        |
