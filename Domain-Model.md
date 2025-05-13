```mermaid
%%{ init: {
      "theme": "base",
      "themeVariables": {
        "primaryTextColor":  "#000000",
        "secondaryTextColor":"#000000",
        "tertiaryTextColor": "#000000",
        "primaryColor":      "#ffffff",
        "secondaryColor":    "#f7f7f7",
        "lineColor":         "#000000"
      }
    } }%%

classDiagram
  direction LR

  %% --- Core identity ---
  class User {
    +id: UUID
    +email: String
    passwordHash: String
    name: String
    role: Role
    locationEnabled: Bool
  }

  class Household {
    +id: UUID
    name: String
    createdAt: Timestamp
  }

  class HouseholdMember {
    +id: UUID
    memberRole: MemberRole
  }

  User "1" --o "0..*" HouseholdMember : has
  Household "1" --o "0..*" HouseholdMember : includes

  %% --- Emergency stock ---
  class ProductType {
    +id: UUID
    name: String
  }

  class EmergencyItem {
    +id: UUID
    name: String
  }

  class StockEntry {
    quantity: Int
    expiryDate: Date
  }

  Household "1" --o "0..*" StockEntry
  EmergencyItem "1" --o "0..*" StockEntry
  ProductType "1" --o "0..*" EmergencyItem

  %% --- Groups ---
  class PreparednessGroup {
    +id: UUID
    name: String
  }

  class GroupContribution {
    quantity: Int
  }

  Household "1" --o "0..*" PreparednessGroup : owns
  PreparednessGroup "1" --o "0..*" GroupContribution
  Household "1" --o "0..*" GroupContribution
  EmergencyItem "1" --o "0..*" GroupContribution

  %% --- Map data ---
  class Shelter {
    +id: UUID
    name: String
    location: GeoPoint
  }

  class MeetingPoint {
    +id: UUID
    label: String
    location: GeoPoint
  }

  Household "1" --o "0..*" MeetingPoint

  class CrisisEvent {
    +id: UUID
    title: String
    level: CrisisLevel
    startTime: Timestamp
    affectedArea: GeoArea
  }

  %% --- Content ---
  class NewsArticle {
    +id: UUID
    title: String
    publishDate: Timestamp
  }

  class Scenario {
    +id: UUID
    topic: String
  }

  class Reflection {
    +id: UUID
    body: Text
    createdAt: Timestamp
  }

  class GamificationActivity {
    +id: UUID
    name: String
    topic: String
    maxScore: Int
  }

  User "1" --o "0..*" Reflection
