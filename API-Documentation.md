# Feature Branch: Project
* Logged in users can CREATE a project
* Owners can update and delete their projects
* All users can view projects BUT can not do the following AND will be redirected to login / sign up :
*  - Like
*  - Save
*  - Back
*  - Comment

# Models needed
* Users
* Projects
* Category
* Fundings
* Comments
* Rewards

# Endpoints needed:

## Get All Projects
* Method: GET
* URL: /api/projects
* Body: none

* Successful Response

* Status Code: 200

#### Headers:
* Content-Type: application/json

#### Body:

```json
{
    "Projects": [
        {
        "id": 1
        "project_name": "Turtle Real Estate"
        "previewImage": "Image.url"
        "created_by": "Turtle The Cat"
        "description": "My name is turtle and I am a real estate agent..."
        "category": "Business"
        "money_goal": 2000
        "location": "Colorado"
        "money_pledged": 394
        "percent_of_goal": .197
        "number_of_backers": 20
        "time_left": 30
        }
    ]
}
```
### Notes on some of the Keys:
* "money_pledged": add amount_donated in FUNDINGS table for project_id and return
* "number_of_backers": query FUNDINGS table for number users associated with project_id
* "percent_of_goal": divide money_pledged by money_goal(PROJECTS) * 100
*  "time_left": end_date_at(PROJECTS) and current date difference in days
* "created_by": firstName lastName from USERS table
* "category": grab type from CATEGORY table
* "previewImage": grab url from PROJECT_IMAGES


## Get All Projects created by Current User

* Method: GET
* URL: /api/projects/current
* Body: none

#### Successful Response:

* Status Code: 200

#### Headers:
* Content-Type: application/json

#### Body:
```json
{
    "Projects": [
        {
            "id":
            "project_name":
            "previewImage":
            "created_by":
            "description":
            "category":
            "money_goal":
            "location":
            "money_pledged":
            "percent_of_goal":
            "number_of_backers":
            "time_left":
        }
    ]
}
```

## Get Projects Details from ID
* Method: GET
* URL: /api/projects/<int:project_id>
* Body: none
```json
{
    "id":
    "project_name":
    "previewImage":
    "created_by":
    "creator_bio":
    "description":
    "story":
    "category":
    "money_goal":
    "location":
    "money_pledged":
    "percent_of_goal":
    "number_of_backers":
    "time_left":
    "reward":
}
```


## POST a New Project
## PUT / PATCH a project
## DELETE a Project
#
## GET All Comments
## GET User Comments
## POST New Comment
## PUT / PATCH a comment
## DELETE a comment
#

# Templates needed

# Wireframes
