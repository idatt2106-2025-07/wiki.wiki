```mermaid
%%{init: {'theme': 'base'}}%%
classDiagram
  classDef default fill:#ffffff,stroke:#000000,color:#000000;

  direction LR

  %% --- Core identity ---
  class User {
    +UUID id
    +String email
    String passwordHash
    String name
    Role role
    Bool locationEnabled
  }

  class Household {
    +UUID id
    String name
    Timestamp createdAt
  }

  class HouseholdMember {
    +UUID id
    MemberRole memberRole
  }

  User "1" --o "0..*" HouseholdMember : has
  Household "1" --o "0..*" HouseholdMember : includes

  %% --- Emergency stock ---
  class ProductType {
    +UUID id
    String name
  }

  class EmergencyItem {
    +UUID id
    String name
  }

  class StockEntry {
    Int quantity
    Date expiryDate
  }

  Household "1" --o "0..*" StockEntry
  EmergencyItem "1" --o "0..*" StockEntry
  ProductType "1" --o "0..*" EmergencyItem

  %% --- Groups ---
  class PreparednessGroup {
    +UUID id
    String name
  }

  class GroupContribution {
    Int quantity
  }

  Household "1" --o "0..*" PreparednessGroup : owns
  PreparednessGroup "1" --o "0..*" GroupContribution
  Household "1" --o "0..*" GroupContribution
  EmergencyItem "1" --o "0..*" GroupContribution

  %% --- Map data ---
  class Shelter {
    +UUID id
    String name
    GeoPoint location
  }

  class MeetingPoint {
    +UUID id
    String label
    GeoPoint location
  }

  Household "1" --o "0..*" MeetingPoint

  class CrisisEvent {
    +UUID id
    String title
    CrisisLevel level
    Timestamp startTime
    GeoArea affectedArea
  }

  %% --- Content ---
  class NewsArticle {
    +UUID id
    String title
    Timestamp publishDate
  }

  class Scenario {
    +UUID id
    String topic
  }

  class Reflection {
    +UUID id
    Text body
    Timestamp createdAt
  }

  class GamificationActivity {
    +UUID id
    String name
    String topic
    Int maxScore
  }

  User "1" --o "0..*" Reflection
