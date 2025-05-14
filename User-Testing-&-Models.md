```mermaid
%%{init: {'theme':'base'}}%%
flowchart TD
  classDef default fill:#ffffff,stroke:#000000,color:#000000;

  %% ────────── 1. Quick Shelter Lookup ──────────
  subgraph UnregFlow ["🌐 1 · Quick Shelter Lookup"]
    direction LR
    U_Home[Home Page] --> U_Map[Open Map]
    U_Map --> U_GPS{Location\nenabled?}
    U_GPS -- Yes --> U_Center[Center on\nuser]
    U_GPS -- No  --> U_Search[Search\naddress]
    U_Center --> U_Show[Show\nShelters]
    U_Search --> U_Show
    U_Show --> U_Tap[Tap nearest]
    U_Tap --> U_Route[Directions\nmodal]
  end

  %% ────────── 2. Register & Household ──────────
  subgraph RegFlow ["📝 2 · Register → Household"]
    direction LR
    R_Start[Click Register] --> R_Form[Fill form]
    R_Form --> R_Captcha[ReCAPTCHA]
    R_Captcha --> R_TOS[Accept\nprivacy]
    R_TOS --> R_Email[Confirm\ne‑mail]
    R_Email --> R_Choice{Create\nor Join?}
    R_Choice -- Create --> R_New[Name\nhousehold]
    R_Choice -- Join   --> R_Code[Enter\ninvite code]
    R_New --> R_Done1((Done))
    R_Code --> R_Done1
  end

  %% ────────── 3. Manage Emergency Stock ──────────
  subgraph StockFlow ["📦 3 · Manage Household Stock"]
    direction LR
    S_Dash[Dashboard] --> S_Type[Pick\nproduct type]
    S_Type --> S_List[List\nitems]
    S_List --> S_Add[Add\nitem]
    S_Add --> S_Dlg[Enter name\nqty & expiry]
    S_Dlg --> S_Save[Save]
    S_Save --> S_Update[Update stock\n& prep‑level]
    S_List --> S_Edit[Edit/Delete\nitem]
    S_Edit --> S_Update
  end
