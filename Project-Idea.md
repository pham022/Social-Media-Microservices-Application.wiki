# Backend Implementation
Table: User
* id (PK)
* username
* password
* follow

UserDTO
* id
* username
* follower: list of User id

### Table: Post
* id (PK)
* content
* created_by (FK)

### Table: Comment
* id (PK)
* user_id (FK)
* post_id (FK)
* content

### Table: Reaction (cannot have 2 rows with the same user_id & post_id)
* id (PK)
* user_id (FK)
* post_id (FK)
* reaction_type (LIKE/ DISLIKE)

# Frontend Implementation
### Welcome Page
* Login Form
* Registration Form

## Notes:
delete post button only display for author

