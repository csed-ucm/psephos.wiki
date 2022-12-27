# Branches
```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'dark' } }%%
gitGraph
    commit id: "Initial Commit"
    branch Development
    branch Testing
    branch Account
    branch Groups
    %% checkout Development
    checkout Account
    commit id: "Accounts Update #1"
    checkout Groups
    commit id: "Groups Update #1"
    checkout Testing
    merge Account
    checkout Groups
    commit id: "Groups Update #2"
    checkout Testing
    merge Groups
    commit id: "Account Tests Update"
    commit id: "Group Tests Update"
    checkout Development
    merge Testing
    commit id: "Failed Test" type: REVERSE
    checkout Account
    commit id: "Fixed Bug #1"
    checkout Testing
    merge Account
    checkout main
    checkout Development
    merge Testing
    checkout main
    merge Development tag:"Release"
```