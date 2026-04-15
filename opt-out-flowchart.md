# Opt Out Process — Flowchart

```mermaid
flowchart TD
    Start([Start])
    Initiate["Initiate opt-out request\n(phone / email / contact-us / via employer)"]
    Triage["Triage request\n(AI — NLP classification)"]

    %% Stage 2: Sentiment & Safety
    Frustrated{If member\nfrustrated?}
    RouteAgent1["Route to Agent"]
    CSA1["CSA receives the call"]
    CheckDetails["Check member details"]
    MemberReturn1[/"Member details return\n(Keystone)"/]
    Vulnerable{Is member\nvulnerable?}
    RouteAgent2["Route to Agent"]
    CSA2["CSA receives the call"]

    %% Stage 3: Eligibility
    StatusActive{Status active?}
    NotifyIgnition["Notify member:\nWait for enrolment /\nContact Employer"]
    CeasedProcess[["Ceased membership\nprocess (sub-process)"]]
    NotifyCeased["Notify member:\nCeased membership outcome"]
    WithinPeriod{Within opt-out\nperiod?}
    NotifyOutside["Notify member:\nOutside opt-out period /\ncontact employer"]
    Extensions{Eligible for\nextensions?}
    ReviewRequired{Review\nrequired?}
    ReviewExtension["Review extension request\n(Senior reviewer / SPMT)"]
    Approved{Approved?}
    UpdatePeriod["Opt out period updated\nin CRM (Keystone)"]

    %% Stage 4: Decision & Execution
    HonorOptOut{Honor\nopt-out?}
    NotifyNotHonored["Notify member:\nOpt-out cannot be honored"]
    ConfirmStatus["Confirm membership status\nupdated to Opt out (AI)"]
    UpdateCRM["Update member record\nin CRM (Keystone)"]
    NotifyEmployer["Notify employer of change"]
    PayrollChanges["Receive notification /\nhandle payroll changes\n(Employer)"]
    UpdatePayroll["Update member record\nwith payroll changes"]
    SendConfirmation["Send confirmation\n(email or letter,\nupload to member app)"]
    MemberConfirm["Member receives email\nconfirmation of opt-out"]

    %% End nodes
    End1([End])
    End2([End])
    End3([End])
    End4([End])
    End5([End])
    End6([End])
    End7([End])
    End8([End])
    End9([End])

    %% Flow
    Start --> Initiate
    Initiate --> Triage
    Triage --> Frustrated

    Frustrated -- "Yes" --> RouteAgent1
    RouteAgent1 --> CSA1
    CSA1 --> End1

    Frustrated -- "No" --> CheckDetails
    CheckDetails --> MemberReturn1
    MemberReturn1 --> Vulnerable

    Vulnerable -- "Yes" --> RouteAgent2
    RouteAgent2 --> CSA2
    CSA2 --> End2

    Vulnerable -- "No" --> StatusActive

    StatusActive -- "Yes (active)" --> WithinPeriod
    StatusActive -- "No (ignition)" --> NotifyIgnition
    NotifyIgnition --> End3
    StatusActive -- "No (ceased)" --> CeasedProcess
    CeasedProcess --> NotifyCeased
    NotifyCeased --> End4

    WithinPeriod -- "Yes" --> Extensions
    WithinPeriod -- "No" --> NotifyOutside
    NotifyOutside --> End5

    Extensions -- "Yes" --> ReviewRequired
    Extensions -- "No" --> HonorOptOut

    ReviewRequired -- "Yes" --> ReviewExtension
    ReviewExtension --> Approved
    ReviewRequired -- "No" --> UpdatePeriod
    UpdatePeriod --> End6

    Approved -- "Yes" --> UpdatePeriod
    Approved -- "No" --> End7

    HonorOptOut -- "Yes" --> ConfirmStatus
    HonorOptOut -- "No" --> NotifyNotHonored
    NotifyNotHonored --> End8

    ConfirmStatus --> UpdateCRM
    UpdateCRM --> NotifyEmployer
    NotifyEmployer --> PayrollChanges
    PayrollChanges --> UpdatePayroll
    UpdatePayroll --> SendConfirmation
    SendConfirmation --> MemberConfirm
    MemberConfirm --> End9

    %% Styling
    classDef decision fill:#f0a0c0,stroke:#c06080,color:#000
    classDef process fill:#a0c4f0,stroke:#4080c0,color:#000
    classDef endNode fill:#e0e0e0,stroke:#808080,color:#000
    classDef escalation fill:#ffd080,stroke:#c09030,color:#000
    classDef notification fill:#b0e0b0,stroke:#40a040,color:#000
    classDef subprocess fill:#d0b0f0,stroke:#8060c0,color:#000

    class Frustrated,Vulnerable,StatusActive,WithinPeriod,Extensions,ReviewRequired,Approved,HonorOptOut decision
    class Triage,CheckDetails,ReviewExtension,ConfirmStatus,UpdateCRM,NotifyEmployer,PayrollChanges,UpdatePayroll,SendConfirmation process
    class Start,End1,End2,End3,End4,End5,End6,End7,End8,End9 endNode
    class RouteAgent1,CSA1,RouteAgent2,CSA2 escalation
    class NotifyIgnition,NotifyCeased,NotifyOutside,NotifyNotHonored,MemberConfirm notification
    class CeasedProcess subprocess
```

## Legend

| Shape / Colour         | Meaning                                           |
| ---------------------- | ------------------------------------------------- |
| Pink diamonds          | Decision gates                                    |
| Blue rectangles        | Process steps (AI, Keystone, or Employer actions) |
| Orange rectangles      | Human escalation (Route to Agent → CSA)         |
| Green rectangles       | Member notifications                              |
| Purple double-bordered | Sub-process (defined separately)                  |
| Grey rounded           | Start / End                                       |
