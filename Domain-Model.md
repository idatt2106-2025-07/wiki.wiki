```mermaid
classDiagram
  direction LR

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

