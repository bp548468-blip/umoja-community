
# Umoja Community - System Design

## 1. User Stories

1. As a visitor, I want to view available communities.
2. As a member, I want to search communities by name.
3. As a member, I want to view community details.
4. As an admin, I want to create communities.
5. As a member, I want to join a community.
6. As an admin, I want to manage community information.

## 2. Roles

- Admin: Creates, updates and manages communities.
- Member: Views, searches and joins communities.

## 3. Entities

### User
- id
- name
- email
- password
- role

### Community
- id
- name
- description
- type
- createdAt

### Membership
- id
- userId
- communityId
- joinedAt

### Post
- id
- userId
- communityId
- content
- createdAt

### Event
- id
- communityId
- title
- description
- eventDate

## 4. API

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/communities | List communities |
| GET | /api/communities?search=tech | Search communities |
| GET | /api/communities/:id | Get community by ID |
| POST | /api/communities | Create community |
