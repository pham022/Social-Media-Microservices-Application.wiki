# Backend Implementation
### Auth - Kim
Role/Permission Checks

### Table: User - Jesse
* id (PK)
* username
* password
* joined_date
* bio
* profile_img

UserDTO
* id
* username
* follower: list of follower_id

### Table: Post (Parth)
* id (PK)
* content
* created_by (FK)

### Table: Comment - Jacob
* id (PK)
* user_id (FK)
* post_id (FK)
* content

### Table: Reaction - Jacob (cannot have 2 rows with the same user_id & post_id)
* id (PK)
* user_id (FK)
* post_id (FK)
* reaction_type (LIKE/ DISLIKE)

### Table: Follow - Zohair
* id (PK)
* follower_id (FK)
* following_id (FK)

# Frontend Implementation
### Welcome Page
* Login Form
* Registration Form

## Notes:
delete post button only display for author

