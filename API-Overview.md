# API Overview

This section will go over main components of the API and how to use them.

## System Architecture

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Accounts   │    │ Workspaces  │    │   Groups    │
│             │    │             │    │             │
│ - John      │◄───┤ - Workspace │◄───┤ - Group A   │
│ - Jane      │    │ - Members   │    │ - Members   │
│ - Bob       │    │ - Policies  │    │ - Policies  │
└─────────────┘    │ - Groups    │    └─────────────┘
                   │ - Polls     │    
                   └─────────────┘    
                          │           
                   ┌─────────────┐    
                   │    Polls    │    
                   │             │    
                   │ - Questions │    
                   │ - Policies  │    
                   └─────────────┘    
```

## Accounts

Accounts represent users of the API. They are used to authenticate and authorize users.
When user registers, an account is created for them.

**Class Definition**: 

- `id` - unique identifier of the account
- `email` - email address of the account
- `password` - password of the account (stored hashed)
- `First Name` - first name of the account
- `Last Name` - last name of the account

## Workspaces

The API is organized around workspaces. Each workspace has its own set of groups, policies, members and polls.
You can think of workspace as a separate organization, or a class, or simply an isolated environment. Every user can create a workspace and invite other users to it.

**Class Definition**: 

- `id` - Unique identifier of the workspace document
- `name` - Name of the workspace, must be unique
- `description` - Description of the workspace
- `members` - List of members of the workspace
- `groups` - List of groups in the workspace
- `policies` - List of policies in the workspace
- `polls` - List of polls in the workspace

## Members

When a user is invited to a workspace, they become a member of that workspace. Members can be assigned to groups. Each member has a unique policy in the workspace which defines their permissions in the workspace. 

Similarly, groups also have members and policies. To become a member of a group, a user must first be a member of the workspace. Each member of the group has a unique *Group* policy which defines their permissions in the group.

Member class is used to link accounts to resources.

**Class Definition**:

- `id` - Unique identifier of the member document
- `account` - Account of the member
- `workspace` - Workspace the member belongs to
- `groups` - List of groups the member belongs to
- `policies` - List of policies of the member in the workspace/groups/polls

## Groups

Groups allow you to organize members of the workspace. Each group has its own policy in the workspace which defines permissions of all members of that group. 

**Class Definition**: 

- `id` - Unique identifier of the group
- `name` - Name of the group, must be unique
- `description` - Description of the group
- `members` - List of members of the group
- `policies` - List of policies in the group
- `workspace` - Workspace the group belongs to

## Policies

Policies define permissions of members and groups. Each member or group has a unique policy in the workspace. Inside group, each member has a unique *Group* policy.

**Class Definition**:

- `id` - Unique identifier of the policy
- `parent_resource` - Resource the policy belongs to (workspace, group, poll)
- `policy_holder_type` - Type of the policy holder (Internal usage)
- `policy_holder` - Policy holder (Account/Group)
- `permissions` - Integer representation of permissions 

## Polls

Polls are used to collect votes from members of the workspace. Each poll has its own set of questions and policies. Policies define permissions of members and groups in the workspace, which actions they can perform in the poll. The polls can be public or private. Public polls can be accessed by anyone, while private polls can only be accessed by members with appropriate permissions.
