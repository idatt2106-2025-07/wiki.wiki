```mermaid
classDiagram
    direction LR

    %% ===== Core identity =====
    class User {
        +UUID id
        +String email
        +String passwordHash
        +String name
        +Enum role
        +Bool locationSharingEnabled
    }

    class Household {
        +UUID id
        +String name
        +Timestamp createdAt
    }

    class HouseholdMember {
        +UUID id
        +UUID userId
        +UUID householdId
        +Enum memberRole  "OWNER | MEMBER"
    }

    User "1" --o "0..*" HouseholdMember
    Household "1" --o "0..*" HouseholdMember

    %% ===== Emergency stock =====
    class ProductType {
        +UUID id
        +String name
    }

    class EmergencyItem {
        +UUID id
        +String name
        +UUID productTypeId
    }

    class StockEntry {
        +UUID householdId
        +UUID emergencyItemId
        +Int quantity
        +Date expiryDate
    }

    Household "1" --o "0..*" StockEntry
    EmergencyItem "1" --o "0..*" StockEntry
    ProductType "1" --o "0..*" EmergencyItem

    %% ===== Preparedness groups =====
    class PreparednessGroup {
        +UUID id
        +String name
        +UUID ownerHouseholdId
    }

    class GroupContribution {
        +UUID groupId
        +UUID householdId
        +UUID emergencyItemId
        +Int quantity
    }

    Household "1" --o "0..*" PreparednessGroup : owns
    PreparednessGroup "1" --o "0..*" GroupContribution
    Household "1" --o "0..*" GroupContribution
    EmergencyItem "1" --o "0..*" GroupContribution

    %% ===== Location data =====
    class Shelter {
        +UUID id
        +String name
        +GeoPoint location
    }

    class MeetingPoint {
        +UUID id
        +UUID householdId
        +GeoPoint location
        +String label
    }

    Household "1" --o "0..*" MeetingPoint

    class CrisisEvent {
        +UUID id
        +String title
        +String description
        +Enum level "GREEN | YELLOW | RED"
        +Timestamp startTime
        +GeoArea affectedArea
    }

    %% ===== Content & interaction =====
    class NewsArticle {
        +UUID id
        +String title
        +Text content
        +Timestamp publishDate
    }

    class Scenario {
        +UUID id
        +String topic
        +Text content
    }

    class Reflection {
        +UUID id
        +UUID userId
        +Text body
        +Timestamp createdAt
    }

    class GamificationActivity {
        +UUID id
        +String name
        +String topic
        +Int maxScore
    }

    User "1" --o "0..*" Reflection
