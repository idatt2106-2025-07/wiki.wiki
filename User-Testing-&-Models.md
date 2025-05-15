
![ManageHouseholdStock drawio](https://github.com/user-attachments/assets/2661c527-e27e-42fe-992d-77138dc46ce7)

![RegisterFlowDiagram drawio](https://github.com/user-attachments/assets/69b521f0-59b4-4718-a0ac-9a88cb0368d4)

```mermaid
%%{init: {"theme":"base"}}%%
flowchart TB
  classDef default fill:#ffffff,stroke:#000000,color:#000000;

  %% 1. Quick Shelter Lookup
  subgraph FLOW1["Quick Shelter Lookup"]
    direction LR
    home([Home Page]) --> map[Open Map]
    map --> gps{Location\nenabled?}
    gps -- Yes --> center[Center on\nuser]
    gps -- No  --> search[Search\naddress]
    center --> show[Show\nshelters]
    search --> show
    show --> tap[Tap nearest]
    tap --> route[Directions\nmodal]
  end

  %% 2. Register → Household
  subgraph FLOW2["Register → Household"]
    direction LR
    rStart([Click Register]) --> rForm[Fill form]
    rForm --> rCaptcha[ReCAPTCHA]
    rCaptcha --> rTos[Accept\nprivacy]
    rTos --> rEmail[Confirm\ne‑mail]
    rEmail --> rChoice{Create\nor Join?}
    rChoice -- Create --> rNew[Name\nhousehold]
    rChoice -- Join   --> rCode[Enter\ninvite code]
    rNew --> rDone((Done))
    rCode --> rDone
  end

  %% 3. Manage Household Stock
  subgraph FLOW3["Manage Household Stock"]
    direction LR
    dash([Dashboard]) --> type[Pick\nproduct type]
    type --> list[List\nitems]
    list --> add[Add\nitem]
    add --> dlg[Enter name\nqty & expiry]
    dlg --> save[Save]
    save --> update[Update stock\n& prep level]
    list --> edit[Edit/Delete\nitem]
    edit --> update
  end
